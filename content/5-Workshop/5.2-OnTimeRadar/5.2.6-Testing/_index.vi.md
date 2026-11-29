---
title: "Giám sát và kiểm thử"
date: 2026-11-23
weight: 6
chapter: false
pre: " <b> 5.2.6. </b> "
---

## Alarm

| Alarm | Báo động khi | Vì sao thiết kế như vậy |
|---|---|---|
| `LateDeliveryAlarm` | số đơn trễ chiếm từ 20% số đơn đã giao trở lên trong 2 trên 3 khung 15 phút liên tiếp, chỉ tính khung có ít nhất 10 đơn đã giao | Phiên bản đầu báo theo "5 đơn trễ mỗi giờ" và bật tắt ba lần trong một buổi sáng khi lưu lượng tăng (xem 5.2.8). Tỷ lệ phải kéo dài thì ít báo nhầm hơn nhưng vẫn bắt được sự cố thật |
| `DlqAlarm` | dead-letter queue có ít nhất một message | Message đã lỗi năm lần cần người xem xét |

Cả hai alarm gửi email qua SNS: một lần khi chuyển sang ALARM và một lần khi trở về OK. Email về giao trễ có link tới trang "Cần xử lý". Đánh đổi là sự cố thật được báo sau khoảng 30–45 phút thay vì ngay lập tức.

Mọi log của Lambda được giữ trong CloudWatch Logs 14 ngày.

![Danh sách alarm trên CloudWatch lọc theo shipment-sla: LateDeliveryAlarm với điều kiện tỷ lệ giao trễ từ 20 phần trăm trong 2 điểm dữ liệu trong 45 phút, và DlqAlarm với điều kiện có từ 1 message, cả hai đều OK](../../../../images/5-Workshop/5.2-OnTimeRadar/cloudwatch-alarms.jpg)

*Hai alarm của OnTime Radar và điều kiện của từng alarm.*

![Email từ AWS Notifications ngày 16/11/2026: alarm shipment-sla-LateDeliveryAlarm chuyển từ OK sang ALARM vì 5 đơn trễ trong một giờ, ngưỡng 5,0 trong 1 khung 3600 giây; account ID đã được che](../../../../images/5-Workshop/5.2-OnTimeRadar/alarm-email.jpg)

*Email cảnh báo thật ngày 16/11/2026 từ **phiên bản đầu** của alarm: báo khi có từ 5 đơn trễ trong một giờ. Kiểu đếm thô này báo cả khi lưu lượng thấp, nên ngày 19/11 tôi đổi sang tỷ lệ trễ kéo dài 2 trên 3 khung như bảng ở trên. Account ID đã được che.*

## Kiểm tra hằng ngày

Một lệnh chỉ đọc kiểm tra toàn bộ hệ thống trong khoảng 40 giây:

```powershell
.\tools\daily-check.ps1 -SaveTo docs\evidence
```

Kết quả lúc 18:16 ngày 23/11/2026:

| # | Hạng mục | Kết quả |
|---|---|---|
| 1 | Stack CloudFormation | `UPDATE_COMPLETE` |
| 2 | Lịch của replayer | `ENABLED` |
| 3 | Replayer trong một giờ qua | 4 lượt, gửi 404 sự kiện, 0 lỗi; đã phát lại 13.580/98.202 đơn |
| 4 | Lambda trong 24 giờ qua | 0 lỗi, 0 lần bị giới hạn |
| 5 | SQS và DLQ | 0 message chờ, DLQ 0 |
| 6 | Event lake hôm nay | 688 file trong `events/dt=2026-11-23/` |
| 7 | CloudWatch alarm | cả hai OK |
| 8 | API | `/health` trả 200, báo cáo không có token trả 401 |
| 9 | Website | HTTP 200, đủ 4/4 header mà lệnh này kiểm tra (Referrer-Policy xem ở 5.2.5) |
| 10 | Email cảnh báo | 1 đăng ký đã xác nhận |

Mọi hạng mục đều đạt. Lệnh in ra 11 dòng vì hạng mục 3 chiếm hai dòng.

## Kiểm thử tự động

`dotnet test` chạy hơn 200 test (ngày 23/11 ghi nhận 212 test) mà không cần AWS hay Docker:

- **Core:** quy tắc trạng thái, ba adapter và bộ giả lập.
- **Service:** code thật của API, processor và tầng lưu trữ, chạy trên các bản giả nhỏ trong bộ nhớ của DynamoDB, SQS, S3 và Athena. Bản giả báo lỗi với bất kỳ lệnh nào nó không hiểu, nên thay đổi code không thể âm thầm bỏ qua nó.

