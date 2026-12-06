---
title: "Chi phí, dọn dẹp và nhìn lại"
date: 2026-11-12
weight: 7
chapter: false
pre: " <b> 5.1.7. </b> "
---

Trang này tôi tổng kết lại chi phí thật của pipeline, cách dọn dẹp khi kết thúc và những gì tôi rút ra sau dự án. Con số chi phí được đo hai lần, và lần đo sau cao hơn tôi dự đoán, tôi giải thích lý do ngay bên dưới.

## Kiểm soát chi phí

Chi phí được giữ thấp nhờ chỉ xử lý theo lô mỗi ngày một lần, truy vấn serverless, Glue worker nhỏ, timeout cho từng bước, quy tắc giữ dữ liệu, giới hạn dữ liệu quét của Athena và cảnh báo ngân sách hằng tháng.

### Chi phí đo được

`scripts/run_metrics.py` đo hai đợt và đối chiếu với Cost Explorer: 7 lượt theo lịch ngày 14–20/11, khi còn crawler, và 5 lượt theo lịch ngày 26–30/11, sau khi bỏ crawler. Đây là giá niêm yết trước khi trừ credit, tính theo trung vị mỗi lượt:

| Hạng mục | 14–20/11 (còn crawler) | 26–30/11 (đã bỏ crawler) |
|---|---:|---:|
| Glue job (3 job) | 517 DPU-giây, 0,064 USD | 684 DPU-giây, 0,084 USD |
| Glue crawler | 0,049 USD | 0 |
| **Tổng Glue** | **khoảng 0,11 USD** | **khoảng 0,084 USD** |
| Glue job theo Cost Explorer | 0,0635 USD | 0,0843 USD |
| Lambda, Step Functions, EventBridge, 6 alarm | nằm trong free tier | nằm trong free tier |
| S3, DynamoDB | vài cent mỗi ngày | vài cent mỗi ngày |

Với một lượt mỗi ngày, chi phí Glue giảm từ khoảng 3,4 xuống còn khoảng **2,5 USD mỗi tháng**. Trước khi đo lại, tôi ước tính còn khoảng 2 USD, và con số đó thấp hơn thực tế. Bỏ crawler tiết kiệm đúng như dự tính, nhưng job Silver sang Gold lại tốn hơn: từ 207 lên 408 DPU-giây mỗi lượt, trong khoảng thời gian job này chuyển sang ghi Iceberg và tạo thêm ba bảng mới. Job ingest và job Silver gần như không đổi. Đợt đo thứ hai gồm 5 lượt, và lượt ngày 26/11 chạy trước khi có bảng mới.

