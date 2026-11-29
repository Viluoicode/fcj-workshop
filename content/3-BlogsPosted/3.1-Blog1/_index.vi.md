---
title: "\"Trên máy mình chạy được mà\": mấy bài học khi đưa dự án lên AWS"
menuTitle: "Blog 1"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

| | |
|---|---|
| **Ngày đăng** | 27/11/2026 |
| **Link bài trên AWS Study Group** | [Xem bài trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2351506108947681/) |
| **Loại bài** | Bài tự viết, dựa trên dự án Job Market AWS Pipeline (mục 5.1) |

## Bài viết nói về gì

Bài kể lại những lần code đã chạy ổn trên máy cá nhân nhưng lại lỗi khi đưa lên AWS, trong lúc tôi làm pipeline thu thập và phân tích tin tuyển dụng (S3, Glue, Step Functions, Athena). Người đọc mà tôi hướng tới là các bạn mới học AWS, nên bài ít thuật ngữ và tập trung vào câu chuyện.

![Sơ đồ kiến trúc Job Market AWS Pipeline](../../../images/5-Workshop/5.1-JobMarket/architecture.png)

## Các ý chính

**1. Chạy lần đầu thì được, chạy lại thì bị chặn.** Mỗi Glue job chỉ được ghi vào đúng thư mục của nó. Lần ghi đầu trong ngày không sao, nhưng khi chạy lại để ghi đè, Spark tạo thêm một file đánh dấu nằm ngoài thư mục được cấp quyền, nên bị `AccessDenied`. Thay vì mở quyền cho cả bucket, tôi chỉ cho phép thêm đúng mấy file đánh dấu đó.

![Lượt chạy lại bị lỗi AccessDenied trên Glue console; account ID đã được che](../../../images/5-Workshop/5.1-JobMarket/glue-accessdenied.jpg)

**2. Cùng một đoạn code, máy chạy được còn AWS thì không.** Máy tôi chạy Spark 3.5, còn Glue 4.0 chạy PySpark 3.3, bản có một lỗi đã được sửa ở bản mới hơn. Test trên máy vì vậy không bắt được. Lỗi này không gây hại vì lúc đó bản mới đang chạy song song với bản cũ để so sánh. Tôi sửa cách ghi và thêm một test mô phỏng đúng phiên bản trên AWS.

![Bản ghi lỗi Column is not iterable, dòng code đã sửa và kết quả test trước và sau](../../../images/5-Workshop/5.1-JobMarket/iceberg-spark33.png)

**3. Những khác biệt nhỏ khác giữa máy và AWS:** máy theo giờ Việt Nam còn AWS theo UTC, nên lượt chạy 1 giờ sáng ở Việt Nam vẫn thuộc ngày hôm trước; công cụ lint muốn dùng cú pháp Python mới mà Glue (Python 3.9) chưa hỗ trợ; và trên AWS mỗi phần chỉ được làm đúng việc của nó.

**4. Ba bước tôi luôn làm trước khi đưa lên AWS:** test với đúng phiên bản AWS đang dùng, kiểm tra trước quyền của từng job, và chạy bản mới song song với bản cũ rồi so kết quả trước khi chuyển hẳn.

![Kết quả script kiểm tra quyền IAM](../../../images/5-Workshop/5.1-JobMarket/check-permissions.png)

## Điều tôi học được khi viết bài

Khi viết lại cho người mới đọc, tôi phải tự giải thích được vì sao lỗi xảy ra mà không dựa vào thuật ngữ. Việc đó giúp tôi hiểu rõ hơn rằng code chạy được trên máy chỉ chứng minh logic đúng, còn môi trường chạy (phiên bản, quyền, múi giờ) là một phần của hệ thống và cũng cần được kiểm tra.