Để chứng minh test bắt được lỗi thật, tôi cố ý làm hỏng code ở ba chỗ dễ sai và kiểm tra test có báo lỗi không (mutation testing):

| Vùng | Lỗi cố ý | Kết quả |
|---|---|---|
| Tầng lưu trữ | coi mọi điều kiện ghi thất bại là bản trùng | test báo lỗi |
| Processor | bỏ quy tắc FIFO sau khi một message trong batch bị lỗi | 2 test báo lỗi |
| Phân quyền | bỏ kiểm tra vai trò khỏi `/sla/trend` | 2 test báo lỗi |

GitHub Actions chạy build, test và `sam validate --lint` ở mỗi lần push.

## Kiểm thử chaos trên API đã deploy

Kiểm thử này gửi lưu lượng cố ý lộn xộn tới API thật, rồi so trạng thái cuối cùng với một bộ đáp án được tạo riêng. Tôi chạy lần đầu ngày 23/11. Khi đọc lại kết quả, tôi thấy mọi bản trùng đều đến trong vòng 5 phút nên bị SQS loại hết, tức là lớp chặn trùng ở DynamoDB chưa được thử trên AWS. Vì vậy ngày 24/11 tôi thêm một đợt cuối: gửi lại 50 bản khi đã quá 5 phút.

| Mục | 23/11, 11:42 UTC | 24/11, 12:12 UTC |
|---|---|---|
| Vận đơn / sự kiện khác nhau | 87 / 480 | 92 / 518 |
| Webhook đã gửi, tính cả payload hỏng | 2.375 (24 hỏng) | 2.533 (25 hỏng) |
| Số bản trung bình mỗi sự kiện | khoảng 4,9 | khoảng 4,8 |
| Nhận (202) / từ chối (400) | 2.351 / 24 | 2.508 / 25 |
| Bản gửi lại sau 5 phút bị DynamoDB chặn | chưa có đợt này | 50 / 50 |
| Bản ghi lịch sử trong DynamoDB | 480, mỗi sự kiện một bản | 518, mỗi sự kiện một bản |
| Sai lệch so với đáp án | **0** | **0** |
| DLQ trước → sau | 0 → 0 | 0 → 0 |
| Thời gian từ lúc nhận đến lúc xử lý xong, p50 / p95 / max | 17 / 40 / 192 ms | 17 / 42 / 519 ms |

Trước lượt 12:12 còn một lượt **không đạt** lúc 11:42 UTC ngày 24/11: chỉ 41/50 bản gửi lại được DynamoDB nhận ra là trùng, và 6 webhook bị từ chối với mã 429 sau khi đã thử đủ số lần. Trạng thái và lịch sử vẫn khớp đáp án, nên tôi đọc log trước khi kết luận. Lỗi nằm ở công cụ kiểm thử. Giữa lượt, việc gửi bị gián đoạn khoảng 5 phút (chưa xác nhận được nguyên nhân, có thể do máy ngủ), sau đó công cụ gửi dồn để đuổi kịp lịch và vượt giới hạn của API Gateway. Công cụ cũng tính mốc 5 phút từ bản đầu tiên thay vì bản cuối cùng, nên 9 bản gửi lại vẫn nằm trong một cửa sổ chống trùng mới của SQS và bị loại trước khi tới DynamoDB. Tôi sửa hai chỗ này rồi chạy lại lúc 12:12.

Dữ liệu kiểm thử dùng mã vận đơn bắt đầu bằng `DEMO`, nên không ảnh hưởng tới báo cáo SLA.

## Kịch bản demo

`tools/demo.ps1` đi qua năm cảnh, mỗi cảnh là một vấn đề của khách hàng và cách hệ thống giải quyết:

| Cảnh | Vấn đề | Hệ thống chứng minh |
|---|---|---|
| 1 | mỗi hãng một định dạng | 3 webhook khác nhau cho ra cùng một trạng thái |
| 2 | trùng lặp và sai thứ tự | 8 webhook vẫn kết thúc ở `Delivered`; bản trùng bị loại, bản cũ là `Stale`, bản đi lùi là `Rejected` |
| 3 | CSKH phải mở nhiều trang | một lần gọi API trả về toàn bộ dòng thời gian thật |
| 4 | chỉ biết giao trễ khi khách phàn nàn | đơn trễ → alarm → email trong vài phút |
| 5 | chọn hãng theo cảm tính | tỷ lệ đúng hạn theo hãng và khu vực từ Athena |