[Bản ước tính AWS Pricing Calculator](https://calculator.aws/#/estimate?id=68dbe46c901beacca1aad5dc31709c348e7c48c5) đã lưu (Singapore, làm ngày 27/11/2026) dùng số đo 14–20/11 cho Glue và ra **khoảng 2,41 USD mỗi tháng**:

| Dịch vụ | Đầu vào | USD mỗi tháng |
|---|---|---:|
| AWS Glue | Spark job, 2 DPU, 129 phút mỗi tháng (khoảng 517 DPU-giây × 30 lượt) | 1,89 |
| Amazon S3 | 18 GB Standard (dung lượng thật của bucket lake ngày 26/11/2026), 10.000 PUT, 50.000 GET | 0,52 |

Lambda, Step Functions, EventBridge, bảng lock và các alarm đều nằm trong free tier nên không đưa vào bản ước tính.

Nếu thay bằng 684 DPU-giây đo được cuối tháng 11, phần Glue là khoảng 2,51 USD và tổng khoảng **3,03 USD mỗi tháng**.

Cảnh báo ngân sách chỉ gửi thông báo, không tự dừng chi phí.

## Thời gian giữ dữ liệu

| Dữ liệu | Giữ mặc định |
|---|---:|
| Bronze và manifest thu thập | 30 ngày |
| Kết quả Data Quality | 90 ngày |
| Kết quả truy vấn Athena | 7 ngày |
| Dữ liệu tạm của Glue | 7 ngày |
| Silver, Gold và state | Không tự động hết hạn |

Vì bucket bật versioning, các phiên bản cũ của object vẫn có thể tính phí sau khi bản hiện tại đã hết hạn.

## Dọn dẹp an toàn

Các bước dưới đây theo runbook trong repository. Pipeline vẫn đang hoạt động nên phần xóa dành cho lúc kết thúc dự án.

**Bước 1 - Dừng lịch và xác nhận không còn gì đang chạy.** Kiểm tra đúng tài khoản trước, tắt lịch, rồi đảm bảo không còn execution nào ở trạng thái RUNNING và bảng lock trống. Nếu còn lock, làm theo runbook phục hồi. Lấy `$arn`, `$lock` và `$lake` như ở 5.1.4 và 5.1.5.

```powershell
aws sts get-caller-identity
aws events disable-rule --name jobmarket-aws-pipeline-schedule --region ap-southeast-1
aws stepfunctions list-executions --state-machine-arn $arn --status-filter RUNNING --region ap-southeast-1
aws dynamodb scan --table-name $lock --query Count --region ap-southeast-1
```

**Bước 2 - Lưu lại bằng chứng cần giữ.**

```powershell
aws s3 sync "s3://$lake/state" ./backup/state
aws s3 sync "s3://$lake/control" ./backup/control
```

**Bước 3 - Xóa hạ tầng.** Bucket còn dữ liệu được bảo vệ. Chỉ khi chắc chắn không cần dữ liệu nữa mới đặt `enable_schedule = false` và `allow_bucket_force_destroy = true` trong `terraform.tfvars`. Hai lệnh đầu áp dụng thay đổi đó, hai lệnh sau mới xóa. Đọc kỹ từng plan trước khi apply.

```powershell
terraform -chdir=infra plan -out=flag.tfplan
terraform -chdir=infra apply flag.tfplan
terraform -chdir=infra plan -destroy -out=cleanup.tfplan
terraform -chdir=infra apply cleanup.tfplan
```

**Bước 4 - Kiểm tra không còn sót gì.** Bucket chứa Terraform state và các log group dùng chung của Glue nằm ngoài lệnh destroy, nên phải xóa riêng nếu không dùng nữa. Cũng xem lại subscription SNS và rule theo lịch.

```powershell
terraform -chdir=infra state list
aws cloudwatch describe-alarms --alarm-name-prefix jobmarket --query "MetricAlarms[].AlarmName" --region ap-southeast-1
aws s3 ls
```

Destroy stack có thể xóa luôn dữ liệu đang giữ. Đừng dọn dẹp khi chưa kiểm tra đúng tài khoản, đúng region và chưa lưu lại bằng chứng cần thiết.

## Giới hạn đã biết

- Nguồn Arbeitnow chỉ lấy được tối đa hai trang.
- Việc publish Gold không atomic trên cả sáu bảng.
- Phân loại vai trò dựa vào quy tắc theo tiêu đề tin nên có thể chồng lấn.
- Tin thiếu thông tin remote không có nghĩa là tin đó làm tại văn phòng.
- Các nguồn đã cấu hình không đại diện cho toàn bộ thị trường lao động.
- Dashboard chạy trên máy, không phải ứng dụng công khai cho nhiều người dùng.
- Kết quả của các lượt chạy trước không chứng minh pipeline hiện tại đang khỏe.

## Nhìn lại

Dự án giúp tôi ghép các dịch vụ AWS riêng lẻ thành một hệ thống dữ liệu vận hành được. Bài học lớn nhất là xử lý dữ liệu thành công vẫn chưa đủ. Hệ thống còn phải giữ được danh tính của từng lần quan sát, phân biệt nguồn bị lỗi với thay đổi thật của thị trường, kiểm tra chất lượng trước khi publish, giới hạn quyền, có tín hiệu sức khỏe, và cho người dùng dữ liệu cách từ chối kết quả đã cũ.

AI giúp tôi làm nhanh hơn ở khâu tìm hiểu, viết code, review và viết tài liệu, nhưng cũng vì vậy mà việc kiểm chứng càng quan trọng. Tôi phải đọc lại code được gợi ý, so với cách dịch vụ AWS thật sự hoạt động, chạy test, xem lại quyền và xác minh kết quả, chứ không nhận ngay những gì AI tạo ra khi chưa có bằng chứng.

