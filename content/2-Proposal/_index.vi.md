---
title: "Đề xuất dự án"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## 1. Tóm tắt

Job Market AWS Pipeline là một pipeline dữ liệu chạy mỗi đêm trên AWS. Nó lấy tin tuyển dụng từ API công khai của các nền tảng tuyển dụng, lưu lại bản gốc, làm sạch và loại trùng, rồi đưa ra các bảng phân tích để trả lời những câu hỏi như: vai trò nào đang được tuyển nhiều, công ty nào tuyển nhiều nhất, bao nhiêu tin cho phép làm remote.

Ý tưởng và bản prototype đầu tiên do em tự làm từ cuối tháng 6/2026, trước kỳ thực tập. Pipeline đã chạy trên AWS theo lịch hằng đêm từ ngày 15/09/2026. Trong giai đoạn dự án của kỳ thực tập (từ Tuần 13), em dùng kiến thức của 12 tuần lý thuyết để xác định lại phạm vi, thiết kế lại kiến trúc, siết bảo mật, thêm kiểm tra chất lượng dữ liệu, giám sát và test.

## 2. Vấn đề

Muốn biết thị trường đang tuyển gì, cách đơn giản nhất là viết script tải tin về. Nhưng một script chạy thành công chưa nói lên được nhiều:

| Khó khăn | Hậu quả nếu bỏ qua |
|---|---|
| Mỗi nền tảng (Greenhouse, Lever, Ashby, Arbeitnow) trả dữ liệu theo cấu trúc riêng | không gộp và so sánh được giữa các nguồn |
| Một nguồn có thể lỗi, đổi địa chỉ hoặc trả về rỗng | số tin giảm mà không biết là do thị trường hay do nguồn hỏng |
| Cùng một tin xuất hiện nhiều lần, hoặc bị gỡ rồi đăng lại | số liệu bị đếm trùng |
| Dữ liệu chưa kiểm tra đã được đưa ra dùng | báo cáo sai mà không ai hay |
| Chạy bằng máy cá nhân | quên chạy, hoặc hai lượt chạy ghi đè lên nhau |

## 3. Mục tiêu và tiêu chí thành công

### Mục tiêu

1. Tự động lấy tin tuyển dụng mỗi ngày từ một danh sách board cấu hình sẵn, không phụ thuộc máy cá nhân.
2. Giữ bản gốc của mỗi lần lấy để truy lại được nguồn gốc dữ liệu.
3. Chuẩn hóa về một cấu trúc chung, loại trùng và theo dõi vòng đời của từng tin (xuất hiện lần đầu, lần cuối, còn mở hay đã đóng).
4. Chỉ công bố dữ liệu sau khi đã qua kiểm tra chất lượng.
5. Tạo bảng phân tích truy vấn được bằng SQL theo vai trò, công ty, địa điểm và hình thức làm việc.
6. Không cho hai lượt chạy cùng ghi, và tự gỡ khóa khi một lượt bị dừng giữa chừng.
7. Báo cho em biết khi pipeline lỗi hoặc dữ liệu đã cũ, mà không cần ngồi canh.
8. Toàn bộ hạ tầng viết bằng Terraform, dựng lại và gỡ bỏ được.

### Tiêu chí thành công

| Tiêu chí | Cách kiểm chứng |
|---|---|
| Pipeline chạy ổn định theo lịch | Lịch sử Step Functions: số lượt thành công trên tổng số lượt |
| Không công bố dữ liệu chưa kiểm tra | Con trỏ "latest" chỉ đổi khi Glue Data Quality đạt; có test cho trường hợp không đạt |
| Phát hiện được nguồn lỗi | Metric tỷ lệ nguồn thành công và alarm qua SNS |
| Hai lượt chạy không ghi đè nhau | Khóa trên DynamoDB; Lambda dọn khóa bị kẹt |
| Quyền truy cập ở mức tối thiểu | Mỗi job một role; kiểm tra bằng IAM Access Analyzer và Checkov trong CI |
| Chi phí thấp và đo được | Đối chiếu chi phí mỗi lượt chạy với Cost Explorer |

## 4. Kiến trúc đề xuất

![Kiến trúc Job Market AWS Pipeline: EventBridge kích hoạt Step Functions lúc 01:00, Step Functions giữ khóa trên DynamoDB và chạy ba Glue job (ingest, bronze sang silver, silver sang gold); dữ liệu nằm trong S3 data lake gồm bronze, silver, gold_iceberg và control; Athena đọc qua Data Catalog; Lambda health check, CloudWatch alarm và SNS gửi email; dashboard Streamlit chạy local, chỉ đọc qua AssumeRole](../../images/5-Workshop/5.1-JobMarket/architecture.png)

