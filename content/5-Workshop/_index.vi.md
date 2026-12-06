---
title: "Workshop"
date: 2026-11-27
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

Workshop này trình bày cách tôi xây dựng **Job Market AWS Pipeline**, một pipeline dữ liệu chạy mỗi đêm trên AWS. Pipeline lấy tin tuyển dụng từ API công khai của 36 board trên Greenhouse, Lever, Ashby và Arbeitnow, lưu bản gốc, làm sạch và loại trùng, rồi công bố các bảng phân tích để truy vấn bằng Athena và xem trên dashboard. Từ 15/09 đến 05/12/2026 (tính theo ngày UTC), cả 82 lượt chạy theo lịch đều thành công.

#### Vì sao chọn đề tài này

Tôi muốn biết thị trường đang tuyển những vai trò nào, nhưng tự tải tin về bằng script thì không đủ tin cậy: mỗi nền tảng trả dữ liệu một kiểu, nguồn có thể hỏng mà không báo, và cùng một tin có thể bị đếm nhiều lần. Dự án này là chỗ tôi ghép các dịch vụ đã học trong 12 tuần lý thuyết thành một hệ thống chạy thật, có kiểm tra chất lượng, có giám sát và có chi phí đo được.

#### Bạn sẽ xây dựng được gì

- Một Glue job lấy dữ liệu song song từ nhiều nguồn và lưu bản gốc vào S3.
- Tầng Silver chuẩn hóa dữ liệu, loại trùng, theo dõi vòng đời của từng tin và chặn dữ liệu xấu bằng Glue Data Quality.
- Tầng Gold dạng Apache Iceberg, truy vấn bằng Athena qua Glue Data Catalog.
- Step Functions điều phối các bước, với khóa ghi trên DynamoDB và Lambda tự gỡ khóa bị kẹt.
- Health check, CloudWatch alarm, email qua SNS và cảnh báo ngân sách.
- Toàn bộ hạ tầng viết bằng Terraform, mỗi job một IAM role riêng.

#### Dành cho ai

Người đã nắm cơ bản về S3, IAM và Lambda, muốn xem một pipeline dữ liệu được làm cho đáng tin chứ không chỉ chạy được. Bạn cần tài khoản AWS, Terraform và Python. Mục 5.1.2 liệt kê đầy đủ công cụ.

#### Nội dung

1. [Job Market AWS Pipeline](5.1-jobmarket/)
   1. [Kiến trúc và thiết kế](5.1-jobmarket/5.1.1-architecture/)
   2. [Chuẩn bị môi trường](5.1-jobmarket/5.1.2-prerequisites/)
   3. [Lấy dữ liệu và tầng Bronze](5.1-jobmarket/5.1.3-ingestion/)
   4. [Silver, kiểm tra chất lượng và Gold](5.1-jobmarket/5.1.4-transformations/)
   5. [Điều phối, bảo mật và giám sát](5.1-jobmarket/5.1.5-operations/)
   6. [Dashboard, kiểm thử và kết quả](5.1-jobmarket/5.1.6-validation/)
   7. [Chi phí, dọn dẹp và nhìn lại](5.1-jobmarket/5.1.7-cleanup/)
   8. [Xử lý sự cố và hướng phát triển](5.1-jobmarket/5.1.8-troubleshooting/)

#### Dự án bổ sung

2. [OnTime Radar - Shipment SLA Service](5.2-ontimeradar/): dịch vụ serverless tôi bắt đầu từ ngày 16/11/2026, nhận webhook trạng thái vận đơn từ nhiều hãng qua API Gateway và SQS FIFO, lưu dòng thời gian trên DynamoDB và cảnh báo khi tỷ lệ giao trễ tăng. Tính đến 30/11/2026, hệ thống đã deploy đầy đủ và đang chạy mỗi 15 phút. Tôi để dự án ở đây như một case study thứ hai.
