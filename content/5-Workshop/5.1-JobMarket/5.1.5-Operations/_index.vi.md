---
title: "Điều phối, bảo mật và giám sát"
date: 2026-11-23
weight: 5
chapter: false
pre: " <b> 5.1.5. </b> "
---

Pipeline chạy lúc 01:00 sáng, lúc tôi đang ngủ, nên tôi cần nó tự lo được ba việc: không để hai lượt ghi chồng lên nhau, tự gỡ lock khi một lượt bị dừng giữa chừng, và báo cho tôi khi có gì không ổn.

## Workflow

EventBridge khởi động state machine mỗi ngày lúc 18:00 UTC, tức 01:00 sáng hôm sau theo giờ Việt Nam. Các state của Step Functions theo thứ tự:

1. **InitializeRun** cố định một run ID và một ngày UTC. Mọi bước sau đều nhận cả hai.
2. **AcquireLock** ghi bản ghi lock vào DynamoDB chỉ khi chưa có lock. Nếu lock đã có, lượt chạy kết thúc ở **PipelineBusy** mà không chạm vào dữ liệu.
3. **Ingest**, **BronzeToSilver** và **SilverToGold**: mỗi state khởi động một Glue job và chờ job chạy xong.
4. **ReadGoldVersions** đọc bản ghi mà job Gold để lại, và **GoldVersionsValid** kiểm tra bản ghi thuộc đúng lượt chạy và có đủ sáu bảng.
5. **BuildCompletion** và **PublishCompletion** ghi file đánh dấu hoàn tất kèm sáu snapshot ID của Iceberg.
6. **ReleaseLock** xóa lock, nhưng chỉ khi execution này vẫn là chủ của lock.

Nếu có bước nào lỗi, workflow chuyển sang **ReleaseFailedLock** và kết thúc ở trạng thái lỗi. Cả lượt chạy có giới hạn 90 phút, mỗi Glue job có timeout riêng và chỉ cho phép một lượt chạy cùng lúc.

Bước kiểm tra ở mục 4 được viết trong `infra/stepfunctions.tf`, trích gọn như sau:

```hcl
GoldVersionsValid = {
  Type = "Choice"
  Choices = [{
    And = [
      { Variable = "$.gold.record.run_id", StringEqualsPath = "$.run.run_id" },
      { Variable = "$.gold.record.status", StringEquals = "SUCCEEDED" },
      { Variable = "$.gold.record.tables.fact_job_posting.snapshot_id", IsPresent = true },
      # ... điều kiện về snapshot_date và năm bảng còn lại
    ]
    Next = "BuildCompletion"
  }]
  Default = "GoldVersionsInvalid"
}
```

### Chạy thử và kiểm tra

Chạy tay một lượt, xem trạng thái rồi kiểm tra lock. Mỗi lượt chạy tốn tiền Glue (xem 5.1.7), và khi chạy xong, số bản ghi trong bảng lock phải về 0:

```powershell
$arn  = terraform -chdir=infra output -raw state_machine_arn
$lock = terraform -chdir=infra output -raw pipeline_lock_table
aws stepfunctions start-execution --state-machine-arn $arn --region ap-southeast-1
aws stepfunctions list-executions --state-machine-arn $arn --max-results 3 --region ap-southeast-1 --query "executions[].[status,startDate]" --output text
aws dynamodb scan --table-name $lock --query Count --region ap-southeast-1
```

![Graph view của một execution thành công ngày 26/11/2026: mọi state đều xanh từ InitializeRun đến Succeeded; output của ReadGoldVersions cho thấy snapshot ID của Iceberg và số dòng của ba bảng Gold](../../../../images/5-Workshop/5.1-JobMarket/sfn-execution-graph.jpg)

*Một lượt chạy đêm thành công, chụp trước khi thêm ba bảng Gold mới nên bản ghi có ba bảng. Khung bên phải là bản ghi mà ReadGoldVersions đọc: mỗi bảng Gold một snapshot ID, chính là thứ completion marker sẽ công bố.*

### Khi lượt chạy bị dừng đột ngột

Khi bị timeout hoặc bị hủy tay, bước ReleaseLock bị bỏ qua, nên lock nằm lại và chặn lượt chạy đêm hôm sau. Lambda lock janitor xử lý trường hợp này. Nó chạy khi execution kết thúc ở trạng thái FAILED, TIMED_OUT hoặc ABORTED, và chạy lại mỗi 15 phút. Nó chỉ xóa lock khi:

- execution đang giữ lock đã kết thúc, và
- không còn Glue job nào trong ba job đang chạy.

