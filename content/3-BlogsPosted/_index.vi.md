---
title: "Các bài blog đã đăng"
date: 2026-11-27
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Các bài dưới đây được đăng trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) trong thời gian thực tập.

### [Blog 1 - "Trên máy mình chạy được mà": mấy bài học khi đưa dự án lên AWS](3.1-blog1/)

Những lần code chạy ổn trên máy nhưng lỗi khi lên AWS trong dự án Job Market: quyền IAM chặn file đánh dấu của Spark, khác phiên bản PySpark giữa máy và Glue, và khác múi giờ. Tôi chọn chủ đề này vì đây là lỗi người mới rất hay gặp mà ít khi được kể lại.

### [Blog 2 - Terraform hay AWS SAM? Chuyện mình dùng cả hai](3.2-blog2/)

So sánh Terraform (Job Market) và AWS SAM (OnTime Radar) từ trải nghiệm thật: cách giữ state, `terraform plan`, stack 40 resource của SAM, lỗi `.gitignore` suýt làm lộ secret và việc tắt lịch chạy ở lần deploy đầu. Tôi chọn chủ đề này vì "nên dùng công cụ nào" là câu hỏi người mới học hạ tầng dưới dạng code hay gặp.

### [Blog 3 - Đơn đã giao rồi, sao hệ thống lại báo đang giao? Chuyện xử lý sự kiện trùng và sai thứ tự với SQS FIFO + DynamoDB](3.3-blog3/)

Cách OnTime Radar giữ đúng trạng thái đơn khi webhook bị gửi trùng hoặc đến sai thứ tự: SQS FIFO lọc trước, DynamoDB chặn phần còn lại, và luật nghiệp vụ quyết định sự kiện nào được áp dụng. Bài có kết quả kiểm thử trên AWS và cả những giới hạn chưa xử lý được. Tôi chọn chủ đề này vì hệ thống nào nhận sự kiện từ bên ngoài cũng có thể gặp.

