---
title: "Week 9 Worklog"
date: 2026-08-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Learn how to watch a system on AWS: metrics, logs, and a record of who did what.
* Learn how to keep costs under control so the bill holds no surprises.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Read about metrics, logs, events, dashboards, and alarms <br> - Separated two ideas: monitoring and auditing | 24/08/2026 | 24/08/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-caf-operations-perspective/observability.html> |
| Tue | - Read about CloudWatch metrics, namespaces, dimensions, dashboards, and the built-in EC2 metrics | 25/08/2026 | 25/08/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |
| Wed | - Read about CloudWatch Logs and alarms, looked at log groups and how an alarm sends a notification when a threshold is crossed | 26/08/2026 | 26/08/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| Thu | - Read about AWS CloudTrail: event history, management events, and how each API call gets recorded | 27/08/2026 | 27/08/2026 | <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html> |
| Fri | - Read about AWS Budgets, Cost Explorer, resource tags, and finding forgotten resources | 28/08/2026 | 28/08/2026 | <https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html> |

### Week 9 Achievements:

* An easy way to tell them apart: CloudWatch answers "how is the system doing", CloudTrail answers "who did what, and when".
* I understand how an alarm changes state when a metric crosses a threshold. Namespaces and dimensions still feel a bit abstract.
* Tagging and a Budget are worth setting up on day one, especially for a project on a personal account.
