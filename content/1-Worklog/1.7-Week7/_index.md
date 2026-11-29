---
title: "Week 7 Worklog"
date: 2026-08-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Know when a relational database fits and when NoSQL fits better.
* Learn the basics of Amazon RDS and Amazon DynamoDB.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Went to the office and talked through with the other interns <br> - Read an introduction to relational and NoSQL databases <br> - Looked at a diagram of an application reaching a database through a VPC, DB subnet group, Security Group, and endpoint <br> - Wrote down questions for the coming days | 10/08/2026 | 10/08/2026 | <https://aws.amazon.com/what-is/database/> |
| Tue | - Refreshed database basics: tables, primary keys, relationships, indexes, and simple SQL | 11/08/2026 | 11/08/2026 | <https://aws.amazon.com/what-is/database/> |
| Wed | - Read about Amazon RDS: database engines, DB instances, backups, snapshots, Multi-AZ, and Read Replicas | 12/08/2026 | 12/08/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html> |
| Thu | - Read how an application connects safely to RDS: database in a private subnet, port opened through a Security Group, and credentials kept out of the code | 13/08/2026 | 13/08/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html> |
| Fri | - Read about DynamoDB: tables, items, partition keys, sort keys <br> - Made my own comparison table of DynamoDB and RDS | 14/08/2026 | 14/08/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html> |

### Week 7 Achievements:

* SQL was familiar, so RDS went quickly. DynamoDB needs a different mindset: the table is designed around how it will be queried, not around relationships.
* Remembered the split: Multi-AZ is for surviving a failure, Read Replicas are for spreading read traffic.
* Connecting to RDS in a private subnet depends on last week's VPC topic, which I am still shaky on, so Thursday was slow going.
* I get the idea behind choosing a good partition key but have not tried designing a real table yet.
