---
title: "Chuẩn bị môi trường"
date: 2026-11-12
weight: 2
chapter: false
pre: " <b> 5.1.2. </b> "
---

Phần này là những gì tôi cần chuẩn bị trước khi deploy lần đầu. Tôi để lịch chạy tắt ở lần deploy đầu tiên, chạy tay một lượt, kiểm tra xong mới bật, nên nếu bạn làm theo thì cũng nên làm như vậy.

## Công cụ cần thiết

- Tài khoản AWS có quyền tạo tài nguyên của dự án.
- AWS CLI đã cấu hình credential ngắn hạn hoặc credential được cấp phép.
- Terraform 1.10 trở lên (cần cho cơ chế khóa state trên S3).
- Python 3.11 để chạy bộ test trên máy.
- Java 17 để chạy test PySpark trên máy.
- Git và terminal.
- Trình duyệt để dùng AWS Console và dashboard Streamlit.

Region triển khai là `ap-southeast-1`. Không commit credential, Terraform state, file `.tfvars` thật, email hoặc dữ liệu nguồn đã tải về.

## Chuẩn bị repository

```powershell
git clone https://github.com/Viluoicode/Job-Market-Pipeline-cloud.git
cd Job-Market-Pipeline-cloud
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
```

## Kiểm tra trước khi deploy

```powershell
terraform -chdir=infra init -backend=false
terraform -chdir=infra fmt -check -recursive
terraform -chdir=infra validate
python -m pytest tests -q
```

Test trên máy giả lập API công khai và AWS client. Test đạt là điều kiện cần, nhưng không thay được bằng chứng từ lần deploy thật trên AWS.

## Cấu hình Terraform

Sao chép `infra/terraform.tfvars.example` thành file cấu hình riêng không được commit và kiểm tra:

- Region và tên dự án.
- Bật lịch chạy và biểu thức cron.
- Email nhận cảnh báo và đăng ký nhận thông báo giám sát.
- Loại worker, số worker và timeout của Glue.
- Ngưỡng thành công của bước thu thập và của phần giám sát.
- Ngưỡng độ mới dữ liệu và ngưỡng vòng đời của tin.
- ARN của IAM user hoặc role được phép assume role chỉ đọc của dashboard.
- Có cho xóa bucket còn dữ liệu khi dọn dẹp hay không.

## Triển khai bằng Terraform

### Bước 1 - Tạo bucket chứa state (làm một lần)

Terraform lưu state trong một bucket S3 do tôi tạo tay, nằm ngoài stack. Nhờ vậy lệnh `terraform destroy` không bao giờ xóa mất chính state mô tả stack đó.

```powershell
$account = aws sts get-caller-identity --query Account --output text
$stateBucket = "jobmarket-aws-tfstate-$account-ap-southeast-1"
aws s3api create-bucket --bucket $stateBucket --region ap-southeast-1 `
  --create-bucket-configuration LocationConstraint=ap-southeast-1
aws s3api put-bucket-versioning --bucket $stateBucket --versioning-configuration Status=Enabled
aws s3api put-public-access-block --bucket $stateBucket --public-access-block-configuration `
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
"bucket = `"$stateBucket`"" | Set-Content -Encoding utf8 infra/backend.hcl
```

`backend.hcl` chứa account ID nên không đưa lên Git.

### Bước 2 - Plan và apply

```powershell
terraform -chdir=infra init -backend-config=backend.hcl
terraform -chdir=infra plan -out=workshop.tfplan
terraform -chdir=infra apply workshop.tfplan
```

Đọc kỹ plan trước khi apply: nó liệt kê mọi bucket, Glue job, IAM role và alarm sắp được tạo và bắt đầu tính tiền. Ở lần triển khai đầu, để `enable_schedule = false` để chưa có gì tự chạy cho đến khi bạn kiểm tra thủ công.

### Bước 3 - Chạy pipeline thủ công một lần

```powershell
$pipelineArn = terraform -chdir=infra output -raw state_machine_arn
aws stepfunctions start-execution --state-machine-arn $pipelineArn --region ap-southeast-1
```

Một lượt chạy đầy đủ mất khoảng mười phút.

### Bước 4 - Kiểm tra kết quả

Trên AWS Console (region Singapore):

1. **Step Functions**: execution kết thúc ở trạng thái `SUCCEEDED`, mọi bước đều xanh.
2. **S3 → lake bucket**: có file `state/pipeline/latest.json` ghi đúng run vừa chạy.
3. **S3**: mở `control/ingestion/run_id=<run>/manifest.json` và xem số board thành công, lỗi.
4. **DynamoDB → bảng lock**: bảng trống, nghĩa là lock đã được nhả.
5. **Athena**: truy vấn đếm trên `fact_job_posting` trả về dữ liệu cho snapshot hôm nay.

Có thể chạy cùng phép kiểm tra độ mới từ terminal:

```powershell
$lake = terraform -chdir=infra output -raw lake_bucket
python scripts/check_freshness.py --bucket $lake --region ap-southeast-1
```

![Step Functions console liệt kê các execution của jobmarket-aws-pipeline: các lượt 01:00 hằng đêm từ 21 đến 26/11/2026 và vài lượt chạy tay, tất cả đều Succeeded, mỗi lượt khoảng 7 đến 10 phút](../../../../images/5-Workshop/5.1-JobMarket/sfn-executions.jpg)

*Lịch sử execution của state machine: mọi lượt trong danh sách đều thành công. Account ID đã được che.*

![Athena query editor trong workgroup jobmarket-aws: đếm số tin Gold theo ngày snapshot từ 20/11/2026, kết quả 9047 cho ngày 26/11, 9021 cho 25/11, 8716 cho 24/11 và 8682 cho 22/11](../../../../images/5-Workshop/5.1-JobMarket/athena-gold-counts.jpg)

*Số tin theo từng ngày trong bảng Iceberg. Không có dòng cho ngày 23/11 vì đêm đó bước ghi thử Iceberg bị lỗi (xem 5.1.8). Lúc đó phần đọc vẫn dùng Parquet, và bản Parquet của ngày này có đủ 8.630 dòng.*

### Bước 5 - Bật lịch chạy hằng ngày

Khi lượt chạy thủ công đạt mọi bước kiểm tra, đặt `enable_schedule = true` trong `terraform.tfvars`, chạy lại plan và apply, rồi vào **EventBridge → Rules** xác nhận rule của pipeline ở trạng thái `ENABLED`. Từ đó pipeline tự chạy mỗi ngày lúc 18:00 UTC (01:00 giờ Việt Nam).

## Chuẩn bị bảo mật

Chỉ dùng danh tính deploy cho những thay đổi hạ tầng có chủ đích. Dashboard phải assume role chỉ đọc dành riêng cho nó, và không được ngầm chuyển sang credential quản trị khi không assume được role đó.

