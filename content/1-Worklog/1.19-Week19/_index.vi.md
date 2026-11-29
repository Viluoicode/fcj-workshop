---
title: "Worklog Tuần 19"
date: 2026-11-08
weight: 19
chapter: false
pre: " <b> 1.19. </b> "
---

### Mục tiêu tuần 19:

* Rà soát lại toàn bộ Job Market (code, Terraform, CI, test, tài liệu) và ghi lại những giới hạn còn tồn tại.
* Đọc thêm một số chủ đề AWS ngoài dự án.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc lại toàn bộ source, Terraform, CI, test, SQL và tài liệu; viết bản rà soát docs/project-review-20261102.md | 02/11/2026 | 02/11/2026 | <https://docs.pytest.org/> |
| 3 | - Đọc vài bài trên AWS Builder Center về Lambda, serverless và Lambda Web Functions <br> - Tìm hiểu Service Quotas: giới hạn tài khoản hoạt động ra sao và cách xin nâng <br> - Xem danh mục lab trên Workshop Studio | 03/11/2026 | 03/11/2026 | <https://builder.aws.com/> <br> <https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html> |
| 4 | - Đọc các bài trên AWS Builder Center về bảo mật và nền tảng mạng của VPC, để ôn lại phần mình còn yếu từ tuần 6 <br> - Đọc về Amazon ECS Express Mode để deploy container thành web service, tham gia bình luận dưới bài | 04/11/2026 | 04/11/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html> <br> <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html> |
| 5 | - Đọc bài "From Prompt to Web App with Amazon Bedrock" trên AWS Builder Center <br> - Theo dõi tin mới trên AWS Builder Center và FCAJ Portal | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html> <br> <https://builder.aws.com/> |
| 6 | - Xem lại các bằng chứng có ghi ngày, số lượng dữ liệu, các giới hạn và những điểm bảo mật còn để ngỏ | 06/11/2026 | 06/11/2026 | |

### Kết quả đạt được trong tuần 19:

* Có bản rà soát dự án ghi rõ source code, luồng dữ liệu, nơi lưu trữ và các giới hạn hiện tại.
* Đọc lại VPC sau khi đã làm dự án thì dễ theo hơn lần đầu, nhưng mình vẫn chưa tự thiết kế được một VPC hoàn chỉnh.
* Biết thêm về Service Quotas: một số lỗi khi deploy có thể đến từ giới hạn của tài khoản chứ không phải do code.
