---
title: "Worklog Tuần 3"
date: 2026-07-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Tìm hiểu IAM, vì gần như dịch vụ AWS nào cũng cần đến quyền truy cập.
* Nắm sự khác nhau giữa user, group, role và policy.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lên văn phòng, xem lại hai video sự kiện trước trên kênh YouTube **AWS Study Group** <br> - Đọc lại tài liệu học được chia sẻ trên Notion và ghi chú những phần liên quan tới IAM | 13/07/2026 | 13/07/2026 | |
| 3 | - Đọc về authentication và authorization, IAM user và user group | 14/07/2026 | 14/07/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> |
| 4 | - Đọc cấu trúc một IAM policy dạng JSON (Effect, Action, Resource, Condition) và thử đọc vài policy mẫu trong tài liệu | 15/07/2026 | 15/07/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html> |
| 5 | - Đọc về IAM role và temporary credentials, ghi chú chỗ khác nhau giữa user và role | 16/07/2026 | 16/07/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> |
| 6 | - Đọc phần best practices: least privilege, MFA, password policy và cách quản lý access key | 17/07/2026 | 17/07/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |

### Kết quả đạt được trong tuần 3:

* Nắm được cách chia vai: user dành cho người, role dành cho dịch vụ hoặc ai cần quyền tạm thời, còn policy là nơi ghi quyền cụ thể.
* Đọc được các policy đơn giản. Với policy có Condition hoặc nhiều statement đan nhau thì mình vẫn phải tra tài liệu.
* Hiểu lý do nên dùng role thay vì để access key lâu dài trong code.
* Ghi chú từ video và Notion giúp mình có danh sách chủ đề cần học cho các tuần sau.
