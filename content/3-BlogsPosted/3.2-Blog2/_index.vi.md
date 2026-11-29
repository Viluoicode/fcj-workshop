---
title: "Terraform hay AWS SAM? Chuyện mình dùng cả hai"
menuTitle: "Blog 2"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

| | |
|---|---|
| **Ngày đăng** | 28/11/2026 |
| **Link bài trên AWS Study Group** | [Xem bài trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2352287608869531/) |
| **Loại bài** | Bài tự viết, so sánh hai công cụ hạ tầng dưới dạng code mà tôi đã dùng ở Job Market (mục 5.1) và OnTime Radar (mục 5.2) |

## Bài viết nói về gì

Ở hai dự án, tôi dùng hai công cụ khác nhau để viết hạ tầng thành code: Terraform cho pipeline dữ liệu Job Market, và AWS SAM cho backend serverless OnTime Radar. Bài viết không nhằm kết luận công cụ nào hơn. Tôi chỉ kể lại những khác biệt mình gặp khi dùng thật, để các bạn mới học có thêm một góc nhìn trước khi chọn.

## Các ý chính

**1. Khác nhau ở chỗ ai giữ trạng thái.** Terraform ghi mọi resource vào một file state, nên tôi tự tạo một bucket S3 riêng để chứa nó, đặt ngoài stack để lệnh `terraform destroy` không thể xóa luôn file state. Khóa state dùng `use_lockfile` ngay trên S3, không cần bảng DynamoDB. Với SAM, CloudFormation giữ trạng thái giúp, tôi không phải quản lý file nào.

**2. Terraform mạnh ở phần xem trước thay đổi.** `terraform plan` liệt kê mọi resource sắp được tạo hoặc sửa, tức là những thứ sắp bắt đầu tính tiền. Khi chuẩn bị ảnh cho bài, tôi chạy lại plan: Terraform đọc lại trạng thái 81 resource và báo không có thay đổi nào, nghĩa là các resource do Terraform quản lý vẫn khớp với code.

![Ảnh dựng lại từ output thật: khối backend S3 với use_lockfile và kết quả terraform plan báo No changes; account ID không xuất hiện trong ảnh](../../../images/3-BlogsPosted/terraform-plan.png)

**3. SAM viết gọn hơn.** Template của tôi khai báo 29 resource, còn stack có 40. Phần chênh lệch do SAM tự sinh, gồm IAM role và permission cho Lambda. `sam deploy --guided` hỏi tham số ở lần đầu rồi lưu vào `samconfig.toml`.

![Tab Resources của stack CloudFormation shipment-sla với 40 resource; account ID đã được che](../../../images/5-Workshop/5.2-OnTimeRadar/cfn-resources.jpg)

**4. Những chỗ bất ngờ.** Một dòng chú thích viết cùng dòng với tên file trong `.gitignore` làm mẫu không bao giờ khớp, suýt đưa file chứa secret lên GitHub. CloudFormation không xóa được bucket còn dữ liệu, nên bước làm rỗng bucket phải nằm trong kế hoạch dọn dẹp (tôi chưa xóa stack vì dự án vẫn đang chạy). Ở cả hai dự án, lần deploy đầu tôi đều tắt lịch chạy (`enable_schedule = false` và `ReplayState = DISABLED`), kiểm tra tay xong mới bật.

**5. Deploy tự động không phụ thuộc công cụ.** OnTime Radar deploy qua GitHub Actions với OIDC và bước duyệt từ ngày 20/11, còn Job Market mới dừng ở test, `terraform validate` và Checkov. Terraform cũng làm được như vậy, tôi chỉ làm cho OnTime Radar trước.

![Lượt deploy trên GitHub Actions: test, chờ duyệt môi trường production rồi deploy](../../../images/5-Workshop/5.2-OnTimeRadar/gha-deploy-approval.jpg)

## Điều tôi học được khi viết bài

Khi đặt hai dự án cạnh nhau, tôi nhận ra phần lớn khác biệt không nằm ở cú pháp mà ở cách mỗi công cụ giữ trạng thái và cho mình xem trước thay đổi. Viết bài cũng buộc tôi nhìn lại những thói quen mình đã làm mà chưa gọi tên, như tắt lịch chạy ở lần deploy đầu, và thấy rằng `.gitignore` chỉ là lớp chặn cuối: về lâu dài, secret nên nằm trong Secrets Manager hoặc SSM Parameter Store. Điều quan trọng nhất vẫn là viết hạ tầng thành code ngay từ đầu, còn chọn công cụ nào là chuyện thứ hai.