Hệ thống chạy ở Region ap-southeast-1 và có ba luồng chính:

- **Luồng dữ liệu:** EventBridge kích hoạt Step Functions lúc 01:00 mỗi ngày. Step Functions lấy khóa trên DynamoDB rồi lần lượt chạy ba Glue job: lấy tin từ các API vào `bronze/`, làm sạch và kiểm tra chất lượng vào `silver/`, rồi ghi các bảng phân tích dạng Apache Iceberg vào `gold_iceberg/`. Cuối lượt, Step Functions ghi lại phiên bản đã công bố vào `state/`.
- **Luồng đọc:** dashboard Streamlit chạy trên máy em, nhận một role chỉ-đọc qua AssumeRole, rồi truy vấn bảng Gold bằng Athena thông qua Glue Data Catalog.
- **Luồng giám sát:** một Lambda health check chạy 15 phút một lần, đọc trạng thái trong `state/` cùng manifest trong `control/` và đẩy metric lên CloudWatch. Alarm gửi email qua SNS. AWS Budgets gửi email khi chi phí đạt 80% ngân sách tháng.

## 5. Dịch vụ AWS và lý do lựa chọn

| Dịch vụ | Vai trò | Vì sao chọn |
|---|---|---|
| Amazon S3 | data lake chia theo prefix bronze, silver, gold_iceberg, control | rẻ, bền, tách tầng rõ ràng |
| AWS Glue (Python Shell và Spark) | lấy dữ liệu và biến đổi | không cần quản lý server; Python Shell đủ nhẹ cho việc gọi API |
| AWS Glue Data Quality | bảy quy tắc kiểm tra tầng Silver | chặn dữ liệu xấu trước khi công bố |
| Apache Iceberg + Glue Data Catalog | bảng Gold | mỗi lần ghi là một snapshot, đọc lại được đúng phiên bản đã công bố |
| AWS Step Functions | điều phối các bước | có sẵn retry, timeout và lịch sử từng lượt chạy |
| Amazon EventBridge | lịch chạy hằng ngày và lịch health check | đơn giản, không cần server |
| Amazon DynamoDB | khóa ghi | ghi có điều kiện để chỉ một lượt chạy được giữ khóa |
| AWS Lambda | dọn khóa bị kẹt, health check | việc nhỏ, chạy ngắn |
| Amazon Athena | truy vấn SQL trên Gold | trả tiền theo dữ liệu quét, có giới hạn quét theo workgroup |
| Amazon CloudWatch + Amazon SNS | metric, alarm, email | có sẵn, rẻ ở quy mô này |
| AWS Budgets | cảnh báo chi phí | báo sớm trước khi vượt ngân sách |
| AWS IAM | mỗi job một role, dashboard một role chỉ-đọc | quyền tối thiểu, lỗi ở một job không lan sang job khác |

Hạ tầng được viết bằng Terraform, state lưu trên S3. CI chạy test, ruff và Checkov trước khi thay đổi được đưa lên.

## 6. Bảo mật và vận hành

- Mỗi Glue job, Step Functions, EventBridge, health check và dashboard có role riêng, chỉ được chạm vào đúng prefix và tài nguyên cần thiết.
- Bucket để private, có mã hóa và versioning, chỉ chấp nhận kết nối HTTPS.
- Dashboard chỉ đọc phiên bản đã công bố, và từ chối hiển thị khi dữ liệu đã cũ, đang chạy dở hoặc vừa bị thay.
- Khóa trên DynamoDB không cho hai lượt chạy cùng ghi; Lambda lock janitor tự gỡ khóa khi lượt chạy giữ khóa đã kết thúc.
- Dữ liệu tạm có thời hạn lưu: Bronze 30 ngày, kết quả Athena 7 ngày, log Glue 30 ngày.
- Workgroup Athena có giới hạn dữ liệu quét để một truy vấn viết sai không tốn nhiều tiền.

## 7. Tiến độ

