---
title: "OnTime Radar - Shipment SLA Service"
date: 2026-11-23
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## Vấn đề

Một shop bán hàng online ở Việt Nam thường giao hàng qua hai đến bốn hãng vận chuyển cùng lúc, ví dụ GHN, GHTK và J&T. Mỗi hãng có bộ mã trạng thái riêng, trang tra cứu riêng và định dạng webhook riêng. Thực tế điều này gây ra bốn vấn đề:

- Nhân viên chăm sóc khách hàng phải mở nhiều trang web chỉ để trả lời một câu: "đơn của tôi đang ở đâu?"
- Shop chỉ biết đơn bị giao trễ khi khách phàn nàn.
- Không ai nói được hãng nào giao đúng hạn ở khu vực nào, nên việc chọn hãng dựa vào cảm tính.
- Webhook có thể đến hai lần hoặc sai thứ tự, khiến trạng thái đơn bị nhảy lùi.

## Tôi đã xây dựng gì

OnTime Radar là một backend serverless kèm dashboard web. Hệ thống nhận sự kiện trạng thái từ mọi hãng và giữ một dòng thời gian đáng tin cậy cho mỗi vận đơn:

1. **Một mô hình trạng thái chung.** Mỗi hãng có một adapter nhỏ để chuyển mã của hãng về tám trạng thái chung.
2. **Đúng thứ tự, không trùng lặp.** Sự kiện của cùng một vận đơn được xử lý lần lượt. Sự kiện lặp lại bị bỏ qua, còn cập nhật đến muộn hoặc vô lý được ghi lại nhưng không làm đổi trạng thái.
3. **Tra cứu ở một chỗ.** Một lần gọi API trả về trạng thái hiện tại và toàn bộ lịch sử của vận đơn.
4. **Cảnh báo sớm.** Khi tỷ lệ đơn giao trễ duy trì ở mức cao, CloudWatch bật alarm và SNS gửi email kèm link tới danh sách đơn cần xử lý.
5. **Báo cáo SLA.** Mọi sự kiện được lưu thêm vào S3, và Athena trả lời các câu hỏi như "tỷ lệ đúng hạn theo hãng và khu vực trong 30 ngày qua".
6. **Dashboard có phân quyền.** Nhân viên đăng nhập bằng Cognito. Tài khoản CSKH được tra cứu đơn, còn tài khoản quản lý xem thêm được báo cáo SLA.

Lưu lượng là dữ liệu thật được phát lại: một Lambda chạy theo lịch phát lại khoảng 98.000 đơn hàng lịch sử của bộ dữ liệu công khai Olist dưới dạng webhook của hãng, mỗi 15 phút một lần. Ngày đặt hàng, ngày giao, ngày hẹn giao và khu vực lấy từ bộ dữ liệu. Tên hãng, mã vận đơn và các bước đang vận chuyển là giả lập.

## Demo

Dashboard cần đăng nhập Cognito, nên phần demo tôi dựng từ kết quả các lệnh chạy thật trên hệ thống ngày 06/12/2026: kiểm tra hằng ngày, dòng thời gian của một vận đơn trong DynamoDB, báo cáo SLA bằng Athena, lịch sử alarm tuần Black Friday 2017, hàng đợi và quota Lambda. Xen giữa là sơ đồ kiến trúc, ảnh dashboard và ảnh lần chạy thử Clean Up. Video không có giọng đọc, phần giải thích nằm ở phụ đề.

<video controls preload="metadata" width="100%" title="Demo OnTime Radar">
  <source src="../../../videos/ontime-radar-demo.mp4" type="video/mp4">
</video>


## Ai sử dụng

