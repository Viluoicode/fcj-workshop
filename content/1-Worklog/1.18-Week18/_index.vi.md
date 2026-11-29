---
title: "Worklog Tuần 18"
date: 2026-11-01
weight: 18
chapter: false
pre: " <b> 1.18. </b> "
---

### Mục tiêu tuần 18:

* Xem lại phần giám sát, dashboard reader và ranh giới bảo mật của Job Market.
* Tham dự Community Day ngày 31/10.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xem lại Lambda health monitor: cách nó so định danh giữa lượt chạy pipeline, trạng thái Silver và manifest ingestion | 26/10/2026 | 26/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |
| 3 | - Xem lại metric CloudWatch (Healthy, SourceSuccessRatio), alarm và thông báo qua SNS | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |
| 4 | - Xem lại role của dashboard reader và những gì nó được phép đọc: Gold đã publish, metadata, Athena, Catalog, kết quả truy vấn và pipeline lock | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> |
| 5 | - Xem lại các bước kiểm tra của dashboard trước và sau khi đọc Athena: publication đã cũ, đang chạy dở hay vừa bị thay | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> |
| 6 | - Xem trước agenda của Community Day ngày mai <br> - Ôn lại SQS (visibility timeout, DLQ, long polling) để theo kịp phiên về xử lý bất đồng bộ | 30/10/2026 | 30/10/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html> |
| 7 | - Tham dự First Cloud AI Journey: Community Day tại Bitexco Financial Tower. Sáu phiên: lộ trình học AWS, phát triển phần mềm cùng AI, game serverless của một bạn thực tập sinh, Lambda Web Adapter, xử lý bất đồng bộ với SQS và đóng góp mã nguồn mở cho AWS CDK | 31/10/2026 | 31/10/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html> |

### Kết quả đạt được trong tuần 18:

* Hiểu rõ hơn cách health monitor và dashboard reader nhận ra khi dữ liệu đã cũ hoặc không nhất quán.
* Phiên về SQS ở Community Day cho mình ba điểm để kiểm tra lại trong dự án: visibility timeout phải dài hơn thời gian xử lý, phải có DLQ, và consumer phải chịu được message bị gửi lặp.
* Câu chuyện 863.000 request trong phiên game serverless làm mình để ý hơn tới chi phí khi dùng một dịch vụ sai mục đích.
