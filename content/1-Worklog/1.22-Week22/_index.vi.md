---
title: "Worklog Tuần 22"
date: 2026-11-29
weight: 22
chapter: false
pre: " <b> 1.22. </b> "
---

### Mục tiêu tuần 22:

* Job Market: chuyển hẳn tầng Gold sang Apache Iceberg và bắt đầu phần ứng dụng dùng dữ liệu Gold (Job Market Radar).
* OnTime Radar: thử xem hệ thống xử lý thế nào khi sự kiện đến sai thứ tự, bị trùng hoặc sai định dạng.
* Hoàn thiện báo cáo: ảnh chụp console và chi phí đo được.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Job Market: sửa phép so sánh giữa bản Iceberg và bản Parquet (bị lệch ở timestamp mức mili giây); khi ngày đầu tiên khớp hoàn toàn thì chuyển phần đọc sang Iceberg và bỏ Glue crawler <br> - OnTime Radar: trả lỗi 400 thay vì 500 khi dữ liệu gửi lên sai cấu trúc; viết bộ sinh kịch bản "chaos" (sự kiện trùng, đảo thứ tự) có đáp án riêng để đối chiếu, rồi chạy trên API đã deploy <br> - Cập nhật phần Workshop của báo cáo theo kiến trúc mới của Job Market | 23/11/2026 | 23/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://github.com/Viluoicode/ontime-radar> <br> <https://iceberg.apache.org/docs/latest/> |
| 3 | - Job Market: lượt ghi Iceberg đêm trước lỗi "Column is not iterable" vì Glue 4.0 dùng PySpark 3.3; sửa lại cách gọi và thêm test tái hiện đúng phiên bản đó <br> - Vẽ lại sơ đồ kiến trúc: Gold là Iceberg, không còn crawler <br> - OnTime Radar: gửi lại bản trùng sau khi hết cửa sổ chống trùng của SQS để thử lớp kiểm tra ở DynamoDB; viết 4 ghi chép quyết định kiến trúc (ADR) và mục giới hạn đã biết; dừng truy vấn Athena khi quá thời gian hoặc bị hủy | 24/11/2026 | 24/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://github.com/Viluoicode/ontime-radar> |
| 4 | - Job Market: lưu kết quả so sánh Iceberg và Parquet của ngày 24 và 25/11 (đều khớp), ghi số đo trước và sau khi chuyển sang Iceberg <br> - Thêm bước tự xóa snapshot Iceberg cũ hơn 30 ngày nhưng không chạm phiên bản đang được ghim, rồi chạy lần xóa đầu tiên trên AWS | 25/11/2026 | 25/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://iceberg.apache.org/docs/latest/maintenance/> |
| 5 | - Job Market: sửa cách chia chi phí Glue khi một ngày có nhiều lượt chạy; làm lại giao diện dashboard; thêm hai bảng Gold `job_detail` và `skill_demand` (mô tả, kỹ năng, mức lương) <br> - Bắt đầu Job Market Radar: nạp dữ liệu Gold vào Postgres và làm API xem xu hướng, tìm việc <br> - Chụp ảnh console và chạy lại kiểm tra quyền IAM để đưa vào báo cáo | 26/11/2026 | 26/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://github.com/Viluoicode/job-market-radar> |
| 6 | - Job Market Radar: sửa 2 lỗi 500 mà integration test phát hiện, bỏ qua các lượt đã nạp trước khi gọi Athena; bắt đầu bước tiếp theo với .NET 10, dashboard Blazor, Lambda và RDS viết bằng Terraform <br> - Báo cáo: viết lại worklog, chuyển Proposal và Workshop chính sang Job Market, chụp thêm ảnh console và đo chi phí bằng Cost Explorer | 27/11/2026 | 27/11/2026 | <https://github.com/Viluoicode/job-market-radar> <br> <https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html> |

### Kết quả đạt được trong tuần 22:

* Gold của Job Market giờ được đọc từ Iceberg, không còn cần Glue crawler, và snapshot cũ được tự dọn.
* Lần chạy chaos trên API thật gửi 2.375 webhook: trạng thái cuối khớp với đáp án và DLQ trống. Trước đó mình chỉ nghĩ là "chắc đúng", giờ mới có bằng chứng.
* Lỗi Iceberg trên Glue 4.0 không gây hại vì lúc đó vẫn đang chạy song song kiểu shadow. Bài học: test trên máy phải chạy đúng phiên bản Spark mà Glue dùng.
* Lần đầu có chi phí đo thật cho cả hai dự án: khoảng 3,90 USD trong 11 ngày. Riêng việc gọi Cost Explorer API đã tốn 1,45 USD, nên đo chi phí cũng cần được tính vào chi phí.
