---
title: "Worklog Tuần 26"
date: 2026-12-25
weight: 26
chapter: false
pre: " <b> 1.26. </b> "
---

### Mục tiêu tuần 26:

* Học lại những phần các tuần lý thuyết còn ghi là chưa nắm: điều kiện trong IAM policy, key policy của KMS, cách chọn partition key, cold start của Lambda và REST API so với HTTP API.
* Xem lại chi phí tháng 12 của tài khoản.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc thứ tự AWS đánh giá một request: deny tường minh thắng, rồi tới allow, mặc định là từ chối <br> - Học cách viết Condition (so sánh chuỗi, ARN, nhiều điều kiện trong một statement). Tuần 3 mình ghi là vẫn phải tra tài liệu với phần này. Đối chiếu với trust policy OIDC của OnTime Radar, chỉ tin đúng ID của chủ sở hữu và repository | 21/12/2026 | 21/12/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition.html> <br> <https://github.com/Viluoicode/ontime-radar> |
| 3 | - Xem chi phí tháng 12 trên Billing và Cost Explorer (đăng nhập root vì user IAM chưa có quyền xem billing) <br> - Đọc key policy của KMS: key policy là cửa đầu tiên, IAM policy chỉ có tác dụng khi key policy cho phép tài khoản dùng IAM. Đây là phần Tuần 5 mình ghi là chưa rõ | 22/12/2026 | 22/12/2026 | <https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html> <br> <https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html> |
| 4 | - Học cách chọn partition key để tải chia đều, tránh một key bị dồn quá nhiều request <br> - Đối chiếu với bảng của OnTime Radar: khóa theo từng vận đơn nên tải tự trải đều, còn bảng lock của Job Market chỉ có một item nhưng mỗi ngày ghi vài lần nên không có vấn đề | 23/12/2026 | 23/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html> <br> <https://github.com/Viluoicode/ontime-radar> <br> <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> |
| 5 | - Đọc lại vòng đời môi trường chạy của Lambda (init, invoke, shutdown) và vì sao cold start xảy ra <br> - Học cách memory quyết định luôn lượng CPU, nên tăng memory đôi khi làm hàm chạy nhanh hơn và không tốn hơn. Liên hệ lại lần giảm cold start của Job Market Radar ngày 30/11 | 24/12/2026 | 24/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html> <br> <https://docs.aws.amazon.com/lambda/latest/dg/configuration-memory.html> <br> <https://github.com/Viluoicode/job-market-radar> |
| 6 | - So sánh REST API và HTTP API của API Gateway: HTTP API rẻ hơn và có sẵn JWT authorizer, còn REST API có thêm usage plan, API key và kiểm tra request <br> - Viết lại lý do OnTime Radar chọn HTTP API, phần Tuần 11 mình ghi là chưa tự chọn được | 25/12/2026 | 25/12/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html> <br> <https://github.com/Viluoicode/ontime-radar> |

### Kết quả đạt được trong tuần 26:

* Mình tự đọc được một IAM policy có Condition mà không phải tra từng dòng.
* Hiểu key policy và IAM policy phối hợp với nhau thế nào, phần còn thiếu của KMS từ Tuần 5 và Tuần 24.
* Trả lời được vì sao OnTime Radar dùng HTTP API và vì sao khóa của bảng chia theo vận đơn, thay vì chỉ nói là "làm theo hướng dẫn".
* Hiểu cold start đủ để giải thích lần tối ưu của Job Market Radar: phần lớn thời gian nằm ở bước init, nên giữ ấm và giảm thư viện nạp lúc khởi động có tác dụng hơn là tăng timeout.
