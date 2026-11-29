---
title: "Worklog Tuần 8"
date: 2026-08-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Tìm hiểu serverless và AWS Lambda.
* Tự tạo một Lambda đơn giản để thấy nó chạy thế nào.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc về serverless, so sánh Lambda với một máy EC2 chạy suốt ngày | 17/08/2026 | 17/08/2026 | <https://aws.amazon.com/serverless/> |
| 3 | - Lên văn phòng, trao đổi với các bạn về chỗ khác nhau giữa server truyền thống và serverless <br> - Đọc phần giới thiệu Lambda và kiến trúc hướng sự kiện <br> - Xem ví dụ một luồng đơn giản: API Gateway hoặc S3 gọi Lambda, log được ghi vào CloudWatch | 18/08/2026 | 18/08/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/welcome.html> |
| 4 | - Đọc kỹ hơn các thiết lập của một function: runtime, handler, execution role, memory, timeout, environment variable | 19/08/2026 | 19/08/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/welcome.html> |
| 5 | - Đọc về các nguồn có thể kích hoạt Lambda như S3, EventBridge và API Gateway | 20/08/2026 | 20/08/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/lambda-services.html> |
| 6 | - Tạo một Lambda đơn giản trên console và chạy thử bằng sample event <br> - Mở CloudWatch xem log, đọc cách Lambda tính tiền | 21/08/2026 | 21/08/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html> |

### Kết quả đạt được trong tuần 8:

* Thấy rõ điểm khác lớn nhất: Lambda chỉ chạy và tính tiền khi có sự kiện, còn EC2 chạy liên tục dù không có ai dùng.
* Tạo và chạy thử được một function, xem được log của nó trên CloudWatch.
* Execution role là chỗ mình dễ nhầm: quyền của function nằm ở role gắn vào nó, không phải ở user đang đăng nhập console.
* Cold start và cách chỉnh memory, timeout cho hợp lý thì mình chưa rõ lắm, chắc sẽ gặp lại khi làm dự án.
