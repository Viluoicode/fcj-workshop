---
title: "Silver, kiểm tra chất lượng và Gold"
date: 2026-11-23
weight: 4
chapter: false
pre: " <b> 5.1.4. </b> "
---

Đây là phần tôi thấy khó nhất của dự án: biết một tin còn mở hay đã đóng khi nguồn có thể lỗi bất cứ lúc nào. Quy tắc tôi giữ xuyên suốt là một board lỗi không bao giờ được làm đóng tin nào.

## Từ Bronze sang Silver

Job Silver chỉ đọc các file có tên trong manifest của lượt chạy này. Trước khi bắt đầu, nó kiểm tra manifest thuộc đúng lượt chạy và đúng ngày UTC, lượt chạy đã thành công, và manifest còn mới.

### Gán định danh cho mỗi tin

- `job_id` là mã băm SHA-256 của nền tảng, board và mã tin của nền tảng. Board nằm trong khóa vì hai công ty trên cùng nền tảng có thể dùng trùng mã nội bộ.
- `dedup_hash` được tạo từ tên công ty, chức danh và địa điểm đã chuẩn hóa. Gold dùng nó để nhận ra cùng một công việc được đăng trên hai nền tảng.

### Xác định tin còn mở hay đã đóng

Job so sánh dữ liệu hôm nay với lượt Silver trước đó:

| Điều xảy ra hôm nay | Silver ghi nhận |
|---|---|
| Tin được nhìn thấy | Giữ thời điểm thấy lần đầu, cập nhật thời điểm thấy gần nhất, đánh dấu active |
| Board trả về đầy đủ nhưng không có tin này | Đã đóng: vắng mặt trong board đầy đủ |
| Board lỗi hoặc bị cắt ngắn | Giữ quan sát cuối: board chưa được xác minh |
| Bảy ngày không thấy | Đã đóng: quan sát quá cũ |
| Tin đã đóng xuất hiện lại | Mở lại và giữ nguyên thời điểm thấy lần đầu |

Quy tắc quan trọng nhất là board lỗi không bao giờ làm đóng tin nào. Nếu Lever sập một ngày, các tin của nó giữ quan sát cuối, thay vì trông như hàng loạt tin vừa đóng.

### Cổng kiểm tra chất lượng dữ liệu

Trước khi publish Silver, Glue Data Quality kiểm tra bảy quy tắc:

1. Có ít nhất một dòng.
2. Mọi dòng đều có `job_id`.
3. Không `job_id` nào bị lặp.
4. Mọi dòng đều có `dedup_hash`.
5. Ít nhất 30% dòng biết được hình thức làm việc. Ngưỡng thấp vì nhiều board không ghi thông tin này.
6. Nền tảng thuộc một trong bốn nền tảng được hỗ trợ.
7. Ít nhất 90% dòng có tên công ty.

Các quy tắc được khai báo bằng DQDL ngay trong job Silver (`glue/jobs/bronze_to_silver.py`):

```python
DQ_RULESET = """Rules = [
    RowCount > 0,
    IsComplete "job_id",
    IsUnique "job_id",
    IsComplete "dedup_hash",
    Completeness "is_remote" >= 0.3,
    ColumnValues "source" in [ "greenhouse", "lever", "ashby", "arbeitnow" ],
    Completeness "company" >= 0.9
]"""
```

Nếu có quy tắc không đạt, lượt chạy dừng và Silver cũ vẫn là bản đang được publish. Chỉ khi các quy tắc đạt, job mới ghi lượt chạy mới và chuyển `state/silver/latest.json` trỏ tới nó.

Để kiểm tra, đọc con trỏ Silver và so run ID với lượt chạy vừa xong:

```powershell
$lake = terraform -chdir=infra output -raw lake_bucket
aws s3 cp "s3://$lake/state/silver/latest.json" - --region ap-southeast-1
```

## Từ Silver sang Gold

Gold giữ các tin đang active và được nhìn thấy trong khoảng thời gian còn mới. Có sáu bảng:

| Bảng | Mỗi dòng là | Dùng để |
|---|---|---|
| `fact_job_posting` | một tin đang mở, không trùng | xem tin, công ty, địa điểm, hình thức làm việc và link ứng tuyển |
| `demand_by_role` | một nhóm vai trò trong một ngày | so sánh nhu cầu giữa các vai trò |
| `role_opportunity` | một nhóm vai trò trong một ngày | xếp hạng nhu cầu, tỷ lệ remote và công ty tuyển nhiều nhất cho mỗi vai trò |
| `job_detail` | một tin đang mở | mô tả, kỹ năng tìm được trong tin và khoảng lương khi nguồn có công bố |
| `skill_demand` | một kỹ năng trong một nhóm vai trò (hoặc mọi vai trò) mỗi ngày | xếp hạng kỹ năng theo số tin và số công ty |
| `skill_dictionary` | một kỹ năng | từ điển 83 kỹ năng kèm regex mà job dùng để tìm kỹ năng |

