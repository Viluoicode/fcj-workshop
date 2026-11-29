---
title: "Worklog Tuần 6"
date: 2026-08-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Ôn lại kiến thức mạng (IP, CIDR, subnet) vì đây là nền để đọc phần VPC.
* Đọc về Amazon VPC để biết một mạng trên AWS gồm những thành phần nào và chúng nối với nhau ra sao.

### Các công việc đã thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn lại địa chỉ IPv4, cách đọc CIDR (/16, /24), subnet, port và DNS <br> - Tự tính thử vài dải IP để quen với cách chia subnet | 03/08/2026 | 03/08/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html> |
| 3 | - Lên văn phòng, nói chuyện với các bạn thực tập sinh xem mỗi người đang học tới đâu <br> - Hỏi lại chỗ còn rối từ hôm thứ 2, chủ yếu là cách chia dải IP cho subnet <br> - Đọc tài liệu VPC được chia sẻ trong nhóm, ghi lại vài câu hỏi để tự tìm tiếp | 04/08/2026 | 04/08/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html> |
| 4 | - Đọc về VPC, public subnet, private subnet và route table <br> - Ghi chú lại một điểm dễ nhầm: mỗi subnet chỉ nằm trong một Availability Zone | 05/08/2026 | 05/08/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html> |
| 5 | - Đọc về Internet Gateway và NAT Gateway, cố trả lời câu hỏi: vì sao máy trong private subnet vẫn ra Internet được còn bên ngoài thì không gọi vào được | 06/08/2026 | 06/08/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html> |
| 6 | - Đọc về Security Group và Network ACL <br> - Phác thảo một sơ đồ VPC có một public subnet và một private subnet rồi so lại với hình trong tài liệu | 07/08/2026 | 07/08/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html> |

### Kết quả đạt được trong tuần 6:

* Nắm được ý chính: VPC là mạng riêng của mình trên AWS, và một subnet được gọi là public khi route table của nó có đường ra Internet Gateway.
* Cách đọc CIDR rõ hơn sau buổi trao đổi ở văn phòng; trước đó mình chủ yếu nhớ công thức chứ chưa hiểu.
* Biết NAT Gateway dùng để máy trong private subnet đi ra ngoài, nhưng chưa nắm chi phí của nó và khi nào nên dùng VPC endpoint thay thế.
* VPC là phần mình thấy khó nhất từ đầu thực tập. Route table, Security Group và Network ACL cùng tác động lên một kết nối, nên khi gặp tình huống cụ thể mình vẫn chưa tự lần ra được kết nối bị chặn ở đâu. Mình đánh dấu phần này để quay lại khi làm dự án.