Lệnh xóa có điều kiện theo đúng owner vừa kiểm tra. Janitor không bao giờ khởi động hay dừng bất cứ thứ gì. Mỗi lần chạy, nó ghi vào log là đã gỡ lock, còn chờ Glue, lượt chạy giữ lock vẫn đang chạy, hay không có lock nào.

## Bảo mật

- Mỗi bước có IAM role riêng: ingestion, Silver, Gold, Step Functions, EventBridge, health monitor, janitor và dashboard reader. Mỗi role chỉ chạm được vào các prefix S3 mà nó cần.
- Các role khi chạy được đọc script nhưng không sửa được script. Chỉ Step Functions được ghi completion marker.
- Role của dashboard được đọc dữ liệu đã publish, chạy truy vấn Athena và ghi kết quả truy vấn của chính nó. Nó không sửa được lake và không khởi động được job.
- Cả ba bucket đều private, được mã hóa và từ chối HTTP thường. Lake bucket và script bucket giữ phiên bản cũ trong 30 ngày.
- Không lưu access key ở đâu cả. Dịch vụ AWS dùng role của mình, còn tôi dùng credential ngắn hạn.
- `scripts/check_permissions.py` chạy mô phỏng IAM policy trên các role đã deploy (62/62 đạt ở lần kiểm tra ngày 26/11/2026). Checkov quét code Terraform ở mỗi pull request, và mọi finding được chấp nhận đều có lý do ghi ngay cạnh resource.

```powershell
$lake    = terraform -chdir=infra output -raw lake_bucket
$scripts = terraform -chdir=infra output -raw scripts_bucket
$results = terraform -chdir=infra output -raw athena_results_bucket
python scripts/check_permissions.py --lake $lake --scripts $scripts --results $results
```

![Kết quả của scripts/check_permissions.py: passed true, 62 checks, không có lỗi, kèm bảng các quyết định mô phỏng theo từng role, action và resource](../../../../images/5-Workshop/5.1-JobMarket/check-permissions.png)

*39 trong 62 kiểm tra mong đợi bị từ chối, nên nguyên tắc quyền tối thiểu được kiểm thử chứ không chỉ giả định.*

## Giám sát

Lambda health monitor chạy mỗi 15 phút và chỉ đọc metadata: completion marker, con trỏ Silver và manifest. Nó gửi hai metric lên CloudWatch:

- Healthy: bằng 1 khi run ID khớp nhau, ingestion thành công và dữ liệu chưa quá 26 giờ.
- SourceSuccessRatio: tỷ lệ board trả lời thành công.

Sáu alarm gửi email qua SNS:

| Alarm | Cảnh báo khi |
|---|---|
| `pipeline-failed` | một execution bị lỗi |
| `pipeline-timed-out` | một execution chạm giới hạn 90 phút |
| `pipeline-aborted` | một execution bị dừng |
| `pipeline-unhealthy` | Healthy nhỏ hơn 1 hoặc bị thiếu trong hai kỳ 15 phút |
| `source-coverage-low` | dưới 100% board thành công trong hai kỳ |
| `lock-janitor-errors` | chính Lambda janitor bị lỗi |

Khi thiếu metric Healthy, hệ thống coi là không ổn. Vì vậy nếu bản thân bộ giám sát ngừng chạy thì cũng bị phát hiện.

Kiểm tra lịch chạy, trạng thái alarm và độ mới của dữ liệu (biến `$lake` lấy như ở 5.1.4):

```powershell
aws events describe-rule --name jobmarket-aws-pipeline-schedule --query State --output text --region ap-southeast-1
aws cloudwatch describe-alarms --alarm-name-prefix jobmarket --query "MetricAlarms[].[AlarmName,StateValue]" --output text --region ap-southeast-1
python scripts/check_freshness.py --bucket $lake --region ap-southeast-1
```

Ngày 06/12/2026, lịch chạy ở trạng thái ENABLED và cả sáu alarm đều OK.

Log được giữ 30 ngày với Glue và 14 ngày với Lambda. Log nằm trong CloudWatch Logs, mỗi job và mỗi function có log group riêng.

![Danh sách alarm trên CloudWatch lọc theo jobmarket: sáu alarm source-coverage-low, lock-janitor-errors, pipeline-failed, pipeline-timed-out, pipeline-unhealthy và pipeline-aborted, đều OK và đang bật action, kèm điều kiện của từng alarm](../../../../images/5-Workshop/5.1-JobMarket/cloudwatch-alarms.jpg)

*Sáu alarm của pipeline, đều ở trạng thái OK. Account ID đã được che.*
