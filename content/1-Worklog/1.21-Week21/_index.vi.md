---
title: "Worklog Tuần 21"
date: 2026-11-22
weight: 21
chapter: false
pre: " <b> 1.21. </b> "
---

### Mục tiêu tuần 21:

* Bắt đầu Project 2, OnTime Radar (Shipment SLA Service): một backend serverless nhận cập nhật vận đơn từ các hãng vận chuyển và báo khi đơn có nguy cơ giao trễ.
* Sửa những điểm còn yếu của Job Market trước khi viết workshop.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - OnTime Radar: dựng luồng chính đầu tiên. Webhook vào API Gateway, đi qua SQS FIFO để các sự kiện của cùng một vận đơn được xử lý theo thứ tự, sau đó lưu trạng thái vào DynamoDB và lưu bản gốc lên S3 <br> - Thêm đăng nhập Cognito và một báo cáo SLA chạy bằng Athena <br> - Sắp xếp lại worklog của báo cáo thành hai giai đoạn | 16/11/2026 | 16/11/2026 | <https://github.com/Viluoicode/ontime-radar> <br> <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html> |
| 3 | - Mở CloudFormation trên console xem stack vừa deploy, chỉnh lại quyền IAM cho user dùng để deploy, xem Billing để biết chi phí đang ở mức nào <br> - Xem vài mẫu giao diện để lên ý tưởng cho dashboard <br> - Đăng ký AWS Student Community Day Vietnam 2026 | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> <br> <https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html> |
| 4 | - Khóa luận `kfc-force-agent` (dự án riêng, không thuộc Workshop): mở issue #12 và gửi pull request thêm một agent hiểu tiếng Việt, dùng Amazon Bedrock AgentCore và DynamoDB | 18/11/2026 | 18/11/2026 | <https://github.com/HuynhHao080/kfc-force-agent> <br> <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html> |
| 5 | - OnTime Radar: làm trang dashboard, host trên S3 + CloudFront <br> - Đổi cách báo đơn trễ: chỉ báo khi tỷ lệ trễ cao kéo dài 2 trong 3 kỳ, để bớt báo nhầm <br> - Vẽ lại sơ đồ kiến trúc cho đúng với những gì đã deploy | 19/11/2026 | 19/11/2026 | <https://github.com/Viluoicode/ontime-radar> <br> <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html> |
| 6 | - OnTime Radar: chuyển deploy sang GitHub Actions dùng OIDC, có bước duyệt tay; giới hạn số request vào API và thêm permissions boundary cho các role <br> - Job Market: gom tin tuyển dụng thành 15 nhóm vai trò và sửa lại cách chọn bản giữ lại khi loại trùng | 20/11/2026 | 20/11/2026 | <https://github.com/Viluoicode/ontime-radar> <br> <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services> |
| 7 | - Job Market: chuyển Terraform state lên S3, thêm một Lambda tự gỡ lock bị kẹt, thêm Checkov vào CI rồi sửa các cảnh báo nó tìm ra <br> - Phát hiện board của Mistral AI đã chuyển từ Lever sang Ashby nên cập nhật lại nguồn | 21/11/2026 | 21/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://developer.hashicorp.com/terraform/language/backend/s3> |
| CN | - Job Market: gọi API các board song song cho nhanh hơn, thử ghi bảng Gold sang Apache Iceberg, viết lại README | 22/11/2026 | 22/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html> |

### Kết quả đạt được trong tuần 21:

* OnTime Radar đã chạy được trên AWS từ đầu đến cuối: nhận webhook, xử lý theo thứ tự, có dashboard đăng nhập và alarm. Chi phí thực tế thì mình chưa đo.
* Job Market không còn phải gỡ lock bằng tay mỗi khi một lượt chạy dừng giữa chừng.
* Nguồn Mistral AI đã trả lỗi 404 từ ngày 6/11 mà mình không để ý. Điều rút ra là cần có cách báo khi một nguồn đột nhiên không trả về tin nào.
* Đây là lần đầu mình nối GitHub Actions với AWS qua OIDC. Mình hiểu ý tưởng là không phải lưu access key, nhưng phần trust policy vẫn phải đọc lại tài liệu khá nhiều mới cấu hình đúng.
