---
title: "Nhật ký công việc"
date: 2026-07-03
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

Worklog này ghi lại 27 tuần thực tập (đến ngày 29/12/2026), chia thành hai giai đoạn: 12 tuần lý thuyết và 15 tuần dự án. Những tuần cuối mình theo dõi hai hệ thống đang chạy, tự học lại những phần còn yếu và bắt đầu dọn dẹp hạ tầng.

**Giai đoạn A (Tuần 1-12) - Lý thuyết và nền tảng AWS:** học có hệ thống các dịch vụ AWS cốt lõi, thực hành lab và tham gia sự kiện.

**Giai đoạn B (Tuần 13-27) - Dự án:** Project 1 (Tuần 13-20, củng cố thêm ở Tuần 21-22) là Job Market AWS Pipeline, cũng là Workshop chính; Project 2 (Tuần 21-27) là OnTime Radar (Shipment SLA Service), song song với việc hoàn tất Project 1. Bản prototype đầu tiên của Project 1 được bắt đầu từ cuối tháng 6/2026, trước khi thực tập chính thức bắt đầu (03/07/2026), và lịch sử commit trên Git phản ánh điều này. Trong Giai đoạn B, tôi xác định lại phạm vi, thiết kế lại, hardening và triển khai dự án trên AWS bằng kiến thức từ Giai đoạn A (Terraform, Bronze/Silver/Gold, Data Quality, Step Functions, monitoring, testing và tài liệu).

### Giai đoạn A - Lý thuyết (Tuần 1-12)

**Tuần 1:** [Làm quen môi trường thực tập và tìm hiểu công ty](1.1-week1/)

**Tuần 2:** [Điện toán đám mây và kiến thức AWS nền tảng](1.2-week2/)

**Tuần 3:** [AWS Identity and Access Management](1.3-week3/)

**Tuần 4:** [Amazon EC2 và kiến thức compute nền tảng](1.4-week4/)

**Tuần 5:** [Amazon S3 và AWS CLI](1.5-week5/)

**Tuần 6:** [Amazon VPC và kiến thức networking nền tảng](1.6-week6/)

**Tuần 7:** [Amazon RDS và DynamoDB](1.7-week7/)

**Tuần 8:** [AWS Lambda và kiến trúc serverless](1.8-week8/)

**Tuần 9:** [CloudWatch, CloudTrail và quản lý chi phí](1.9-week9/)

**Tuần 10:** [Amazon SNS, SQS và Prove It Day 01](1.10-week10/)

**Tuần 11:** [API Gateway, EventBridge và Prove It Day 02](1.11-week11/)

**Tuần 12:** [Container, ECS, Fargate và Prove It Day 03](1.12-week12/)

### Giai đoạn B - Dự án (Tuần 13-27)

**Tuần 13:** [Xác định lại phạm vi và thiết kế kiến trúc AWS cho Project 1](1.13-week13/)

**Tuần 14:** [Test, dashboard reader và security hardening](1.14-week14/)

**Tuần 15:** [Rà soát thiết kế Silver và sự kiện AWS](1.15-week15/)

**Tuần 16:** [Rà soát Gold, Athena và bắt đầu sơ đồ kiến trúc](1.16-week16/)

**Tuần 17:** [Sơ đồ kiến trúc: orchestration, lock và IAM](1.17-week17/)

**Tuần 18:** [Rà soát monitoring, dashboard reader và bảo mật](1.18-week18/)

**Tuần 19:** [Rà soát toàn bộ dự án](1.19-week19/)

**Tuần 20:** [Tài liệu và bàn giao Project 1](1.20-week20/)

**Tuần 21:** [Khởi động OnTime Radar và củng cố Job Market](1.21-week21/)

**Tuần 22:** [Chuyển reader sang Iceberg và kiểm thử chaos](1.22-week22/)

**Tuần 23:** [Vận hành, chạy thử Clean Up và đo lại chi phí](1.23-week23/)

**Tuần 24:** [Theo dõi hệ thống, học lại VPC và bắt đầu KMS](1.24-week24/)

**Tuần 25:** [Secret, alarm, SDK v4 và ôn lại hai dự án](1.25-week25/)

**Tuần 26:** [Học lại IAM, KMS, DynamoDB, Lambda và API Gateway](1.26-week26/)

**Tuần 27:** [RDS trong VPC và bắt đầu Clean Up Job Market](1.27-week27/)
