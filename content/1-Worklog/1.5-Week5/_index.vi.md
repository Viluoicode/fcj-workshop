---
title: "Worklog Tuần 5"
date: 2026-08-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Tìm hiểu Amazon S3 và cách bảo vệ dữ liệu trong bucket.
* Cài AWS CLI để bắt đầu thao tác bằng dòng lệnh thay vì chỉ dùng console.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc về object storage và các khái niệm của S3: bucket, object, key, prefix, Region | 27/07/2026 | 27/07/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> |
| 3 | - Đọc về quyền truy cập S3: Block Public Access, bucket policy và IAM policy <br> - Đọc về mã hóa phía server (SSE-S3 và SSE-KMS), từ đó tìm hiểu thêm AWS KMS | 28/07/2026 | 28/07/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html> <br> <https://docs.aws.amazon.com/kms/latest/developerguide/overview.html> |
| 4 | - Đọc về versioning, storage class và lifecycle rule | 29/07/2026 | 29/07/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html> |
| 5 | - Cài AWS CLI, cấu hình credentials, profile và Region mặc định | 30/07/2026 | 30/07/2026 | <https://docs.aws.amazon.com/cli/latest/userguide/getting-started-quickstart.html> |
| 6 | - Chạy thử các lệnh `aws sts get-caller-identity`, `aws configure list`, `aws s3 ls`, `aws s3 cp` và `aws s3 sync` | 31/07/2026 | 31/07/2026 | <https://docs.aws.amazon.com/cli/latest/reference/s3/> |

### Kết quả đạt được trong tuần 5:

* Hiểu S3 không có thư mục thật; "thư mục" thấy trên console thực ra chỉ là prefix của key.
* Biết nên để Block Public Access bật sẵn và chỉ mở quyền qua policy khi thật sự cần.
* KMS là phần mình chưa nắm được. Mình hiểu SSE-KMS dùng key do KMS quản lý, nhưng chưa rõ key policy và IAM policy phối hợp với nhau thế nào, và khi nào đáng dùng SSE-KMS thay cho SSE-S3. Mình để phần này đọc lại sau.
* Cài xong CLI và chạy được các lệnh S3 cơ bản. Lệnh `aws sts get-caller-identity` giúp kiểm tra đang dùng đúng tài khoản trước khi chạy các lệnh khác.
