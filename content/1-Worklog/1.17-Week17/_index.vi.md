---
title: "Worklog Tuần 17"
date: 2026-10-25
weight: 17
chapter: false
pre: " <b> 1.17. </b> "
---

### Mục tiêu tuần 17:

* Vẽ tiếp phần điều phối, khóa ghi và ranh giới IAM trên sơ đồ kiến trúc.
* So sơ đồ với code Terraform để chắc hai bên khớp nhau.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Vẽ workflow Step Functions: ingestion, Silver, Gold, xác minh crawler và đánh dấu hoàn thành | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html> |
| 3 | - Vẽ khóa ghi bằng DynamoDB và lịch chạy hằng ngày của EventBridge | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html> |
| 4 | - Vẽ ranh giới các IAM role: ingestion, Silver, Gold, crawler, điều phối, giám sát và dashboard reader | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> |
| 5 | - So sơ đồ với các file Terraform trong infra/ và sửa những chỗ chưa khớp | 22/10/2026 | 22/10/2026 | <https://developer.hashicorp.com/terraform/docs> |
| 6 | - Tiếp tục tìm hiểu việc bảo trì dự án: cập nhật thư viện và phiên bản Terraform provider, chạy terraform plan định kỳ để phát hiện cấu hình bị lệch so với code, và theo dõi chi phí hằng tháng | 23/10/2026 | 23/10/2026 | <https://developer.hashicorp.com/terraform/tutorials/state/resource-drift> |

### Kết quả đạt được trong tuần 17:

* Có bản nháp sơ đồ gồm luồng dữ liệu, luồng điều khiển và ranh giới IAM; chưa xuất ra ảnh PNG.
* Khi so với Terraform mới thấy sơ đồ thiếu và lệch vài chỗ. Vẽ lại theo code giúp mình hiểu hệ thống của chính mình rõ hơn.
* Hiểu lại mục đích của khóa ghi DynamoDB: không để hai lượt chạy cùng ghi đè lên một dữ liệu.
* Thấy được terraform plan không chỉ dùng trước khi deploy mà còn để kiểm tra định kỳ xem có ai sửa tay trên console hay không.
