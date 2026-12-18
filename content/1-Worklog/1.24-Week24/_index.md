---
title: "Week 24 Worklog"
date: 2026-12-13
weight: 24
chapter: false
pre: " <b> 1.24. </b> "
---

### Week 24 Objectives:

* Watch both systems after the report was submitted.
* Relearn the Amazon VPC topics left open in Week 6: NAT gateways, VPC endpoints, security groups, and network ACLs.
* Start on AWS KMS, which I rated myself as not yet confident in.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Checked both systems: Job Market's nightly runs still succeed and the six alarms are OK; OnTime Radar's `LateDeliveryAlarm` still flips back and forth, as recorded in its limitations <br> - Reread the CloudWatch alarm documentation to see how the period and number of datapoints affect flipping | 07/12/2026 | 07/12/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://github.com/Viluoicode/ontime-radar> <br> <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| Tue | - Relearned NAT gateways: why a private subnet needs NAT to reach the internet, and that NAT is billed per hour plus per GB <br> - Read about gateway endpoints for S3 and DynamoDB: no charge, and traffic does not go through NAT. Week 6 noted this as something I had not understood | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html> <br> <https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html> |
| Wed | - Compared security groups (stateful, attached to an ENI) with network ACLs (stateless, attached to a subnet, with deny rules) <br> - Read about VPC Flow Logs and when to turn them on to investigate connections | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html> <br> <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html> <br> <https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html> |
| Thu | - Started on AWS KMS: AWS managed and customer managed keys, key policies, and envelope encryption (a data key encrypts the data; KMS keeps only the main key) | 10/12/2026 | 10/12/2026 | <https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html> |
| Fri | - Compared SSE-S3, SSE-KMS, and customer-provided keys on S3; checked Job Market's Terraform, whose buckets use SSE-S3 (AES256) <br> - Read about key rotation and the monthly cost of a KMS key | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html> <br> <https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html> <br> <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> |

### Week 24 Achievements:

* I can explain why OnTime Radar avoids a VPC: no NAT gateway means no hourly NAT charge. If a Lambda ever has to go into a VPC, I would add gateway endpoints for S3 and DynamoDB first.
* I can tell security groups and network ACLs apart, which I used to mix up.
* I understand envelope encryption well enough to read a configuration. For public data such as job postings, SSE-S3 is enough; SSE-KMS is worth it when I need to control who can decrypt and log every use of the key.
