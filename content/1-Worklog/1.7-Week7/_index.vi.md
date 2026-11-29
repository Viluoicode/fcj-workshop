---
title: "Worklog Tuần 7"
date: 2026-08-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Biết khi nào dùng cơ sở dữ liệu quan hệ và khi nào dùng NoSQL.
* Tìm hiểu Amazon RDS và Amazon DynamoDB ở mức cơ bản.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lên văn phòng, trao đổi với các bạn thực tập sinh <br> - Đọc phần giới thiệu về cơ sở dữ liệu quan hệ và NoSQL <br> - Xem sơ đồ một ứng dụng kết nối tới database qua VPC, DB subnet group, Security Group và endpoint <br> - Ghi lại câu hỏi cho các ngày sau | 10/08/2026 | 10/08/2026 | <https://aws.amazon.com/what-is/database/> |
| 3 | - Ôn lại kiến thức cơ sở dữ liệu: bảng, khóa chính, quan hệ, index và các câu SQL cơ bản | 11/08/2026 | 11/08/2026 | <https://aws.amazon.com/what-is/database/> |
| 4 | - Đọc về Amazon RDS: database engine, DB instance, backup, snapshot, Multi-AZ và Read Replica | 12/08/2026 | 12/08/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html> |
| 5 | - Đọc cách ứng dụng kết nối an toàn tới RDS: đặt database trong private subnet, mở port qua Security Group, quản lý thông tin đăng nhập | 13/08/2026 | 13/08/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html> |
| 6 | - Đọc về DynamoDB: table, item, partition key, sort key <br> - Tự lập bảng so sánh DynamoDB với RDS | 14/08/2026 | 14/08/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html> |

### Kết quả đạt được trong tuần 7:

* SQL thì quen nên phần RDS đọc khá nhanh. DynamoDB có cách nghĩ khác hẳn: phải thiết kế bảng theo cách sẽ truy vấn, không theo quan hệ giữa các bảng.
* Nhớ được Multi-AZ dùng để dự phòng khi có sự cố, còn Read Replica dùng để chia bớt tải đọc.
* Phần kết nối RDS trong private subnet lại dính tới VPC của tuần trước, mà VPC mình chưa vững, nên ngày thứ 5 đọc khá chậm.
* Chọn partition key thế nào cho tốt thì mình mới hiểu ý tưởng, chưa thử thiết kế một bảng thật.
