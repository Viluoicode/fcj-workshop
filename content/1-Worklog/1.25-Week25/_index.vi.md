---
title: "Worklog Tuần 25"
date: 2026-12-18
weight: 25
chapter: false
pre: " <b> 1.25. </b> "
---

### Mục tiêu tuần 25:

* Học cách lưu secret đúng chỗ, cho hướng phát triển secret riêng từng hãng của OnTime Radar.
* Tìm cách sửa alarm bật tắt và chuẩn bị nâng AWS SDK for .NET lên v4.
* Ôn lại phần container còn dở từ Tuần 12, và tự trả lời các câu hỏi về hai dự án.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - So sánh Secrets Manager và SSM Parameter Store: xoay vòng secret tự động, giá và giới hạn. Với webhook secret của OnTime Radar, Parameter Store kiểu SecureString là đủ, còn Secrets Manager hợp khi cần xoay vòng tự động | 14/12/2026 | 14/12/2026 | <https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html> <br> <https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html> |
| 3 | - Tìm cách giảm việc `LateDeliveryAlarm` bật tắt: kéo dài period lên 1 giờ, tăng số datapoint phải vượt ngưỡng, hoặc chỉ gửi email khi vào ALARM. Mình ghi lại các phương án, chưa sửa trên hệ thống đang chạy | 15/12/2026 | 15/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> <br> <https://github.com/Viluoicode/ontime-radar> |
| 4 | - Đọc hướng dẫn chuyển AWS SDK for .NET lên v4, ghi lại những chỗ OnTime Radar sẽ phải sửa, trong đó có `MetricDatum.TimestampUtc` đã bị bỏ | 16/12/2026 | 16/12/2026 | <https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/net-dg-v4.html> <br> <https://github.com/Viluoicode/ontime-radar> |
| 5 | - Ôn lại ECS và Fargate từ Tuần 12: task definition, service, khi nào chọn Fargate thay cho Lambda (tác vụ chạy lâu hơn 15 phút, cần container riêng) | 17/12/2026 | 17/12/2026 | <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html> |
| 6 | - Ôn lại hai dự án theo năm trụ cột Well-Architected và tự trả lời các câu hỏi hay gặp: vì sao chọn SQS FIFO, vì sao Gold dùng Iceberg, marker nằm ở đâu, alarm vì sao bật tắt <br> - Đọc lại hướng dẫn Clean Up của hai dự án để chuẩn bị xóa hạ tầng sau khi chấm | 18/12/2026 | 18/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> <br> <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://github.com/Viluoicode/ontime-radar> |

### Kết quả đạt được trong tuần 25:

* Mình biết nên để secret ở đâu cho từng trường hợp, đủ để làm tiếp hướng secret riêng cho từng hãng.
* Có sẵn phương án sửa alarm bật tắt và danh sách việc cần làm khi nâng SDK lên v4, để làm sau khi bài đã được chấm.
* Pipeline Job Market vẫn chạy ổn: đến 17/12 (ngày UTC) có 94/94 lượt theo lịch thành công.
* Phần container và các câu hỏi về hai dự án giờ mình trả lời được mà không cần nhìn tài liệu.
