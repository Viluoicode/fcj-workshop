---
title: "Worklog Tuần 4"
date: 2026-07-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Làm quen với Amazon EC2, dịch vụ máy chủ ảo cơ bản nhất của AWS.
* Biết cần chuẩn bị những gì khi tạo một instance: AMI, loại instance, mạng và ổ đĩa.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc về EC2: instance là gì, các nhóm instance (general purpose, compute, memory...) và mỗi nhóm hợp với loại công việc nào | 20/07/2026 | 20/07/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html> |
| 3 | - Đọc về AMI, vòng đời của instance (running, stopped, terminated) và user data | 21/07/2026 | 21/07/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html> |
| 4 | - Lên văn phòng, gặp các bạn thực tập sinh cùng trường <br> - Cùng tạo group trên Portal để tiện trao đổi <br> - Nói chuyện về quá trình thực tập và cùng xem lại nội quy văn phòng | 22/07/2026 | 22/07/2026 | |
| 5 | - Đọc về Security Group, key pair, public/private IP, Elastic IP và các cách kết nối vào instance | 23/07/2026 | 23/07/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html> |
| 6 | - Đọc về EBS: các loại volume, snapshot và quan hệ giữa instance với volume | 24/07/2026 | 24/07/2026 | <https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html> |

### Kết quả đạt được trong tuần 4:

* Biết các bước chính để dựng một máy chủ trên EC2 và mỗi bước cần chọn gì.
* Bảng các loại instance khá dài, mình chỉ nhớ các nhóm lớn; khi phải chọn cụ thể chắc vẫn cần tra lại.
* Nắm được ý: stop thì dữ liệu trên EBS vẫn còn, terminate thì có thể mất, nên snapshot là cách để sao lưu.
* Có nhóm chung với các bạn cùng trường để hỏi nhau khi học.
