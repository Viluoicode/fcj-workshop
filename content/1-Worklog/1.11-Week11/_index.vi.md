---
title: "Worklog Tuần 11"
date: 2026-09-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Tìm hiểu Amazon API Gateway và cách nó kết hợp với Lambda, EventBridge.
* Tham gia Day 02 của chuỗi Prove It.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn lại kiến thức API: client/server, HTTP method, status code, header, JSON | 07/09/2026 | 07/09/2026 | <https://aws.amazon.com/what-is/api/> |
| 3 | - Đọc về API Gateway: REST API và HTTP API, route, stage, deployment, tích hợp với Lambda | 08/09/2026 | 08/09/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html> |
| 4 | - Lên văn phòng, trao đổi với các bạn về kiến trúc serverless <br> - Cùng xem lại đường đi của một request từ client qua API Gateway tới Lambda <br> - Xem EventBridge đưa event tới target ra sao và so với SNS, SQS | 09/09/2026 | 09/09/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html> |
| 5 | - Đọc về cách bảo vệ API: phân quyền bằng IAM, API key, throttling, CORS, kiểm tra dữ liệu đầu vào và ghi log | 10/09/2026 | 10/09/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/security.html> |
| 6 | - Đọc về Amazon EventBridge: event bus, rule, target, schedule <br> - Lập bảng so sánh EventBridge, SNS và SQS | 11/09/2026 | 11/09/2026 | <https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html> |
| 7 | - Tham gia **Day 02: INVESTIGATE · From Signal to Root Cause** cùng Team **HCM15 (Tyrex)** <br> - Điều tra một môi trường cloud bị cố ý cấu hình sai, không chấp nhận ngay câu trả lời đầu tiên của Agent <br> - Đặt nhiều giả thuyết song song và kiểm chứng từng giả thuyết bằng bằng chứng <br> - Lập Evidence Table, Causal Graph và viết **Incident Report**; bài nộp đạt **93,6/100 điểm** | 12/09/2026 | 12/09/2026 | <https://docs.cloudthinker.io/learn/workshops/prove-it/day-02-investigate> |

### Kết quả đạt được trong tuần 11:

* Hình dung được đường đi cơ bản: client gọi API Gateway, API Gateway gọi Lambda, rồi kết quả trả ngược lại.
* REST API và HTTP API khác nhau ở tính năng và giá. Mình mới biết sơ qua, chưa tự chọn được cho một trường hợp cụ thể.
* EventBridge, SNS và SQS rất dễ lẫn. Lập bảng so sánh xong thì mình thấy rõ hơn mỗi dịch vụ hợp với kiểu tình huống nào.
* Day 02 đạt 93,6/100. Bài học lớn nhất là không tin câu trả lời đầu tiên, kể cả của AI, khi chưa có bằng chứng.
