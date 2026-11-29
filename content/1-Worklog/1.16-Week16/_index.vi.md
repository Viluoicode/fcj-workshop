---
title: "Worklog Tuần 16"
date: 2026-10-18
weight: 16
chapter: false
pre: " <b> 1.16. </b> "
---

### Mục tiêu tuần 16:

* Xem lại tầng Gold, Glue Catalog và Athena đã làm trước đó.
* Bắt đầu vẽ sơ đồ kiến trúc bằng icon AWS.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xem lại bảng fact_job_posting và cách loại trùng giữa các nguồn | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/athena/latest/ug/what-is.html> |
| 3 | - Xem lại demand_by_role, role_opportunity và cách gom role theo tiêu đề tin | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/athena/latest/ug/what-is.html> |
| 4 | - Xem lại Glue Crawler, Data Catalog, Athena workgroup và giới hạn dữ liệu quét <br> - Chạy thử các truy vấn phân tích trong sql/athena_analysis.sql | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/athena/latest/ug/what-is.html> |
| 5 | - Liệt kê các dịch vụ, luồng dữ liệu và luồng điều khiển cần vẽ, rồi bắt đầu sơ đồ trên draw.io | 15/10/2026 | 15/10/2026 | |
| 6 | - Tìm hiểu cách bảo trì (maintain) dự án sau khi đã deploy: khi một lượt chạy lỗi thì kiểm tra ở đâu, chạy lại một ngày bị lỗi thế nào, và dọn dữ liệu cũ ra sao <br> - Đọc phần Operational Excellence trong AWS Well-Architected để tham khảo | 16/10/2026 | 16/10/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html> |

### Kết quả đạt được trong tuần 16:

* Nắm lại được ba bảng Gold và cách Athena chỉ đọc những partition đã publish.
* Giới hạn dữ liệu quét trên workgroup giúp mình yên tâm hơn về chi phí khi chạy thử truy vấn.
* Sơ đồ kiến trúc (docs/diagrams/AWS architecture.drawio) mới có khung, chưa đủ chi tiết.
* Bắt đầu nghĩ tới việc bảo trì dự án lâu dài, không chỉ deploy cho chạy được. Mình chưa có quy trình rõ ràng, mới dừng ở mức ghi chú những việc cần làm khi một lượt chạy bị lỗi.
