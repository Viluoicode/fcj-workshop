---
title: "Job Market AWS Pipeline"
date: 2026-11-12
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Tổng quan

Job Market AWS Pipeline là workshop data engineering trên AWS. Pipeline thu thập tin tuyển dụng từ các API công khai, lưu từng lần quan sát vào data lake để truy vết được, xử lý qua ba tầng Bronze, Silver và Gold, rồi đưa dữ liệu đã publish cho Amazon Athena và dashboard Streamlit chạy trên máy.

Bài toán đặt ra khá thực tế: mỗi nền tảng tuyển dụng dùng một schema khác nhau, nguồn có thể lỗi hoặc trả về thiếu dữ liệu, và một tin có thể thay đổi hoặc biến mất theo thời gian. Một script tải dữ liệu chạy thành công chưa chứng minh được dữ liệu còn mới, đầy đủ, đã loại trùng và đủ an toàn để publish.

## Lịch sử dự án

Tôi bắt đầu bản prototype đầu tiên từ cuối tháng 6/2026, trước khi vào thực tập. Lúc đó nó chỉ là vài script tải tin về máy. Trong giai đoạn dự án của kỳ thực tập (Tuần 13-22), tôi dùng những gì học được ở 12 tuần lý thuyết để xác định lại phạm vi, thiết kế lại kiến trúc, siết bảo mật rồi đưa lên AWS bằng Terraform, có Data Quality gate, điều phối, giám sát và test.

## Demo

Video dưới đây tôi dựng từ kết quả các lệnh chạy thật trên hệ thống ngày 06/12/2026: các lượt Step Functions gần nhất, completion marker, truy vấn Athena đọc đúng snapshot đã publish, trạng thái sáu alarm và script kiểm tra độ mới. Xen giữa là sơ đồ kiến trúc và ảnh dashboard có trong báo cáo. Video không có giọng đọc, phần giải thích nằm ở phụ đề.

<video controls preload="metadata" width="100%" title="Demo Job Market AWS Pipeline">
  <source src="../../../videos/job-market-pipeline-demo.mp4" type="video/mp4">
</video>

Dữ liệu Gold của pipeline hiện được Job Market Radar dùng, đây là một ứng dụng web riêng mà tôi làm sau, nằm ngoài phạm vi workshop này. Video thứ hai cho thấy dữ liệu từ pipeline được dùng như thế nào: xu hướng kỹ năng, danh sách việc làm và so khớp CV.

<video controls preload="metadata" width="100%" title="Demo Job Market Radar">
  <source src="../../../videos/job-market-radar-demo.mp4" type="video/mp4">
</video>


## Mục tiêu dự án

- Thu thập một mẫu dữ liệu tuyển dụng được cấu hình mỗi ngày mà không phụ thuộc vào máy cá nhân.
- Lưu lại dữ liệu quan sát từ từng nguồn cùng manifest đã ghi xong để truy vết.
- Chuẩn hóa dữ liệu và theo dõi vòng đời của từng tin ở tầng Silver.
- Kiểm tra Data Quality trước khi cập nhật trạng thái đã publish.
- Tạo các bảng Gold truy vấn được theo tin, vai trò, công ty, địa điểm và hình thức remote.
- Tự động hóa quy trình và không cho hai lượt chạy cùng ghi một lúc.
- Theo dõi độ mới của dữ liệu và độ phủ nguồn, độc lập với pipeline chính.
- Làm dashboard biết từ chối dữ liệu đã cũ, publish chưa xong hoặc đang chạy dở.

## Phạm vi

Mẫu dữ liệu được cấu hình gồm 36 boards thuộc Greenhouse, Lever, Ashby và Arbeitnow. Hệ thống được xây dựng như một batch pipeline phục vụ học tập và portfolio. Dự án không khẳng định đại diện toàn bộ thị trường việc làm, không đề xuất việc làm cá nhân và không đảm bảo mọi posting vẫn còn mở trên website của nhà tuyển dụng.

## Các dịch vụ AWS chính

- Amazon S3
- AWS Glue Python Shell và AWS Glue Spark
- AWS Step Functions
- Amazon EventBridge
- Amazon DynamoDB
- AWS Glue Data Catalog (bảng Gold dạng Apache Iceberg)
- Amazon Athena
- AWS Lambda
- Amazon CloudWatch
- Amazon SNS
- AWS IAM

## Quá trình phát triển có AI hỗ trợ

AI hỗ trợ nghiên cứu, đề xuất triển khai, review code, xây dựng ý tưởng kiểm thử và tài liệu. Tôi chịu trách nhiệm xác định yêu cầu, kiểm tra quyết định kiến trúc, xác minh code được đề xuất, kiểm tra hành vi trên AWS, xử lý lỗi, kiểm thử pipeline và ghi lại các kết quả đã được kiểm chứng.

## Các phần của Workshop

1. Kiến trúc và thiết kế
2. Chuẩn bị môi trường
3. Lấy dữ liệu và tầng Bronze
4. Silver, kiểm tra chất lượng và Gold
5. Điều phối, bảo mật và giám sát
6. Dashboard, kiểm thử và kết quả
7. Chi phí, dọn dẹp và nhìn lại
8. Xử lý sự cố và hướng phát triển

## Evidence hiện có

Từ 15/09 đến 05/12/2026 (tính theo ngày UTC), cả 82 lượt chạy đêm theo lịch đều thành công. Snapshot ngày 21/11 có 8.672 tin đang mở từ 467 công ty, thu thập từ 36/36 board; bản publish sáng 06/12 có 8.758 tin, cũng từ 36/36 board. Các con số này mô tả một thời điểm trong quá khứ; mục 5.1.6 hướng dẫn cách kiểm tra trạng thái hiện tại của pipeline.

