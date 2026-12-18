---
title: "Worklog Tuần 24"
date: 2026-12-13
weight: 24
chapter: false
pre: " <b> 1.24. </b> "
---

### Mục tiêu tuần 24:

* Theo dõi hai hệ thống sau khi nộp báo cáo.
* Học lại phần Amazon VPC còn hổng từ Tuần 6: NAT gateway, VPC endpoint, security group và network ACL.
* Bắt đầu tìm hiểu AWS KMS, phần mình tự đánh giá là chưa nắm chắc.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra lại hai hệ thống: các lượt chạy đêm của Job Market vẫn thành công, sáu alarm OK; `LateDeliveryAlarm` của OnTime Radar vẫn bật tắt nhiều lần như hạn chế đã ghi <br> - Đọc lại phần alarm của CloudWatch để hiểu cách period và số datapoint ảnh hưởng tới việc bật tắt | 07/12/2026 | 07/12/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://github.com/Viluoicode/ontime-radar> <br> <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| 3 | - Học lại NAT gateway: vì sao subnet private cần NAT để ra internet, và NAT tính phí theo giờ cộng theo GB dữ liệu <br> - Đọc về gateway endpoint cho S3 và DynamoDB: không mất phí, lưu lượng không đi qua NAT. Đây là phần Tuần 6 mình ghi là chưa nắm | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html> <br> <https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html> |
| 4 | - So sánh security group (stateful, gắn vào ENI) với network ACL (stateless, gắn vào subnet, có rule chặn) <br> - Đọc về VPC Flow Logs để biết lúc nào nên bật khi cần điều tra kết nối | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html> <br> <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html> <br> <https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html> |
| 5 | - Bắt đầu với AWS KMS: khóa do AWS quản lý và khóa do mình quản lý, key policy, envelope encryption (dùng data key để mã hóa dữ liệu, KMS chỉ giữ khóa chính) | 10/12/2026 | 10/12/2026 | <https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html> |
| 6 | - So sánh SSE-S3, SSE-KMS và tự quản lý khóa trên S3; đối chiếu với Terraform của Job Market, các bucket đang dùng SSE-S3 (AES256) <br> - Đọc về xoay vòng khóa (key rotation) và chi phí mỗi khóa KMS mỗi tháng | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html> <br> <https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html> <br> <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> |

### Kết quả đạt được trong tuần 24:

* Mình giải thích được vì sao OnTime Radar chọn không dùng VPC: không có NAT gateway thì cũng không có khoản phí theo giờ của nó. Nếu sau này phải đặt Lambda vào VPC, mình sẽ dùng gateway endpoint cho S3 và DynamoDB trước.
* Phân biệt được security group và network ACL, phần trước đây mình hay nhầm.
* Hiểu envelope encryption ở mức đủ để đọc cấu hình. Với dữ liệu công khai như tin tuyển dụng, SSE-S3 là đủ; SSE-KMS đáng dùng khi cần kiểm soát ai được giải mã và có log của từng lần dùng khóa.
