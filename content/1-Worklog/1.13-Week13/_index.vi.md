---
title: "Worklog Tuần 13"
date: 2026-09-27
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

### Mục tiêu tuần 13:

* Đưa Job Market (prototype mình tự làm từ cuối tháng 6/2026, trước kỳ thực tập) thành dự án chính thức: xác định lại bài toán và phạm vi.
* Chọn cách viết hạ tầng bằng code để có thể dựng lại nhiều lần.
* Vẽ kiến trúc ban đầu trên AWS.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn lại Infrastructure as Code, so sánh việc viết template với việc bấm tạo tài nguyên bằng tay trên console | 21/09/2026 | 21/09/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html> |
| 3 | - Lên văn phòng, trao đổi với các bạn về hướng dự án <br> - Đọc tài liệu về cách dựng data pipeline trên AWS | 22/09/2026 | 22/09/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html> |
| 4 | - Xem API công khai của bốn nền tảng tuyển dụng (Greenhouse, Lever, Ashby, Arbeitnow), ghi lại chỗ dữ liệu mỗi bên khác nhau | 23/09/2026 | 23/09/2026 | <https://developers.greenhouse.io/job-board.html> |
| 5 | - Viết ra yêu cầu của dự án: lấy dữ liệu hằng ngày, truy được nguồn gốc, biết dữ liệu mới hay cũ, kiểm tra chất lượng, phân tích và giám sát | 24/09/2026 | 24/09/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html> |
| 6 | - Phác thảo kiến trúc ba tầng Bronze, Silver, Gold và gán mỗi việc cho một dịch vụ AWS | 25/09/2026 | 25/09/2026 | <https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html> |

### Kết quả đạt được trong tuần 13:

* Bài toán và phạm vi của Project 1 rõ hơn, có tiêu chí để biết khi nào thì xem là xong.
* Chọn hướng batch serverless với S3, Glue, Step Functions và Athena, vì dữ liệu chỉ cần cập nhật mỗi ngày một lần và mình không muốn phải duy trì server.
* Bốn nguồn trả dữ liệu theo bốn kiểu khác nhau, nên phần chuẩn hóa nhiều khả năng sẽ tốn công nhất.
* Có bản kiến trúc đầu tiên, nhưng mới trên giấy; chắc chắn sẽ phải sửa khi bắt tay vào làm.
