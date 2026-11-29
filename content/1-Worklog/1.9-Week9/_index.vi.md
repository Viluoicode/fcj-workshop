---
title: "Worklog Tuần 9"
date: 2026-08-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Biết cách theo dõi một hệ thống trên AWS: metric, log và lịch sử thao tác.
* Tìm hiểu cách kiểm soát chi phí để không bị bất ngờ khi nhận hóa đơn.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc về metric, log, event, dashboard và alarm <br> - Tách bạch hai việc: giám sát (monitoring) và kiểm toán (auditing) | 24/08/2026 | 24/08/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-caf-operations-perspective/observability.html> |
| 3 | - Đọc về CloudWatch metric, namespace, dimension, dashboard và các metric có sẵn của EC2 | 25/08/2026 | 25/08/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |
| 4 | - Đọc về CloudWatch Logs và alarm, xem log group và cách alarm gửi thông báo khi vượt ngưỡng | 26/08/2026 | 26/08/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| 5 | - Đọc về AWS CloudTrail: event history, management event và cách mỗi lệnh gọi API được ghi lại | 27/08/2026 | 27/08/2026 | <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html> |
| 6 | - Đọc về AWS Budgets, Cost Explorer, gắn tag cho tài nguyên và cách tìm tài nguyên bị bỏ quên | 28/08/2026 | 28/08/2026 | <https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html> |

### Kết quả đạt được trong tuần 9:

* Nắm được cách phân biệt: CloudWatch trả lời câu hỏi "hệ thống đang chạy thế nào", còn CloudTrail trả lời "ai đã làm gì, lúc nào".
* Hiểu cách một alarm đổi trạng thái khi metric vượt ngưỡng. Namespace và dimension thì đọc xong vẫn còn hơi trừu tượng với mình.
* Thấy việc gắn tag và đặt Budget nên làm ngay từ đầu, nhất là khi tự làm dự án trên tài khoản cá nhân.
