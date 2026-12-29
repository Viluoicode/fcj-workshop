---
title: "Worklog Tuần 27"
date: 2026-12-29
weight: 27
chapter: false
pre: " <b> 1.27. </b> "
---

### Mục tiêu tuần 27:

* Học nốt phần RDS trong private subnet còn dở từ Tuần 7.
* Bắt đầu Clean Up Job Market: tắt lịch chạy sau lượt chạy cuối.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Học cách đặt RDS trong private subnet: subnet group, security group chỉ mở cổng cho đúng nguồn cần kết nối, và vì sao database không nên có IP công khai. Liên hệ với RDS Postgres của Job Market Radar, phần Tuần 7 mình đọc còn chậm vì chưa vững VPC | 28/12/2026 | 28/12/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html> <br> <https://github.com/Viluoicode/job-market-radar> |
| 3 | - Job Market: lượt chạy lúc 01:00 thành công. Sau đó mình bắt đầu Clean Up bằng bước 1: tắt ba rule EventBridge (pipeline, health monitor, lock janitor) và ba lịch của Job Market Radar, rồi kiểm tra không còn execution nào đang chạy và bảng lock đã trống <br> - Alarm `pipeline-unhealthy` chuyển sang ALARM lúc 11:11. Đây là điều dự kiến, vì health monitor đã ngừng gửi metric và alarm coi việc thiếu metric là không ổn <br> - OnTime Radar vẫn đang chạy, sẽ dọn theo phần B ở 5.2.7 | 29/12/2026 | 29/12/2026 | <https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html> <br> <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> |

### Kết quả đạt được trong tuần 27:

* Trước khi tắt lịch, pipeline Job Market có 105/105 lượt chạy theo lịch thành công, từ 15/09 đến 28/12/2026 (ngày UTC).
* Bước 1 của Clean Up đã xong đúng như hướng dẫn ở 5.1.7: không còn lượt chạy nào dở và lock đã được nhả. Các bước tiếp theo là lưu bằng chứng rồi mới chạy `terraform destroy`.
* Mình cũng thấy alarm `pipeline-unhealthy` hoạt động đúng thiết kế: health monitor ngừng gửi metric thì alarm báo ngay, chứ không im lặng.
