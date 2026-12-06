---
title: "Đơn đã giao rồi, sao hệ thống lại báo đang giao? Chuyện xử lý sự kiện trùng và sai thứ tự với SQS FIFO + DynamoDB"
menuTitle: "Blog 3"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

| | |
|---|---|
| **Ngày đăng** | 29/11/2026 |
| **Link bài trên AWS Study Group** | [Xem bài trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2353644462067179/) |
| **Loại bài** | Bài tự viết, kể lại cách OnTime Radar (mục 5.2) xử lý webhook bị trùng và đến sai thứ tự |

## Bài viết nói về gì

Bài mở đầu bằng một tình huống dễ hình dung: tin "Đã giao" đến trước, tin "Đang giao" bị chậm nên đến sau. Nếu hệ thống cứ ghi đè theo tin đến sau cùng, đơn hàng sẽ quay về "Đang giao" dù khách đã nhận hàng. Bài viết kể lại cách OnTime Radar tránh chuyện đó bằng SQS FIFO và DynamoDB, những gì tôi đã kiểm chứng được và những gì hệ thống còn chưa làm được. Tôi cũng nói rõ từ đầu rằng webhook có định dạng mô phỏng và do Replayer phát lại, chưa nối với hãng vận chuyển thật.

## Các ý chính

**1. FIFO chỉ là lớp lọc đầu tiên.** Mỗi vận đơn là một nhóm message, nên các tin của cùng một đơn được xử lý lần lượt, còn tin trùng trong vòng 5 phút bị loại ngay ở queue. Nhưng tin gửi lại sau 5 phút vẫn lọt qua, và FIFO chỉ giữ thứ tự tin đến queue chứ không biết việc nào xảy ra trước.

**2. DynamoDB chặn phần còn lại.** Mỗi sự kiện có một mã cố định, băm từ hãng, mã vận đơn, trạng thái gốc và thời điểm xảy ra. Dòng lịch sử chỉ được ghi nếu mã đó chưa có, và được ghi chung một transaction với trạng thái hiện tại. Trạng thái còn có số version để hai tiến trình không ghi đè lên nhau; đây là lưới an toàn, không phải cơ chế chống trùng.

**3. Sai thứ tự thì để luật nghiệp vụ quyết định.** Sự kiện cũ hơn sự kiện mới nhất đã áp dụng được xếp là Stale, còn sự kiện đi lùi hoặc đến khi đơn đã kết thúc được xếp là Rejected. Cả hai vẫn nằm trong lịch sử nhưng không đổi trạng thái. Ảnh dưới là một đơn trong kiểm thử: ba tin cũ đến sau "Delivered" đều thành Stale, và trạng thái cuối vẫn là Delivered.

![Ảnh đăng kèm bài: lịch sử một vận đơn giả lập trong DynamoDB, sắp theo giờ xử lý (UTC); ba sự kiện đến sau Delivered đều là Stale](../../../images/3-BlogsPosted/chaos-out-of-order.png)

**4. Kiểm chứng bằng test có đáp án.** Ngoài unit test, tôi thử 100 thứ tự đến khác nhau của cùng một bộ sự kiện và trạng thái cuối luôn khớp. Trong lượt kiểm thử trên AWS lúc 12:12 UTC ngày 24/11, 518 sự kiện giả lập được gửi trung bình khoảng 4,8 bản mỗi sự kiện, kết quả là đúng 518 dòng lịch sử và không có sai lệch. Sau đó tôi gửi lại 50 bản khi đã quá 5 phút, và cả 50 đều bị DynamoDB nhận ra là trùng. Lượt chạy trước đó lúc 11:42 UTC không đạt (41/50) vì công cụ kiểm thử gửi dồn và tính sai mốc 5 phút, còn dữ liệu vẫn khớp đáp án; tôi sửa công cụ rồi mới chạy lại. Chi tiết này không có trong bài đăng và nằm ở mục 5.2.6.

![Log của Processor ngày 24/11: đếm được 50 dòng Duplicate, là các bản gửi lại sau khi FIFO không còn chặn được](../../../images/3-BlogsPosted/chaos-duplicate-log.png)

**5. Một sự cố khi vận hành.** Từ 16/11 đến 24/11, 13 trong 798 lượt Replayer có một webhook bị API Gateway từ chối với mã 429 ở cả 5 lần thử, do giới hạn 10 request mỗi giây tôi đặt cho từng route. Replayer giữ nguyên vị trí và lượt sau gửi lại cả nhóm đơn. Có 11 webhook vì vậy đến sau sự kiện mới hơn và chỉ được lưu dưới dạng Stale. Cuối giai đoạn đó, event lake có 78.397 dòng ứng với đúng 78.397 mã sự kiện.

**6. Những chỗ chưa làm được.** Hai sự kiện cùng thời điểm thì kết quả còn phụ thuộc thứ tự đến. Ngày hẹn giao chỉ nằm trong một sự kiện đến muộn thì bị mất. Nếu Processor dừng đúng lúc đã ghi DynamoDB mà chưa ghi S3, dữ liệu phân tích sẽ thiếu sự kiện đó. Hệ thống cũng chưa lưu payload gốc và chưa xác thực chữ ký riêng cho từng hãng.

## Điều tôi học được khi viết bài

Sau dự án này, mình không còn giả định sự kiện sẽ đến đúng một lần và đúng thứ tự nữa. Queue lọc được nhiều, nhưng không thay được việc kiểm tra ở tầng dữ liệu: muốn chống trùng thì cần một mã ổn định cho mỗi sự việc, còn muốn xử lý sai thứ tự thì cần luật so theo thời điểm xảy ra. Mình cũng thấy viết ra giới hạn của hệ thống quan trọng không kém khoe kết quả, và thay vì tin là code đúng, mình nên có một bài test chứng minh điều đó.
