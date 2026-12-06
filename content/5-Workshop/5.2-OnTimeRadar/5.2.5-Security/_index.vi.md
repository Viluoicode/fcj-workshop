---
title: "Dashboard, đăng nhập và bảo mật"
date: 2026-11-23
weight: 5
chapter: false
pre: " <b> 5.2.5. </b> "
---

## Website

Dashboard viết bằng HTML, CSS và JavaScript thuần (khoảng 90 KB, không cần bước build), dùng Chart.js để vẽ biểu đồ. Giao diện có chế độ sáng và tối, dùng được cả trên điện thoại. Có ba trang:

| Trang | Ai được xem | Nội dung |
|---|---|---|
| Tổng quan SLA | quản lý | tỷ lệ đúng hạn, tỷ lệ trễ theo tuần, theo hãng và các khu vực trễ nhiều nhất |
| Tra cứu đơn | CSKH + quản lý | trạng thái hiện tại và toàn bộ dòng thời gian của một vận đơn |
| Cần xử lý | CSKH + quản lý | đơn giao trễ, từng giao thất bại và quá hạn, lọc theo hãng và khu vực |

![Trang Tổng quan SLA: tỷ lệ đúng hạn, biểu đồ tỷ lệ trễ theo tuần, tỷ lệ trễ theo hãng và theo khu vực](../../../../images/5-Workshop/5.2-OnTimeRadar/overview.jpg)

*Trang Tổng quan SLA, ngày 19/11/2026. Email đăng nhập đã được thay bằng địa chỉ ví dụ.*

![Tra cứu đơn ở chế độ tối: trạng thái hiện tại và dòng thời gian có một lần giao thất bại và giao trễ](../../../../images/5-Workshop/5.2-OnTimeRadar/lookup.jpg)

*Tra cứu một vận đơn. Các sự kiện bị chặn được hiển thị kèm lý do vì sao chúng không làm đổi trạng thái.*

![Trang Cần xử lý liệt kê các vận đơn từng giao thất bại](../../../../images/5-Workshop/5.2-OnTimeRadar/attention.jpg)

*Danh sách "Cần xử lý". Bấm vào một dòng sẽ mở dòng thời gian của vận đơn đó.*

## Đăng nhập và vai trò

Nhân viên đăng nhập qua trang có sẵn của Cognito, dùng luồng authorization code kèm PKCE, nên trình duyệt không giữ client secret nào. Token chỉ được lưu trong tab trình duyệt đang mở và hết hạn sau một giờ. Xác thực đa yếu tố là tùy chọn, mỗi người tự bật.

| Yêu cầu | Không có token | Có token, chưa có nhóm | CSKH | Quản lý |
|---|---|---|---|---|
| `GET /shipments...` | 401 | 403 | ✅ | ✅ |
| `GET /sla/summary`, `GET /sla/trend` | 401 | 403 | 403 | ✅ |

Việc kiểm tra diễn ra ở hai lớp:

1. JWT authorizer của API Gateway chặn token thiếu, không hợp lệ hoặc hết hạn bằng mã **401**, trước khi Lambda nào chạy.
2. API Gateway không kiểm tra được nhóm Cognito, nên Lambda làm việc này và trả **403** khi sai vai trò. Có unit test báo lỗi nếu bất kỳ route đọc dữ liệu nào, trừ route kiểm tra sức khỏe, thiếu bước kiểm tra vai trò.

Webhook của hãng không dùng Cognito. Webhook phải gửi kèm một secret trong header.

## Bảo vệ website

- File web nằm trong một bucket S3 private riêng, tách khỏi dữ liệu đơn hàng. Chỉ CloudFront đọc được bucket này, thông qua Origin Access Control.
- CloudFront bắt buộc HTTPS và thêm năm header bảo mật: Content-Security-Policy (không cho trang khác nhúng), HSTS, X-Frame-Options, X-Content-Type-Options và Referrer-Policy.
- Chart.js được tải kèm Subresource Integrity, và mọi giá trị từ API đều được escape trước khi hiển thị.
- Cấu hình CORS của API và URL callback của Cognito chỉ chấp nhận domain của CloudFront và localhost để thử trên máy.

