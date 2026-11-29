---
title: "Chi phí, dọn dẹp và nhìn lại"
date: 2026-11-12
weight: 7
chapter: false
pre: " <b> 5.1.7. </b> "
---

# Chi phí, dọn dẹp, giới hạn và nhìn lại

## Kiểm soát chi phí

Chi phí được giữ thấp nhờ chỉ xử lý theo lô mỗi ngày một lần, truy vấn serverless, Glue worker nhỏ, timeout cho từng bước, quy tắc giữ dữ liệu, giới hạn dữ liệu quét của Athena và cảnh báo ngân sách hằng tháng.

### Chi phí đo được

`scripts/run_metrics.py` đã đo 7 lượt chạy theo lịch trong ngày 14–20/11/2026 và đối chiếu với Cost Explorer. Đây là giá niêm yết trước khi trừ credit:

| Hạng mục | Mỗi lượt (trung vị) |
|---|---:|
| Glue job (3 job, 517 DPU-giây) | 0,064 USD (Cost Explorer: 0,0635 USD) |
| Glue crawler | 0,049 USD |
| **Tổng Glue** | **khoảng 0,11 USD** |
| Lambda, Step Functions, EventBridge, 6 alarm | nằm trong free tier |
| S3, DynamoDB | vài cent mỗi ngày |

Với một lượt mỗi ngày, chi phí Glue khoảng **3,4 USD mỗi tháng**. Các lượt này được đo trước khi thêm lấy dữ liệu song song và Iceberg. Thay đổi đó đã bỏ crawler, vốn chiếm khoảng 44% chi phí Glue mỗi lượt, nên chi phí hiện tại khoảng 2 USD mỗi tháng. Con số thấp hơn này là ước tính cho tới khi đo lại một tuần đầy đủ.

[Bản ước tính AWS Pricing Calculator](https://calculator.aws/#/estimate?id=68dbe46c901beacca1aad5dc31709c348e7c48c5) đã lưu (Singapore, làm ngày 27/11/2026) dùng các số liệu này và ra **khoảng 2,41 USD mỗi tháng**:

| Dịch vụ | Đầu vào | USD mỗi tháng |
|---|---|---:|
| AWS Glue | Spark job, 2 DPU, 129 phút mỗi tháng (khoảng 517 DPU-giây × 30 lượt) | 1,89 |
| Amazon S3 | 18 GB Standard (dung lượng thật của bucket lake ngày 26/11/2026), 10.000 PUT, 50.000 GET | 0,52 |

Lambda, Step Functions, EventBridge, bảng lock và các alarm đều nằm trong free tier nên không đưa vào bản ước tính.

Cảnh báo ngân sách chỉ gửi thông báo, không tự dừng chi phí.

## Thời gian giữ dữ liệu

| Dữ liệu | Giữ mặc định |
|---|---:|
| Bronze và manifest thu thập | 30 ngày |
| Kết quả Data Quality | 90 ngày |
| Kết quả truy vấn Athena | 7 ngày |
| Dữ liệu tạm của Glue | 7 ngày |
| Silver, Gold và state | Không tự động hết hạn |

Vì bucket bật versioning, các phiên bản cũ của object vẫn có thể tính phí sau khi bản hiện tại đã hết hạn.

## Dọn dẹp an toàn

1. Tắt lịch chạy của pipeline trên EventBridge.
2. Xác nhận không còn execution Step Functions, Glue job hay crawler nào đang chạy.
3. Kiểm tra lock trong DynamoDB, và làm theo runbook phục hồi nếu có lượt chạy bị gián đoạn.
4. Xuất ra những bằng chứng cần giữ lại.
5. Kiểm tra `terraform plan -destroy`.
6. Chỉ bật tùy chọn xóa bucket kèm dữ liệu sau khi chắc chắn phần dữ liệu đó không cần giữ nữa.
7. Chạy `terraform destroy`.
8. Kiểm tra lại subscription, alarm, log group, bucket và rule theo lịch đã bị xóa đúng như dự kiến.

Destroy stack có thể xóa luôn dữ liệu đang giữ. Đừng dọn dẹp khi chưa kiểm tra đúng tài khoản, đúng region và chưa lưu lại bằng chứng cần thiết.

## Giới hạn đã biết

- Nguồn Arbeitnow chỉ lấy được tối đa hai trang.
- Việc publish Gold không atomic trên cả ba bảng mart.
- Phân loại vai trò dựa vào quy tắc theo tiêu đề tin nên có thể chồng lấn.
- Tin thiếu thông tin remote không có nghĩa là tin đó làm tại văn phòng.
- Các nguồn đã cấu hình không đại diện cho toàn bộ thị trường lao động.
- Dashboard chạy trên máy, không phải ứng dụng công khai cho nhiều người dùng.
- Kết quả của các lượt chạy trước không chứng minh pipeline hiện tại đang khỏe.

## Nhìn lại

Dự án giúp tôi ghép các dịch vụ AWS riêng lẻ thành một hệ thống dữ liệu vận hành được. Bài học lớn nhất là xử lý dữ liệu thành công vẫn chưa đủ. Hệ thống còn phải giữ được danh tính của từng lần quan sát, phân biệt nguồn bị lỗi với thay đổi thật của thị trường, kiểm tra chất lượng trước khi publish, giới hạn quyền, có tín hiệu sức khỏe, và cho người dùng dữ liệu cách từ chối kết quả đã cũ.

AI giúp tôi làm nhanh hơn ở khâu tìm hiểu, viết code, review và viết tài liệu, nhưng cũng vì vậy mà việc kiểm chứng càng quan trọng. Tôi phải đọc lại code được gợi ý, so với cách dịch vụ AWS thật sự hoạt động, chạy test, xem lại quyền và xác minh kết quả, chứ không nhận ngay những gì AI tạo ra khi chưa có bằng chứng.

