---
title: "Chi phí và dọn dẹp"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 5.2.7. </b> "
---

# Chi phí và dọn dẹp

## Ước tính chi phí

{{% notice warning %}}
Ước tính bên dưới được làm trước khi deploy. Số liệu đo được từ Cost Explorer nằm ở mục tiếp theo. Bản ước tính Pricing Calculator đã lưu nằm ở cuối mục đó.
{{% /notice %}}

Với replayer chạy mỗi 15 phút (khoảng 1.900 đơn và 9.000 sự kiện mỗi ngày), tôi ước tính **khoảng 3–5 USD mỗi tháng**. Phần lớn nhất là lượt ghi DynamoDB, vì mỗi sự kiện ghi một bản ghi trạng thái và một bản ghi lịch sử trong một transaction.

| Dịch vụ | Yếu tố tạo chi phí | Ghi chú |
|---|---|---|
| DynamoDB (on-demand) | lượt ghi cho mỗi sự kiện, cộng truy vấn từ dashboard | phần lớn nhất |
| Lambda (arm64) | số lần gọi API, processor và replayer | phần lớn nằm trong free tier |
| API Gateway (HTTP API) | request webhook và request từ dashboard | |
| SQS FIFO | message và lượt gửi lại | |
| S3 | event lake, bộ dữ liệu, website | dung lượng nhỏ |
| Athena | số byte đã quét | giới hạn 1 GB mỗi truy vấn, phần lớn truy vấn lấy từ cache |
| CloudFront, Cognito, CloudWatch, SNS | lưu lượng, người dùng, log, alarm, email | sử dụng thấp |

### Số liệu đo được từ Cost Explorer

![Cost Explorer từ 16 đến 26/11/2026, nhóm theo dịch vụ, chỉ tính chi phí sử dụng và loại các dịch vụ Bedrock: tổng 3,90 USD, trung bình 0,35 USD mỗi ngày; Glue 1,52, Cost Explorer 1,45, S3 0,47, DynamoDB 0,31, API Gateway 0,14 USD; các dịch vụ còn lại gần bằng 0](../../../../images/5-Workshop/5.2-OnTimeRadar/cost-explorer.jpg)

*Cost Explorer, 16–26/11/2026, chi phí sử dụng trước khi trừ credit. Các dịch vụ Bedrock thuộc khóa luận của tôi nên được loại ra. Account ID đã được che.*

Đọc biểu đồ trên như sau:

- Tài khoản này chạy cả hai dự án, nên **3,90 USD trong 11 ngày** là tổng của cả Job Market và OnTime Radar.
- **Glue (1,52 USD)** hoàn toàn thuộc Job Market.
- **S3 (0,47), DynamoDB (0,31) và API Gateway (0,14 USD)** là phần chính của OnTime Radar. S3 và DynamoDB dùng chung với Job Market nên chưa tách riêng được. Nếu tính hết cho OnTime Radar thì mức trần là khoảng 0,92 USD trong 11 ngày, tức **khoảng 2,5 USD mỗi tháng**, thấp hơn ước tính 3–5 USD ban đầu.
- Lambda, SQS, CloudFront, Cognito, SNS và CloudWatch đều ở mức 0,00 USD trong khoảng này.
- **Cost Explorer (1,45 USD)** không phải chi phí vận hành. Đó là phí gọi Cost Explorer API (0,01 USD mỗi lần gọi), tăng từ ngày 24/11, nhiều khả năng do các lần chạy script đo chi phí. Bài học: tự động hóa việc đo chi phí cũng tốn chi phí.

### Bản ước tính Pricing Calculator đã lưu

[Bản ước tính AWS Pricing Calculator](https://calculator.aws/#/estimate?id=65af9ad3652b18af07f6f560e59e2e7ff85779cd) (Singapore, làm ngày 27/11/2026) ra **khoảng 3,04 USD mỗi tháng**. Calculator không trừ free tier, nên đây là mức trần theo giá niêm yết:

| Dịch vụ | Đầu vào | USD mỗi tháng |
|---|---|---:|
| DynamoDB (on-demand) | 0,54 triệu lượt ghi transaction (2 bản ghi mỗi sự kiện), 0,6 triệu lượt đọc, 1 GB (bảng thật khoảng 44 MB) | 1,09 |
| S3 Standard | 1 GB, 100.000 PUT, 20.000 GET | 0,53 |
| Lambda (Arm) | 600.000 request, 200 ms, 256 MB | 0,52 |
| SQS FIFO | 0,9 triệu request | 0,45 |
| API Gateway (HTTP API) | 0,3 triệu request | 0,38 |
| Athena | 5 truy vấn mỗi ngày, mỗi truy vấn 0,1 GB | 0,07 |

Con số này nằm giữa mức trần đo được (khoảng 2,5 USD mỗi tháng) và ước tính ban đầu 3–5 USD. Lambda và SQS có phí ở đây nhưng bằng 0,00 USD trong Cost Explorer vì nằm trong free tier.

## Thiết kế giúp giảm chi phí thế nào

- **Không server, không VPC:** chỉ dùng Lambda và dịch vụ được quản lý sẵn, nên không có NAT gateway, vốn đắt hơn cả toàn bộ ứng dụng.
- **Lambda chạy arm64 (Graviton):** rẻ hơn x86 khoảng 20% với cùng thời gian chạy.
- **DynamoDB on-demand:** trả tiền theo request, không tốn gì khi hệ thống không có tải.
- **Giới hạn Athena:** tối đa 1 GB mỗi truy vấn, partition projection để chỉ quét đúng các ngày được hỏi, và cache hai lớp giúp 79% truy vấn báo cáo không phải quét.
- **Giới hạn tốc độ** ở API Gateway, nên một đợt dồn request bị từ chối trước khi chạy Lambda.
- **Giữ log 14 ngày** thay vì giữ vĩnh viễn.

## Dọn dẹp tài nguyên

Chỉ xóa tài nguyên sau khi dự án đã được chấm điểm. Làm theo thứ tự sau:

1. Dừng phát lại: đặt `ReplayState` thành `DISABLED` rồi deploy, hoặc tắt lịch trong EventBridge Scheduler.
2. Lưu lại bằng chứng cần giữ: các file daily-check, ảnh chụp và dữ liệu xuất từ Cost Explorer.
3. Làm rỗng hai bucket. CloudFormation không xóa được bucket còn chứa object.

   ```powershell
   aws s3 rm "s3://<DataBucketName>" --recursive
   aws s3 rm "s3://<web bucket>" --recursive
   ```

4. Xóa stack ứng dụng:

   ```powershell
   sam delete --stack-name shipment-sla
   ```

   Lệnh này xóa API, các Lambda, hàng đợi, bảng, Cognito user pool, CloudFront distribution, alarm, bảng Glue và workgroup Athena.
5. Xóa stack dùng để deploy `github-oidc-deploy` (OIDC provider, role deploy và boundary):

   ```powershell
   aws cloudformation delete-stack --stack-name github-oidc-deploy --region ap-southeast-1
   ```

6. Trên GitHub, xóa secret `AWS_DEPLOY_ROLE_ARN` và environment `production`.
7. Kiểm tra không còn gì sót lại: trên console, xem CloudFormation, S3, CloudFront và các log group của CloudWatch ở `ap-southeast-1`. Sau đó kiểm tra hóa đơn vào ngày hôm sau.
