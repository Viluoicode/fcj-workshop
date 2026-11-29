---
title: "Xử lý sự cố và hướng phát triển"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 5.1.8. </b> "
---

# Xử lý sự cố và hướng phát triển

Trang này kể lại những vấn đề tôi gặp hoặc phát hiện ra khi làm pipeline. Ba chuyện đáng nhớ nhất tôi viết kỹ hơn, phần còn lại gom vào bảng ở cuối. Mã commit được ghi kèm để đối chiếu với repository.

## Ba vấn đề đáng nhớ nhất

### Một board tuyển dụng đổi chỗ

Từ ngày 6/11, alarm về độ phủ nguồn báo liên tục và tin của Mistral AI không được cập nhật nữa. Công ty này đã chuyển trang tuyển dụng từ Lever sang Ashby, nên board cũ trả về lỗi 404 và ngày nào cũng bị tính là một board lỗi.

Việc sửa khá nhanh: tôi thay mục Lever bằng board Ashby trong danh mục nguồn, vẫn giữ đủ 36 board. Tôi thêm một test không cho cùng một công ty nằm ở hai nền tảng, vì như vậy tin của họ sẽ bị đếm hai lần (commit be0e63f, 21/11). Điều tôi nhớ nhất là alarm đã báo suốt hai tuần rồi tôi mới xử lý. Alarm chỉ có ích khi có người đọc.

![Biểu đồ của alarm source-coverage-low từ 31/10 đến 27/11/2026: SourceSuccessRatio giảm từ 1 xuống khoảng 0,97 vào ngày 6/11 và trở lại 1 vào ngày 21/11](../../../../images/5-Workshop/5.1-JobMarket/alarm-source-coverage.jpg)

*SourceSuccessRatio giảm còn khoảng 0,97 (35/36 board) từ ngày 6/11 và trở lại 1 sau khi sửa vào ngày 21/11.*

### Chạy lần đầu được, chạy lại thì bị chặn

Ngày 30/09, ngay sau khi tách IAM role cho từng job, lượt chạy Gold đầu tiên thành công nhưng chạy lại trong cùng ngày thì bị AccessDenied. Khi ghi đè một partition, Spark tạo thêm một file đánh dấu thư mục, và file này nằm ngoài phần S3 mà role Gold được ghi. Lượt đầu không phải ghi đè nên không gặp.

Tôi không mở quyền cho cả bucket mà chỉ cho phép đúng ba file đánh dấu của ba bảng. Bảy phút sau, lượt chạy lại thành công. Bản kiểm tra quyền của ngày hôm đó có cả trường hợp được phép lẫn một trường hợp phải bị từ chối, được lưu trong thư mục docs/evidence của repository.

![Glue console, chi tiết lượt chạy jobmarket-aws-silver-to-gold ngày 30/09/2026: lượt chạy lỗi vì role Gold không được phép s3:PutObject lên key gold/fact_job_posting_$folder$; account ID đã được che](../../../../images/5-Workshop/5.1-JobMarket/glue-accessdenied.jpg)

*Lượt chạy lại bị lỗi trên Glue console.*

### Chuyển Gold từ Parquet sang Iceberg

Tôi không chuyển thẳng mà cho job ghi cả hai bản trong vài ngày rồi so từng dòng. Lần so đầu tiên ra kết quả lạ: số dòng của ba bảng giống hệt nhau (8.682, 15 và 15) nhưng dòng nào cũng bị báo là khác. Hóa ra Athena đọc thời gian của Parquet ở mức mili giây, còn Iceberg giữ micro giây của Spark. Sau khi làm tròn về mili giây, hai bản không lệch dòng nào (commit 7ab87d9, 23/11).