Ba bảng cuối được thêm ngày 26/11 và 29/11, phục vụ Job Market Radar, một ứng dụng khác đọc dữ liệu Gold và không thuộc phạm vi workshop này. Vì vậy một số ảnh chụp trước đó chỉ có ba bảng đầu.

Khi cùng một công việc xuất hiện trên hai nền tảng, Gold giữ bản được thấy gần nhất, sau đó đến bản có ngày đăng, rồi đến bản có `job_id` nhỏ nhất, để lựa chọn luôn giống nhau.

### Nhóm vai trò

Mỗi chức danh được so với 15 nhóm vai trò theo thứ tự ưu tiên cố định, ví dụ Forward Deployed / Solutions, ML / AI Engineer, Data Engineer, DevOps / SRE, Backend Engineer, và cuối cùng là Software Engineer (General). Mỗi tin thuộc tối đa một nhóm nên các con số cộng lại khớp nhau. Một số chức danh như recruiter hay account executive được loại ra có chủ đích. Ngày 20/11 có khoảng 60% tin không thuộc nhóm nào, chủ yếu là sales, pháp lý và phần cứng. Các tin này vẫn được tính trong tổng nhưng không có trong biểu đồ theo vai trò.

### Ghi Gold dưới dạng Iceberg

Mỗi bảng là một bảng Apache Iceberg nằm trong `gold_iceberg/` của lake bucket. Mỗi lượt chạy thay đúng một `snapshot_date` của mỗi bảng trong một lần commit, kể cả khi kết quả rỗng. Vì vậy người đọc chỉ thấy phiên bản hôm qua hoặc hôm nay, không bao giờ thấy một ngày ghi dở.

Sau đó job ghi một bản ghi nhỏ chứa snapshot ID mới của từng bảng. Step Functions kiểm tra bản ghi này thuộc đúng lượt chạy hiện tại rồi chép sáu ID vào completion marker. Phía đọc truy vấn bằng `FOR VERSION AS OF <snapshot id>`, nên ba bảng luôn được đọc tại cùng một thời điểm.

### Kiểm tra

Liệt kê các bảng Gold và đọc completion marker:

```powershell
$db = terraform -chdir=infra output -raw gold_database
aws glue get-tables --database-name $db --query "TableList[].Name" --output text --region ap-southeast-1
aws s3 cp "s3://$lake/state/pipeline/latest.json" - --region ap-southeast-1
```

Lần tôi kiểm tra sáng 06/12/2026 có đủ sáu bảng. Marker ghi `fact_job_posting` và `job_detail` 8.758 dòng, `skill_demand` 816 dòng, `skill_dictionary` 83 dòng, `demand_by_role` và `role_opportunity` mỗi bảng 15 dòng. Lấy `snapshot_id` và `snapshot_date` trong marker rồi chạy trên Athena; số đếm phải bằng `rows` của bảng đó trong marker:

```sql
SELECT count(*) AS postings
FROM fact_job_posting FOR VERSION AS OF <snapshot_id>
WHERE snapshot_date = DATE '<snapshot_date>';
```

Trước khi chuyển hẳn, tôi chạy Iceberg ở chế độ "shadow" song song với các bảng Parquet cũ trong vài ngày và so sánh từng dòng (xem 5.1.8). Các bảng Parquet cũ được giữ lại ở dạng chỉ đọc để làm lịch sử.

![Tab Data quality của jobmarket-aws-bronze-to-silver cho lượt chạy ngày 26/11/2026: DQ score 100 phần trăm, 7/7 quy tắc đạt, và xu hướng 30 ngày luôn ở mức 100](../../../../images/5-Workshop/5.1-JobMarket/glue-dq-score.jpg)

*Kết quả Data Quality của một lượt chạy đêm và xu hướng trong 30 ngày.*

![Bảy quy tắc của Silver kèm giá trị đo được: RowCount 47557, job_id đầy đủ và không trùng, dedup_hash đầy đủ, độ đầy đủ của is_remote 0,90 so với ngưỡng 0,3, giá trị source đều hợp lệ, độ đầy đủ của company 1,00](../../../../images/5-Workshop/5.1-JobMarket/glue-dq-rules.jpg)

*Bảy quy tắc và giá trị mỗi quy tắc đo được ở lượt chạy đó.*

![Truy vấn Athena đọc fact_job_posting FOR VERSION AS OF snapshot 7341989610745604202 cho ngày snapshot 25/11/2026, trả về 9021 tin](../../../../images/5-Workshop/5.1-JobMarket/athena-version-as-of.jpg)

*Đọc bảng tại đúng snapshot ID mà lượt chạy ngày 26/11 ghi lại cho ra 9.021 dòng, trùng với con số chính lượt chạy đó đã ghi.*
