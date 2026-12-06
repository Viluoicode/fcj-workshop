---
title: "AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City"
date: 2026-12-05
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

## Thông tin sự kiện

- **Ngày tổ chức:** Thứ Bảy, 05/12/2026 · 09:00–12:00
- **Địa điểm:** Văn phòng AWS, tầng 26, Bitexco Financial Tower, số 2 đường Hải Triều, phường Sài Gòn, Thành phố Hồ Chí Minh
- **Đơn vị tổ chức:** AWS Student Builder Group HUFLIT (host: IT An, Danh Hoàng Hiếu Nghị), cộng đồng AWS Builder
- **Vai trò:** Người tham dự; thí sinh phần thi Build Time (Take Ownership Build Challenge)
- **Hình thức:** Xem lại các phiên re:Invent 2026, nghe talk chuyên đề và thi cá nhân 90 phút trên laptop của mình
- **Quy mô:** khoảng 120 người, đăng ký theo waitlist

## Tổng quan sự kiện

Sự kiện dành cho người yêu công nghệ, kể cả người mới, để cập nhật những điểm nổi bật về Kiro tại AWS re:Invent 2026 và thử xây một ứng dụng fullstack theo hướng AI-SDLC, tức vòng đời phát triển phần mềm có AI tham gia. Phần tôi chờ nhất là Build Time: mỗi người dùng Kiro cùng quy trình AgentWorks để làm xong một webshop trong 90 phút.

## Chương trình

| Giờ | Hoạt động |
|---|---|
| 09:00 | Khai mạc |
| 09:10 | Watch Party: xem lại các phiên về Kiro tại re:Invent 2026 |
| 09:25 | Talk: Kiro và AI-SDLC |
| 09:45 | Công bố đề thi, giải đáp nhanh |
| 09:55 | Build Time: bắt đầu tính giờ 90 phút |
| 11:25 | Hết giờ làm bài; Lucky Spin trong lúc ban giám khảo chấm |
| 11:30 | Hạn chót nộp form bài thi |
| 11:40 | Công bố kết quả, trao giải và bế mạc |

## Đề thi

Đề yêu cầu làm webshop cho Take Ownership, một cửa hàng bán laptop, điện thoại và máy tính bảng đã tân trang. Điểm khác so với một webshop bình thường là khách phải thấy rõ máy mình mua cũ tới đâu: mỗi thiết bị có cấp độ ngoại hình từ A đến loại chỉ lấy linh kiện, kèm phần trăm pin. Ngoài phần cửa hàng (tìm, lọc, giỏ hàng, đặt hàng) còn có trang quản trị cho chủ shop, cùng vài luật như phí giao hàng theo giá trị đơn và không được bán vượt tồn kho.

Stack được chọn sẵn là React với Vite và TypeScript cho giao diện, FastAPI trên Python 3.12 cho backend và SQLite để lưu dữ liệu. Code phải viết bằng Kiro theo quy trình AgentWorks, commit dần trong giờ thi và đẩy lên một repo GitHub công khai trước khi hết giờ. Phần cài công cụ, clone repo đề và thêm AgentWorks được làm trước giờ thi nên không tính vào 90 phút.

## Phần tôi đã thực hành

Tôi chọn chạy AgentWorks ở chế độ rút gọn cho vừa 90 phút: quét repo, phân tích yêu cầu, lập kế hoạch, viết code rồi build và kiểm tra, gom vào một unit duy nhất và tắt các phần mở rộng. Sau mỗi bước, agent ghi tài liệu vào `agentworks-docs/` rồi dừng chờ duyệt. Tôi đọc, đối chiếu với đề rồi mới cho chạy tiếp, nên phần lớn thời gian tôi ngồi đọc và quyết định chứ không gõ code.

Lúc 10:19 tôi commit phần yêu cầu. Đến 10:36 đã có backend, cửa hàng, giỏ hàng, đặt hàng và trang quản trị, và 10:41 thì toàn bộ test chạy xanh, tức xong phần bắt buộc sau khoảng 45 phút. Thời gian còn lại tôi làm thêm: sắp xếp theo giá hoặc pin, giữ giỏ hàng khi tải lại trang, kiểm tra số điện thoại và email, xóa thiết bị có hỏi xác nhận, đổi trạng thái đơn (hủy thì hoàn kho), tra cứu đơn theo số điện thoại và trang tổng quan cho chủ shop. Tính năng tự chọn của tôi là "minh bạch tình trạng máy": lọc theo mức pin tối thiểu và gắn nhãn "Còn ít hàng". Commit cuối lúc 11:06 sửa giao diện và thêm phần tra cứu đơn.

Khi nộp, `npm test` chạy 13 test Vitest, 58 test pytest và 1 test Playwright từ đầu đến cuối, tất cả đều đạt và trình duyệt không báo lỗi.

## Bài học rút ra

- **Với AI-SDLC, việc của mình là duyệt và quyết định.** Agent viết code nhanh, nhưng nếu tôi không đọc kỹ requirements và kế hoạch thì nó sẽ làm nhanh một thứ sai.
- **Credit cũng là tài nguyên cần quản lý.** Tài khoản chỉ còn khoảng 50 credit, nên tôi giữ model Auto, gom câu trả lời vào một lần gửi và tránh hỏi qua hỏi lại.
- **Làm cho chạy được trước rồi mới làm thêm.** Có test xanh cho phần bắt buộc thì lúc nào bài cũng ở trạng thái nộp được.
- **Commit theo từng mốc nhỏ** vừa đúng thể lệ, vừa luôn có bản an toàn để quay lại.
- **Đọc thể lệ và repo đề từ hôm trước** giúp tôi không mất thời gian vì sai stack hay sửa nhầm thư mục bị cấm.

## Hình ảnh sự kiện

![Ảnh selfie cùng các bạn tham dự mặc áo First Cloud AI Journey, ngồi cạnh laptop trong phòng làm bài ở văn phòng AWS, Bitexco Financial Tower](../../../Image/event%204/checkin.jpg)

*Trong phòng thi Build Time tại văn phòng AWS, ngày 05/12/2026.*
