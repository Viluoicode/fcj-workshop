---
title: "Worklog Tuần 23"
date: 2026-12-06
weight: 23
chapter: false
pre: " <b> 1.23. </b> "
---

### Mục tiêu tuần 23:

* OnTime Radar: siết phần vận hành (khôi phục dữ liệu, chống xóa nhầm, giữ log) và chạy thử Clean Up trên một stack tạm.
* Job Market: đo lại chi phí sau khi bỏ crawler và cập nhật Workshop theo hệ thống đang chạy.
* Job Market Radar: làm phần so khớp CV chạy ổn định và nhanh hơn.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Job Market: đo lại chi phí 5 lượt chạy sau khi bỏ crawler (khoảng 0,084 USD mỗi lượt) và đối chiếu với Cost Explorer; cập nhật Workshop vì Gold đã có sáu bảng, thêm lệnh kiểm tra cho lab và Clean Up <br> - Job Market Radar: giới hạn 200 lượt so khớp CV mỗi ngày bằng DynamoDB, giảm cold start, đọc cấp bậc, quốc gia và số năm kinh nghiệm từ CV, làm lại giao diện trang chủ | 30/11/2026 | 30/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://github.com/Viluoicode/job-market-radar> <br> <https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html> |
| 3 | - OnTime Radar: giữ log CloudWatch 30 ngày, bật point-in-time recovery cho DynamoDB, ghim phiên bản NuGet và để Dependabot theo dõi; deploy qua GitHub Actions có bước duyệt <br> - Job Market Radar: sửa loader để đóng tin không còn trong lần nạp, sửa cách so khớp CV theo chức danh và kỹ năng; quay video demo | 01/12/2026 | 01/12/2026 | <https://github.com/Viluoicode/ontime-radar> <br> <https://github.com/Viluoicode/job-market-radar> <br> <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Point-in-time-recovery.html> |
| 4 | - OnTime Radar: chạy thử Clean Up trên stack tạm `shipment-sla-test` ở us-east-1: dựng 4 phút 57 giây, thử xóa khi còn termination protection (bị chặn), xóa xong 3 phút 55 giây, 16 loại tài nguyên còn lại đều bằng 0 <br> - Cập nhật kết quả vận hành 16/11–01/12 vào README; AWS duyệt nâng quota Lambda từ 10 lên 1.000 | 02/12/2026 | 02/12/2026 | <https://github.com/Viluoicode/ontime-radar> <br> <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-protect-stacks.html> |
| 5 | | 03/12/2026 | 03/12/2026 | |
| 6 | - OnTime Radar: `LateDeliveryAlarm` tự chuyển sang ALARM lúc 12:26 khi replayer chạy tới tuần Black Friday 2017; mình xem lại tỷ lệ trễ và lịch sử alarm | 04/12/2026 | 04/12/2026 | <https://github.com/Viluoicode/ontime-radar> <br> <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| 7 | - Tham gia AWS re:Invent 2026 Watch & Build Party tại văn phòng AWS; thi Build Time, xây webshop fullstack bằng Kiro và AgentWorks trong 90 phút (xem 4.4) | 05/12/2026 | 05/12/2026 | <https://kiro.dev/docs/> |

### Kết quả đạt được trong tuần 23:

* OnTime Radar giờ khôi phục được bảng về bất kỳ giây nào trong 35 ngày, và không xóa nhầm được stack khi còn bật bảo vệ.
* Lần chạy thử Clean Up cho mình bằng chứng là template xóa được sạch thật, chứ không chỉ viết hướng dẫn trên giấy. Hệ thống thật vẫn đạt 11/11 dòng kiểm tra trước và sau khi thử.
* Chi phí Glue của Job Market sau khi bỏ crawler còn khoảng 2,5 USD mỗi tháng, cao hơn con số 2 USD mình ước tính trước đó. Bài học là ước tính nên được đo lại, không giữ nguyên.
* Alarm tự phát hiện đợt trễ của tuần Black Friday 2017 trên dữ liệu thật. Mình cũng thấy alarm bật tắt nhiều lần vì khung 15 phút còn ngắn, và ghi lại thành một hạn chế.
