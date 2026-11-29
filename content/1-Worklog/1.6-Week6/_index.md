---
title: "Week 6 Worklog"
date: 2026-08-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Refresh basic networking (IP, CIDR, subnets), since the VPC material builds on it.
* Read about Amazon VPC to see what a network on AWS is made of and how the pieces connect.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Went back over IPv4 addresses, CIDR notation (/16, /24), subnets, ports, and DNS <br> - Worked out a few IP ranges by hand to get used to splitting subnets | 03/08/2026 | 03/08/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html> |
| Tue | - Went to the office and caught up with the other interns on where everyone was <br> - Asked about what still confused me from Monday, mostly how to divide an IP range into subnets <br> - Read the VPC material shared in the group and wrote down questions to look into later | 04/08/2026 | 04/08/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html> |
| Wed | - Read about VPCs, public and private subnets, and route tables <br> - Noted something easy to get wrong: a subnet lives in exactly one Availability Zone | 05/08/2026 | 05/08/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html> |
| Thu | - Read about Internet Gateway and NAT Gateway, trying to answer one question: why can a server in a private subnet reach the internet while nothing outside can reach it | 06/08/2026 | 06/08/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html> |
| Fri | - Read about Security Groups and Network ACLs <br> - Sketched a VPC with one public and one private subnet, then compared it with the diagrams in the docs | 07/08/2026 | 07/08/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html> |

### Week 6 Achievements:

* Got the main idea: a VPC is my own private network on AWS, and a subnet counts as public when its route table has a path to an Internet Gateway.
* CIDR made more sense after the discussion at the office; before that I had mostly memorised the formula.
* I know a NAT Gateway lets private servers go out to the internet, but I have not yet worked out what it costs or when a VPC endpoint would be the better choice.
* VPC was the hardest topic so far. Route tables, Security Groups, and Network ACLs all affect the same connection, so with a concrete case I still cannot trace where traffic is being blocked. I have marked this to revisit during the project phase.
