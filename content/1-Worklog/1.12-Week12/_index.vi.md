---
title: "Worklog Tuần 12"
date: 2026-09-20
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Làm quen với container và các dịch vụ container của AWS (ECR, ECS, Fargate).
* Thi đấu Day 03 của chuỗi Prove It.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc nhập môn về container, so sánh container với máy ảo | 14/09/2026 | 14/09/2026 | <https://aws.amazon.com/what-are-containers/> |
| 3 | - Đọc về Docker: image, container, Dockerfile, registry, port mapping, volume và biến môi trường | 15/09/2026 | 15/09/2026 | <https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/> |
| 4 | - Đọc về Amazon ECR: repository, tag, cách đăng nhập để push/pull image và lifecycle policy | 16/09/2026 | 16/09/2026 | <https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html> |
| 5 | - Đọc về Amazon ECS: cluster, task definition, task, service và desired count | 17/09/2026 | 17/09/2026 | <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html> |
| 6 | - Đọc về AWS Fargate, so sánh ECS chạy trên EC2 với ECS chạy trên Fargate <br> - Phác thảo sơ đồ một ứng dụng container đơn giản để tự kiểm tra lại | 18/09/2026 | 18/09/2026 | <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html> |
| 7 | - Thi đấu **Day 03: OPERATE · Prove It Arena** cùng Team **HCM15 (Tyrex)** <br> - Rà soát nhanh một môi trường cloud hoàn toàn mới và xử lý sự cố được đưa vào giữa chừng, trong thời gian giới hạn <br> - Chia vai trò, lập Environment Map, thu thập bằng chứng có timestamp và dựng Causal Graph <br> - Hoàn thành **Investigation Dossier** và phần Final Defence <br> - Kết quả riêng Day 03 chưa như kỳ vọng; tính chung cả ba ngày, nhóm nhận giải **Nhóm HCM có bài thi ấn tượng nhất** | 19/09/2026 | 19/09/2026 | <https://docs.cloudthinker.io/learn/workshops/prove-it/day-03-prove-it-arena> |

### Kết quả đạt được trong tuần 12:

* Hiểu container gọn hơn máy ảo vì dùng chung nhân hệ điều hành của máy chủ, còn image giống như cái khuôn để tạo ra container.
* Các khái niệm của ECS (task definition, task, service) chồng lên nhau nhiều tầng. Mình mới hình dung được quan hệ giữa chúng, chưa tự chạy thử.
* Day 03 cho thấy nhóm còn yếu ở chia vai trò, quản lý thời gian và bảo vệ kết luận khi bị hỏi lại.
* Khép lại 12 tuần lý thuyết. Kiến thức khá rộng nên nhiều phần mình mới dừng ở mức biết; phần nào dự án cần đến thì mình sẽ học kỹ hơn lúc đó.
