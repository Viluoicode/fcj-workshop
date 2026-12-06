---
title: "Xử lý sự cố và hướng phát triển"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 5.2.8. </b> "
---

Trang này kể lại những vấn đề gặp khi xây dựng và vận hành OnTime Radar. Mã commit thuộc repository ontime-radar.

## Ba vấn đề đáng nhớ nhất

### API trả 503 khi có lưu lượng thật

Khi bộ phát lại dữ liệu Olist bắt đầu chạy, API Gateway trả 503 cho một số webhook. Tài khoản AWS mới chỉ chạy được 10 Lambda cùng lúc, mà processor lại mở thêm một instance cho mỗi nhóm vận đơn, nên nó chiếm hết cả 10 và API không còn chỗ chạy.

Tôi giới hạn processor ở 2 instance chạy đồng thời (commit e835dd5, 16/11) để chừa chỗ cho API. Sau đó tôi gửi yêu cầu nâng quota, và ngày 02/12 AWS duyệt nâng giới hạn từ 10 lên 1.000. Tôi chưa chạy lại phép thử dồn 80 request sau khi nâng, nên chưa có số đo mới cho trường hợp này.

### Alarm giao trễ bật tắt liên tục

Alarm đầu tiên báo khi có từ 5 đơn trễ trở lên trong một giờ. Với khoảng 80 đơn giao mỗi giờ, nó báo động ba lần chỉ trong một buổi sáng. Con số 5 là cố định, nên giờ nào đông đơn thì trông cũng giống như có sự cố.

Tôi chuyển sang tính tỷ lệ trễ: chỉ báo khi từ 20% đơn trở lên bị trễ trong 2 trên 3 khung 15 phút liên tiếp, và chỉ tính khung có ít nhất 10 đơn đã giao. Khi hết sự cố, alarm cũng gửi email báo lại (commit b6c2dfa, 19/11).

### Suýt đưa file chứa secret lên GitHub

File cấu hình của SAM chứa webhook secret và đã có trong .gitignore, nhưng git vẫn hiện nó là file chưa được theo dõi. Nguyên nhân là tôi để chú thích ngay sau tên file trên cùng một dòng. Git không hiểu đó là chú thích mà coi là một phần của tên file, nên dòng đó không bao giờ khớp. Chuyển chú thích lên dòng riêng là xong (commit d77358c, 16/11).

## Các vấn đề khác

| Vấn đề | Cách xử lý | Commit |
|---|---|---|
| Lần deploy qua OIDC đầu tiên bị từ chối, vì token của GitHub giờ ghi kèm ID của chủ sở hữu và repository còn trust policy chỉ so theo tên | So theo các ID cố định; repository mới tạo trùng tên cũng không dùng được role | 01b4e9c (20/11) |
| Khi vài webhook trong một lượt bị lỗi, con trỏ phát lại vẫn tiến nên các đơn đó không được gửi lại | Con trỏ chỉ tiến khi không còn lỗi tạm thời nào; gửi lại vẫn an toàn vì bản trùng bị loại | 81576a1 (20/11) |
| Payload sai cấu trúc làm API trả 500, mà gặp 500 thì hãng sẽ gửi lại mãi | Mọi adapter kiểm tra cấu trúc trước rồi trả 400, kèm 7 test hồi quy | ac243b0 (23/11) |

## Giới hạn đã biết

| Giới hạn | Ảnh hưởng hiện tại | Hướng sửa |
|---|---|---|
| **R1:** hai sự kiện có thời điểm giống hệt nhau; sự kiện đến sau thắng | 0 vận đơn bị ảnh hưởng: dữ liệu phát lại không bao giờ có thời điểm trùng | Phân xử theo thứ tự cố định (hạng trạng thái, rồi mã gốc) |
| **R2:** ngày hẹn giao chỉ nằm trong một sự kiện đến muộn sẽ bị mất, nên vận đơn không được tính vào tỷ lệ đúng hạn | 0 vận đơn bị ảnh hưởng: replayer gửi ngày hẹn trong mọi webhook | Cho sự kiện đến muộn điền các trường còn trống mà không đổi trạng thái |
| Alarm giao trễ dùng khung 15 phút, mỗi khung chỉ khoảng 20 đơn giao | Khi tỷ lệ trễ dao động quanh ngưỡng 20%, alarm bật tắt nhiều lần: từ 04 đến 06/12 có 19 lần vào ALARM, mỗi lần một email. Không tốn thêm chi phí | Dùng khung 1 giờ, hoặc chỉ gửi email khi vào ALARM |
| DynamoDB và S3 không được ghi trong cùng một transaction | Nếu Lambda dừng giữa hai lần ghi, sự kiện sẽ thiếu trong Athena. Tra cứu và alarm không bị ảnh hưởng | Ghi lake từ DynamoDB Streams |
| Việc tính trễ so ngày theo UTC với ngày hẹn | 280/96.470 đơn (0,29 điểm phần trăm) bị tính trễ dù giao vào buổi tối đúng ngày hẹn theo giờ Brazil | So theo múi giờ của khu vực giao |
| Hãng, mã vận đơn và các bước đang vận chuyển là giả lập | Tỷ lệ giao thất bại không phản ánh hãng thật | Kết nối API thật của hãng |
| Dữ liệu đến từ Brazil | Khu vực là các bang của Brazil, không phải tỉnh của Việt Nam | Dùng dữ liệu đơn hàng Việt Nam khi có |

Mỗi giới hạn R1/R2 có một test tên `Known_gap_...` ghi lại hành vi hiện tại, nên khi sửa quy tắc thì test đó buộc phải đổi theo.

Hai điểm từ lần tự review đã được xử lý ngày 24/11 (commit 97a052e): truy vấn Athena bị dừng khi quá thời gian chờ hoặc khi request bị hủy, và kết quả trong `athena-results/` tự xóa sau 7 ngày.

## Hướng phát triển

Nếu tiếp tục, tôi muốn đưa OnTime Radar từ một bản demo thành thứ một shop thật dùng được. Ba hướng tôi thấy đáng làm nhất:

1. **Nhiều shop dùng chung (multi-tenant).** Thêm `tenantId` vào khóa của DynamoDB và tách Cognito theo từng shop, để một hệ thống phục vụ được nhiều cửa hàng mà dữ liệu không lẫn vào nhau.
2. **Adapter cho hãng thật.** Viết adapter cho GHN, GHTK, Viettel Post, J&T và SPX. Kiến trúc hiện tại đã tách adapter riêng cho từng hãng, nên phần còn lại chủ yếu là đọc tài liệu API của họ.
3. **Đối soát COD hoặc báo trước cho người mua.** Đối chiếu tiền thu hộ với đơn đã giao, hoặc nhắn qua Zalo ZNS hay SMS khi một đơn sắp trễ, trước khi người mua phải hỏi.

Bên cạnh đó vẫn còn vài việc kỹ thuật: cấp secret riêng cho từng hãng hoặc ký webhook bằng HMAC trong Secrets Manager, thu hẹp quyền IAM của API, processor và replayer, ghi event lake từ DynamoDB Streams, và nâng AWS SDK lên v4.
