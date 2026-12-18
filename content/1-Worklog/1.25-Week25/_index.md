---
title: "Week 25 Worklog"
date: 2026-12-18
weight: 25
chapter: false
pre: " <b> 1.25. </b> "
---

### Week 25 Objectives:

* Learn where secrets belong, for OnTime Radar's future per-carrier secrets.
* Find a fix for the flipping alarm and prepare the upgrade of the AWS SDK for .NET to v4.
* Revisit the container topics left open in Week 12, and answer questions about both projects on my own.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Compared Secrets Manager and SSM Parameter Store: automatic rotation, price, and limits. For OnTime Radar's webhook secret, a SecureString parameter is enough; Secrets Manager fits when automatic rotation is needed | 14/12/2026 | 14/12/2026 | <https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html> <br> <https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html> |
| Tue | - Looked for ways to stop `LateDeliveryAlarm` flipping: a 1-hour period, more datapoints above the threshold, or email only on entering ALARM. I wrote the options down and did not change the running system | 15/12/2026 | 15/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> <br> <https://github.com/Viluoicode/ontime-radar> |
| Wed | - Read the migration guide for the AWS SDK for .NET v4 and listed what OnTime Radar will have to change, including the removed `MetricDatum.TimestampUtc` | 16/12/2026 | 16/12/2026 | <https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/net-dg-v4.html> <br> <https://github.com/Viluoicode/ontime-radar> |
| Thu | - Revisited ECS and Fargate from Week 12: task definitions, services, and when to pick Fargate over Lambda (jobs longer than 15 minutes, or a custom container) | 17/12/2026 | 17/12/2026 | <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html> |
| Fri | - Reviewed both projects against the five Well-Architected pillars and answered common questions on my own: why SQS FIFO, why Iceberg for Gold, where the marker lives, why the alarm flips <br> - Reread the Clean Up guides of both projects to prepare for deleting the infrastructure after grading | 18/12/2026 | 18/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> <br> <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://github.com/Viluoicode/ontime-radar> |

### Week 25 Achievements:

* I know where a secret should live in each case, enough to continue with per-carrier secrets.
* There is a plan for the flipping alarm and a list of changes for the SDK v4 upgrade, to do once the work has been graded.
* The Job Market pipeline still runs well: 94 of 94 scheduled runs succeeded up to 17 December (UTC dates).
* I can now answer questions about containers and both projects without looking at the documents.