| Tuần | Thời gian | Công việc | Trạng thái |
|---|---|---|---|
| Trước thực tập | cuối 06/2026 | Prototype đầu tiên | Đã có |
| 13 | 21/09 – 25/09 | Xác định lại bài toán, phạm vi, yêu cầu và kiến trúc trên AWS | Đã xong |
| 14 | 28/09 – 02/10 | Test tự động, dashboard reader, tách role theo từng bước, kiểm tra bảo mật | Đã xong |
| 15–16 | 05/10 – 16/10 | Rà soát Silver (định danh, vòng đời, chất lượng) và Gold, Catalog, Athena | Đã xong |
| 17–18 | 19/10 – 30/10 | Sơ đồ kiến trúc, đối chiếu với Terraform, rà soát giám sát | Đã xong |
| 19–20 | 02/11 – 13/11 | Rà soát toàn bộ dự án, viết tài liệu Workshop | Đã xong |
| 21–22 | 16/11 – 27/11 | Terraform state trên S3, lock janitor, Checkov, lấy dữ liệu song song, chuyển Gold sang Iceberg và bỏ crawler, lưu bản AWS Pricing Calculator, bổ sung ảnh console | Đã xong |
| 23 | 30/11 – 04/12 | Đo lại chi phí sau khi bỏ crawler, cập nhật Workshop theo hệ thống đang chạy, rà soát lần cuối và nộp bài | Đã xong |
| 24–25 | 07/12 – 18/12 | Theo dõi pipeline sau khi nộp, tự học lại VPC, KMS và cách lưu secret | Đã xong |
| 26–27 | 21/12 – 29/12 | Tự học IAM, DynamoDB, Lambda, API Gateway và RDS; tắt lịch chạy để bắt đầu Clean Up | Đã xong |

## 8. Ngân sách

Chi phí được đo bằng `scripts/run_metrics.py` ở hai đợt, trước và sau khi bỏ crawler (25/11), rồi đối chiếu với Cost Explorer. Đây là giá niêm yết trước khi trừ credit, trung vị mỗi lượt chạy:

| Hạng mục | 14–20/11 (7 lượt) | 26–30/11 (5 lượt) |
|---|---:|---:|
| Glue job (3 job) | khoảng 0,064 USD | khoảng 0,084 USD |
| Glue crawler | khoảng 0,049 USD | đã bỏ |
| **Tổng Glue mỗi lượt** | **khoảng 0,11 USD** | **khoảng 0,084 USD** |
| Glue mỗi tháng, một lượt mỗi ngày | khoảng 3,4 USD | khoảng 2,5 USD |
| Lambda, Step Functions, EventBridge, alarm | trong free tier | trong free tier |
| S3, DynamoDB | vài cent mỗi ngày | vài cent mỗi ngày |

[Bản ước tính AWS Pricing Calculator](https://calculator.aws/#/estimate?id=68dbe46c901beacca1aad5dc31709c348e7c48c5) (27/11/2026) dùng số đo đợt đầu, ra khoảng **2,41 USD mỗi tháng** gồm Glue 1,89 và S3 0,52 USD. Với số đo đợt sau, tổng là khoảng **3,03 USD mỗi tháng**. Cách đo và lý do chênh lệch nằm ở mục 5.1.7.

## 9. Rủi ro và cách giảm thiểu

| Rủi ro | Cách giảm thiểu |
|---|---|
| Nguồn đổi API hoặc đổi nền tảng | Metric tỷ lệ nguồn thành công và alarm. Thực tế đã có một nguồn chuyển từ Lever sang Ashby và trả lỗi 404 từ 6/11 mà em phát hiện muộn, nên cần thêm cảnh báo khi một nguồn trả về rỗng |
| Công bố dữ liệu sai | Bảy quy tắc Glue Data Quality; chỉ đổi con trỏ "latest" khi đạt |
| Hai lượt chạy chồng nhau | Khóa DynamoDB và Lambda lock janitor |
| Chi phí tăng ngoài ý muốn | Giới hạn quét Athena, thời hạn lưu dữ liệu, Budgets cảnh báo ở 80% |
| Quyền quá rộng | Mỗi job một role, IAM Access Analyzer, Checkov trong CI |
| Code do AI gợi ý bị sai | Em tự review, test tự động, và kiểm tra hành vi thật trên AWS trước khi chấp nhận |
| Hiểu nhầm số liệu | Ghi rõ dữ liệu chỉ là mẫu từ 36 board đã cấu hình, không đại diện cho toàn bộ thị trường |

## 10. Sản phẩm bàn giao

- Repository mã nguồn: Terraform, script Glue, Lambda, dashboard Streamlit và test: <https://github.com/Viluoicode/Job-Market-Pipeline-cloud>
- Sơ đồ kiến trúc draw.io (bản export ở mục 4).
- Workshop từng bước ở mục 5.1 của báo cáo này.
- Bằng chứng chạy thật: 82/82 lượt chạy theo lịch thành công từ 15/09 đến 05/12/2026 (ngày UTC); snapshot ngày 21/11 có 8.672 tin đang mở từ 467 công ty, lấy đủ 36/36 board.
- Bảng chi phí đo được (hai đợt) và bản AWS Pricing Calculator ở mục 8.