Lượt chạy 01:00 ngày 24/11, cho dữ liệu ngày 23/11, thì bước ghi Iceberg lỗi "Column is not iterable", dù mọi test trên máy đều đã qua. Ngày đầu bảng chưa có nên code chỉ tạo bảng mới, đến ngày thứ hai mới chạy vào nhánh ghi đè. Máy tôi chạy Spark 3.5, còn Glue 4.0 chạy PySpark 3.3, bản này vẫn còn lỗi khi chuyển điều kiện ghi đè sang Java. Tôi đổi sang gọi thẳng writer phía Java và thêm một test giả lập PySpark 3.3, để cách gọi cũ lỗi ngay trên máy (commit daf28a3, 24/11).

Lần đó không mất dữ liệu: phần đọc vẫn dùng Parquet và bản Parquet của ngày 23/11 có đủ 8.630 dòng. Chỉ bảng Iceberg là thiếu ngày này.

![Bản ghi shadow ngày 24/11 với trạng thái FAILED và lỗi Column is not iterable, thay đổi một dòng code, và kết quả pytest trước và sau khi sửa](../../../../images/5-Workshop/5.1-JobMarket/iceberg-spark33.png)

*Bản ghi lỗi, thay đổi code và test tái hiện phiên bản PySpark cũ.*

## Các vấn đề khác

| Vấn đề | Cách xử lý | Commit |
|---|---|---|
| Nếu một lượt chạy bị timeout hoặc bị dừng, bước nhả lock không chạy, lock nằm lại và các lượt sau không khởi động được | Thêm Lambda dọn lock (lock janitor), chỉ xóa lock khi lượt chạy giữ lock đã kết thúc và không còn Glue job nào chạy | 9dacb34 (21/11) |
| Một test cho thấy chạy lại một ngày mà kết quả rỗng thì dòng cũ vẫn còn trong Gold | Ghi đè rõ ràng đúng ngày được yêu cầu, trong một lần commit Iceberg | d733030 (22/11) |
| Lấy 36 board song song rồi mới ghi một lần sẽ giữ khoảng 150 MB JSON trong bộ nhớ, trong khi Glue Python Shell chỉ có khoảng 1 GB RAM | 5 thread lấy dữ liệu, ghi S3 lần lượt, giữ tối đa 10 board trong bộ nhớ | 066c331 (22/11) |
| Công cụ lint muốn đổi sang cú pháp của Python 3.11, còn Glue Python Shell chạy Python 3.9 | Khai báo phiên bản đích là Python 3.9 cho linter | 37d537f (21/11) |
| Unit test lỗi vì Spark không tự đoán được kiểu của cột chỉ có giá trị rỗng | Khai báo schema rõ ràng trong test | d1136a4 (28/07) |
| Streamlit cảnh báo về một tham số đã bị bỏ | Đổi sang tham số mới | a9dd23e (29/07) |
| Tiếng Việt trong tài liệu bị lỗi ký tự | Ép UTF-8 và thêm test kiểm tra encoding | e829916 (20/11) |
| CI lỗi vì thiếu pandas | Thêm vào danh sách thư viện cho test | 44cf03d (20/11) |

## Hướng phát triển

- Bỏ giới hạn trang của Arbeitnow. Feed này đang bị giới hạn hai trang nên một số tin bị bỏ sót.
- Dashboard dùng chung. Ứng dụng Streamlit hiện chỉ chạy trên máy tôi. Một bản host sẵn, chỉ đọc, sẽ cho người khác dùng mà không cần credential AWS.
- Triển khai từ CI. CI đã chạy test, `terraform validate` và Checkov. Bước tiếp theo là chạy `plan` trên mỗi pull request để review, dùng credential ngắn hạn qua OIDC.
- Phân loại vai trò tốt hơn. Title đang được gán vào vai trò bằng quy tắc. Một mẫu dữ liệu có gán nhãn sẽ cho biết các quy tắc đó sai bao nhiêu.
- Job Market Radar. Ứng dụng riêng, bắt đầu từ 26/11/2026, nạp các bảng Gold vào Postgres và cung cấp API xem xu hướng, tìm việc. Phiên bản tiếp theo chuyển sang .NET 10, dashboard Blazor, Lambda và RDS viết bằng Terraform.
