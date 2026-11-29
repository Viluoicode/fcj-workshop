---
title: "Worklog Tuần 14"
date: 2026-10-04
weight: 14
chapter: false
pre: " <b> 1.14. </b> "
---

### Mục tiêu tuần 14:

* Thêm test tự động và một vai trò chỉ dùng để đọc dashboard, sau đó deploy lại và lưu bằng chứng.
* Siết lại quyền: mỗi bước của pipeline dùng một role riêng.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Viết thêm test cho dashboard, phần kiểm tra độ mới của dữ liệu và health monitor <br> - Làm dashboard reader: đọc dữ liệu qua AssumeRole và chỉ đọc bản đã publish <br> - Deploy lại và lưu kết quả kiểm tra | 28/09/2026 | 28/09/2026 | <https://docs.pytest.org/> |
| 3 | - Xem lại cấu hình các bucket: private, mã hóa, versioning, chỉ cho phép HTTPS và thời gian lưu dữ liệu | 29/09/2026 | 29/09/2026 | <https://developer.hashicorp.com/terraform/docs> |
| 4 | - Chạy kiểm tra quyền IAM và các bước kiểm tra bảo mật, lưu kết quả có ghi ngày | 30/09/2026 | 30/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html> |
| 5 | - Tách role riêng cho Silver, Gold và crawler; kiểm tra policy bằng IAM Access Analyzer <br> - Chụp ảnh dashboard và chạy bước kiểm tra trước khi bàn giao | 01/10/2026 | 01/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html> |
| 6 | - Sau khi xem lại cấu hình mã hóa bucket, đọc lại phần AWS KMS: key do AWS quản lý và key tự tạo, key policy, và chi phí khi gọi KMS | 02/10/2026 | 02/10/2026 | <https://docs.aws.amazon.com/kms/latest/developerguide/overview.html> |

### Kết quả đạt được trong tuần 14:

* Có thêm test tự động và một dashboard reader chỉ được đọc đúng phần cần thiết.
* Mỗi bước dùng role riêng, nên nếu một bước có vấn đề về quyền thì các bước khác không bị ảnh hưởng.
* Đây là lúc mình dùng lại kiến thức IAM của tuần 3. Tự viết policy thật khó hơn đọc policy mẫu khá nhiều, nhất là khi phải giới hạn đúng resource.
* Đọc lại KMS lần hai thì nắm thêm được sự khác nhau giữa key do AWS quản lý và key tự tạo, nhưng cách key policy kết hợp với IAM policy thì mình vẫn chưa thật rõ.