| Người dùng | Vai trò đăng nhập | Họ cần gì |
|---|---|---|
| Chăm sóc khách hàng | `cskh` | Trả lời "đơn tôi đâu?" trong vài giây |
| Nhân viên vận hành | `cskh` | Biết ngay đơn nào đang gặp vấn đề |
| Quản lý vận hành | `manager` | So sánh các hãng theo khu vực bằng số liệu thật |
| Hệ thống của hãng vận chuyển | webhook secret | Đẩy cập nhật trạng thái |

## Các dịch vụ AWS sử dụng

API Gateway (HTTP API), AWS Lambda (.NET 10, arm64), Amazon SQS FIFO, Amazon DynamoDB, Amazon S3, AWS Glue Data Catalog, Amazon Athena, Amazon EventBridge Scheduler, Amazon Cognito, Amazon CloudFront, Amazon CloudWatch, Amazon SNS, AWS IAM và AWS SAM / CloudFormation. Việc deploy chạy từ GitHub Actions qua OIDC.

## Trạng thái dự án (06/12/2026)

| Phần | Trạng thái |
|---|---|
| Webhook, xử lý đúng thứ tự, timeline trên DynamoDB, event lake trên S3 | Đã deploy và đang chạy |
| Phát lại dữ liệu Olist mỗi 15 phút | Chạy từ 16/11; đến trưa 06/12 đã gửi 37.460/98.202 đơn (38,1%) |
| Kiểm tra hằng ngày 10 hạng mục | Lần gần nhất 12:51 ngày 06/12: 11/11 dòng đạt, DLQ 0, cả hai alarm OK |
| Số liệu vận hành 16/11–01/12 | 16/16 ngày, 1.510 lượt replayer, 29.460 vận đơn, 147.872 sự kiện, 0 lỗi Lambda, mỗi sự kiện đúng một dòng trong event lake (xem 5.2.6) |
| Báo cáo SLA bằng Athena và API | Đã deploy |
| Dashboard web trên CloudFront có đăng nhập Cognito | Đã deploy |
| Alarm và email cảnh báo | Đã deploy; đã xác nhận đăng ký email |
| CI/CD qua GitHub Actions + OIDC có bước duyệt | Hoạt động từ 20/11 |
| Test tự động | 242 test đạt (30/11) |
| Ghi chép quyết định kiến trúc (ADR) | 4 bản: SQS FIFO, DynamoDB một bảng, serverless không VPC, deploy qua OIDC |
| Kiểm thử chaos trên API đã deploy | Đạt ngày 23/11 và 24/11 (xem 5.2.6) |
| Chi phí đo được từ Cost Explorer | Đã xong, 16/11–05/12: khoảng 1,25–2,59 USD mỗi tháng (xem 5.2.7) |
| Bản ước tính Pricing Calculator đã lưu | Đã xong (khoảng 3,04 USD mỗi tháng, xem 5.2.7) |
| Chạy thử Clean Up trên stack tạm | Đạt ngày 02/12 (xem 5.2.7) |
| Quota Lambda chạy đồng thời | AWS duyệt nâng từ 10 lên 1.000 ngày 02/12 |

## Phát triển có AI hỗ trợ

Tôi dùng công cụ AI để tìm hiểu, gợi ý code, review code, đề xuất ý tưởng kiểm thử và soạn nháp tài liệu. Tôi tự quyết định yêu cầu, review mọi thay đổi, deploy và kiểm tra hệ thống trên AWS, và xác minh các con số được ghi trong workshop này.

## Các phần

1. [Kiến trúc](5.2.1-architecture/)
2. [Chuẩn bị và triển khai](5.2.2-deploy/)
3. [Nhận và xử lý sự kiện](5.2.3-processing/)
4. [Báo cáo SLA bằng Athena](5.2.4-analytics/)
5. [Dashboard, đăng nhập và bảo mật](5.2.5-security/)
6. [Giám sát và kiểm thử](5.2.6-testing/)
7. [Chi phí và dọn dẹp](5.2.7-cleanup/)
8. [Xử lý sự cố và hướng phát triển](5.2.8-troubleshooting/)
