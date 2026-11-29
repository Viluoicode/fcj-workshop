---
title: "Worklog Tuần 15"
date: 2026-10-11
weight: 15
chapter: false
pre: " <b> 1.15. </b> "
---

### Mục tiêu tuần 15:

* Xem lại và ghi chép thiết kế tầng Silver đã làm trước đó: cách định danh tin tuyển dụng, vòng đời của tin và kiểm tra chất lượng dữ liệu.
* Tham dự sự kiện AWS ngày 8/10.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xem lại các trường chuẩn của Silver, cách tạo job_id ổn định và dedup_hash để nhận ra cùng một tin ở nhiều nguồn | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html> |
| 3 | - Xem lại phần loại trùng trong cùng một nguồn, chuẩn hóa thời gian và kiểm tra trường bắt buộc | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html> |
| 4 | - Xem lại cách theo dõi vòng đời tin: first_seen_at, last_seen_at, trạng thái còn hoạt động và lý do đổi trạng thái | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html> |
| 5 | - Tham dự AWS for Software & Financial Services Companies Day, tham gia workshop Track B về Kiro và Amazon Bedrock AgentCore | 08/10/2026 | 08/10/2026 | <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html> |
| 6 | - Xem lại bảy quy tắc kiểm tra chất lượng của Silver, và quy tắc chỉ cập nhật con trỏ "latest" khi kiểm tra đã qua | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html> |

### Kết quả đạt được trong tuần 15:

* Có ghi chép đầy đủ hơn về cách Silver định danh tin, theo dõi vòng đời và kiểm tra chất lượng.
* Khi xem lại, mình thấy nhận diện tin trùng giữa các nguồn là chỗ dễ sai nhất, vì cùng một tin có thể khác nhau ở tiêu đề hoặc địa điểm.
* Ở sự kiện, phần nói về việc dữ liệu cần sạch và được quản lý trước khi đưa cho AI khá gần với những gì mình đang làm ở tầng Silver.
