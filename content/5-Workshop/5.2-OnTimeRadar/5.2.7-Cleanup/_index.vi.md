---
title: "Chi phí và dọn dẹp"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 5.2.7. </b> "
---

## Ước tính chi phí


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

### Đo lại sau 20 ngày

Ngày 06/12 tôi lấy lại số liệu Cost Explorer cho 16/11–05/12, tức 20 ngày, chưa trừ credit. Vì tài khoản chạy chung với dự án khác, tôi tính hai mức:

- **Cận dưới, khoảng 0,84 USD:** chỉ gồm các dịch vụ mà chỉ OnTime Radar dùng: DynamoDB 0,57, API Gateway 0,25 và Athena 0,02 USD.
- **Cận trên, khoảng 1,73 USD:** cộng thêm toàn bộ S3 (0,89 USD), dù một phần S3 thuộc dự án khác.

Quy ra một tháng là **khoảng 1,25–2,59 USD**. Trong cùng 20 ngày, API nhận 210.224 request, nên mỗi 1.000 request tốn khoảng 0,004–0,008 USD. Lambda, SQS, SNS và Cognito vẫn bằng 0 nhờ free tier.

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

Số đo 20 ngày (khoảng 1,25–2,59 USD mỗi tháng) thấp hơn bản ước tính này, nên tôi giữ 3,04 USD làm mức trần an toàn. Lambda và SQS có phí ở đây nhưng bằng 0,00 USD trong Cost Explorer vì nằm trong free tier.

## Thiết kế giúp giảm chi phí thế nào

- **Không server, không VPC:** chỉ dùng Lambda và dịch vụ được quản lý sẵn, nên không có NAT gateway, vốn đắt hơn cả toàn bộ ứng dụng.
- **Lambda chạy arm64 (Graviton):** rẻ hơn x86 khoảng 20% với cùng thời gian chạy.
- **DynamoDB on-demand:** trả tiền theo request, không tốn gì khi hệ thống không có tải.
- **Giới hạn Athena:** tối đa 1 GB mỗi truy vấn, partition projection để chỉ quét đúng các ngày được hỏi, và cache hai lớp giúp 79% truy vấn báo cáo không phải quét.
- **Giới hạn tốc độ** ở API Gateway, nên một đợt dồn request bị từ chối trước khi chạy Lambda.
- **Giữ log 30 ngày** thay vì giữ vĩnh viễn.

## Dọn dẹp tài nguyên

Viết hướng dẫn xóa thì dễ, nhưng tôi muốn chắc là template xóa được sạch thật. Vì vậy tôi chia phần này làm hai: chạy thử trên một stack tạm, và xóa hệ thống thật sau khi chấm. Hướng dẫn đầy đủ từng lệnh nằm trong `docs/cleanup.md` của repository.

### Phần A - Chạy thử trên stack tạm (02/12/2026)

Tôi dựng một stack tên `shipment-sla-test` từ đúng `template.yaml` của hệ thống thật, nhưng đặt ở `us-east-1`. Tôi không đặt cùng vùng vì sẽ đụng hệ thống đang chạy: tên Glue database, tên lịch của Scheduler và tên metric đều cố định, còn giới hạn Lambda chạy cùng lúc lại tính theo vùng.

Stack dựng xong sau 4 phút 57 giây với 39 tài nguyên. Tôi gửi 3 webhook, trong đó một bản trùng, và bảng có đúng 3 item, rồi tải website lên để cả hai bucket đều có file, giống hệ thống thật. Sau đó tôi thử xóa khi vẫn bật termination protection, và CloudFormation từ chối như mong đợi:

![Lệnh aws cloudformation delete-stack với stack shipment-sla-test bị từ chối với ValidationError vì TerminationProtection đang bật, mã thoát 254, stack vẫn ở trạng thái CREATE_COMPLETE](../../../../images/5-Workshop/5.2-OnTimeRadar/cleanup-blocked.png)

*Lệnh xóa bị chặn khi stack còn bật termination protection.*

Tiếp theo tôi xóa đúng thứ tự: chờ hàng đợi về 0, làm rỗng hai bucket, tắt bảo vệ rồi xóa stack. Việc xóa mất 3 phút 55 giây. Cuối cùng tôi đếm lại 16 loại tài nguyên ở `us-east-1` và các tài nguyên toàn cầu, tất cả đều bằng 0. Hệ thống thật đạt 11/11 dòng kiểm tra cả trước và sau khi chạy thử.

![Bảng kiểm tra sau khi xóa: CloudFormation, Lambda, DynamoDB, SQS, S3, CloudWatch Logs, CloudWatch Alarm, API Gateway, Cognito, Glue, Athena, SNS, Scheduler, CloudFront, IAM role và IAM policy đều còn 0; daily-check của hệ thống thật sau đó đạt 11/11](../../../../images/5-Workshop/5.2-OnTimeRadar/cleanup-remaining.png)

*Không còn tài nguyên nào của stack tạm. Chỉ còn bản sao lưu DynamoDB do PITR tự tạo khi xóa bảng.*

### Phần B - Xóa hệ thống thật (sau khi chấm)

Tôi chỉ làm phần này sau khi dự án đã được chấm, theo đúng thứ tự đã thử ở phần A:

1. Tắt phát lại: đặt `ReplayState` thành `DISABLED` rồi deploy, và chờ hàng đợi về 0. Nếu không, file mới sẽ rơi vào bucket vừa làm rỗng.
2. Lưu lại bằng chứng cần giữ: các file daily-check, ảnh chụp và dữ liệu xuất từ Cost Explorer.
3. Làm rỗng hai bucket, vì CloudFormation không xóa được bucket còn file:

   ```powershell
   aws s3 rm "s3://<DataBucketName>" --recursive
   aws s3 rm "s3://<WebBucketName>" --recursive
   ```

4. Tắt termination protection rồi xóa stack:

   ```powershell
   aws cloudformation update-termination-protection --no-enable-termination-protection --stack-name shipment-sla --region ap-southeast-1
   sam delete --stack-name shipment-sla --region ap-southeast-1
   ```

5. Xóa stack deploy `github-oidc-deploy`. Phải xóa sau stack ứng dụng, vì các role vẫn đang gắn boundary nằm trong stack này:

   ```powershell
   aws cloudformation delete-stack --stack-name github-oidc-deploy --region ap-southeast-1
   ```

6. Trên GitHub, xóa secret `AWS_DEPLOY_ROLE_ARN` và environment `production`, rồi kiểm tra hóa đơn vào ngày hôm sau.

Tài khoản này còn tài nguyên của dự án khác, nên khi xóa tôi không đụng tới các stack `Logistics-*` và `CDKToolkit`, CloudFront của "Job Market Radar" và các lịch `job-market-radar-*`.