## Bảo vệ API và tài khoản AWS

- **Giới hạn tốc độ:** mỗi route nhận 10 request mỗi giây, đỉnh 20. Request vượt mức nhận 429 ngay ở cổng, nên một đợt dồn request bị chặn trước khi kịp chạy Lambda và đẩy hóa đơn lên. Replayer gửi lại khi gặp 429 một cách an toàn, vì cùng payload sẽ cho cùng một mã sự kiện.
- **Kiểm tra đầu vào:** mã vận đơn, tham số truy vấn và cấu trúc payload đều được kiểm tra, đầu vào sai trả về 400.
- **Quyền tối thiểu:** mỗi role của Lambda chỉ được các thao tác cần thiết trên tài nguyên của stack này.
- **Permissions boundary:** mọi role trong stack đều gắn cùng một boundary. Role deploy chỉ được tạo hoặc sửa role khi có gắn boundary đó, và bị cấm tường minh việc gỡ hay sửa boundary. Kể cả khi token deploy bị đánh cắp cũng không tạo được role quản trị.
- **Không có key dài hạn:** GitHub Actions nhận role tạm thời qua OIDC. Role chỉ tin đúng repository này, nhận diện bằng ID số cố định của chủ sở hữu và repository trên GitHub, và chỉ tin environment production đã được duyệt.

![Tab Permissions của bucket web shipment-sla: Block all public access đang On, và bucket policy chỉ có một statement CloudFrontReadOnly, chỉ cho phép service cloudfront.amazonaws.com](../../../../images/5-Workshop/5.2-OnTimeRadar/s3-web-bpa.jpg)

*Bucket web chặn mọi truy cập công khai; chỉ CloudFront được đọc.*

![Tab Network của DevTools, lọc Doc, request tới trang dashboard trên CloudFront: response header gồm Content-Security-Policy có frame-ancestors none, Strict-Transport-Security max-age 31536000 includeSubDomains, X-Frame-Options DENY, X-Content-Type-Options nosniff và Referrer-Policy no-referrer](../../../../images/5-Workshop/5.2-OnTimeRadar/response-headers.png)

*Response header của trang dashboard trong DevTools: đủ năm header bảo mật mà CloudFront thêm vào. Phần Request headers được thu gọn để không lộ token đăng nhập.*

## Bảo vệ dữ liệu và bảo trì

Ngày 01/12 tôi dành một buổi để rà lại những thứ sẽ cứu mình khi có sự cố, chứ không chỉ chặn người lạ:

- **Bật point-in-time recovery cho DynamoDB.** Nếu lỡ xóa hay ghi sai, tôi khôi phục được bảng về bất kỳ giây nào trong 35 ngày gần nhất.
- **Bật termination protection cho stack.** Lệnh xóa stack bị CloudFormation từ chối cho tới khi tôi tự tắt bảo vệ. Tôi đã thử điều này thật ở phần chạy thử Clean Up (5.2.7).
- **Giữ log CloudWatch 30 ngày** thay vì 14 ngày, để còn đủ log khi cần xem lại một sự cố của tuần trước.
- **Ghim phiên bản các gói NuGet** và để Dependabot kiểm tra NuGet mỗi tháng, nên thư viện không tự đổi giữa hai lần build.

Có một điểm tôi biết nhưng chưa sửa: AWS SDK for .NET v3 đã hết hỗ trợ từ 01/06/2026. Lần rà ngày 01/12, `dotnet list package --vulnerable` không báo lỗ hổng nào đã công bố. Tôi đã thử PR nâng lên v4 do Dependabot tạo nhưng đóng lại, vì v4 bỏ thuộc tính `MetricDatum.TimestampUtc` mà processor đang dùng. Tôi để việc nâng cấp sang sau ngày 16/12 để không động vào hệ thống đang chạy trong lúc chấm bài.
