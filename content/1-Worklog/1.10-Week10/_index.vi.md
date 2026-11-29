---
title: "Worklog Tuần 10"
date: 2026-09-06
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Tìm hiểu cách các phần của một ứng dụng giao tiếp với nhau qua hàng đợi (SQS) và topic (SNS).
* Tham gia buổi đầu tiên của chuỗi Prove It.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc về giao tiếp đồng bộ và bất đồng bộ, hệ thống gắn chặt (tightly coupled) và tách rời (loosely coupled) | 31/08/2026 | 31/08/2026 | <https://aws.amazon.com/products/application-integration/> |
| 3 | - Đọc về Amazon SQS: queue, message, producer, consumer, visibility timeout và dead-letter queue | 01/09/2026 | 01/09/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html> |
| 4 | - Đọc sự khác nhau giữa SQS Standard và FIFO, chủ yếu ở thứ tự message và việc chống trùng | 02/09/2026 | 02/09/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html> |
| 5 | - Đọc về Amazon SNS: topic, subscriber, lọc message và mô hình fan-out | 03/09/2026 | 03/09/2026 | <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> |
| 6 | - Tự so sánh SNS với SQS và đọc ví dụ kết hợp hai dịch vụ này | 04/09/2026 | 04/09/2026 | <https://docs.aws.amazon.com/sns/latest/dg/sns-common-scenarios.html> |
| 7 | - Tham gia **Day 01: GOVERN · Observe Before You Act** của chuỗi CloudThinker × FCAJ Prove It cùng Team **HCM15 (Tyrex)** <br> - Trước khi cho AI Agent vào môi trường cloud, nhóm thiết lập identity, quyền tối thiểu và giới hạn hoạt động cho Agent <br> - Dùng Agent chỉ có quyền read-only để rà soát một tài khoản AWS demo, ghi lại các nhận định kèm bằng chứng <br> - Hoàn thành artifact **Agentic Cloud Review** | 05/09/2026 | 05/09/2026 | <https://docs.cloudthinker.io/learn/workshops/prove-it/day-01-govern> |

### Kết quả đạt được trong tuần 10:

* Nắm được ý chính: queue giúp bên gửi và bên nhận không phải chờ nhau, còn topic giúp một message đến được nhiều nơi cùng lúc.
* Visibility timeout là khái niệm mình phải đọc lại mấy lần mới hiểu vì sao một message có thể bị xử lý hai lần.
* Chọn Standard hay FIFO tùy vào việc thứ tự có quan trọng hay không. Mình ghi lại điểm này để dùng khi làm dự án.
* Ở Day 01, mình thấy cấp quyền cho AI Agent cũng phải cẩn thận như cấp quyền cho người: chỉ cho read-only, và nhận định nào cũng phải có bằng chứng đi kèm.
