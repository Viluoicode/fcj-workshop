---
title: "Week 18 Worklog"
date: 2026-11-01
weight: 18
chapter: false
pre: " <b> 1.18. </b> "
---

### Week 18 Objectives:

* Go back over monitoring, the dashboard reader, and the security boundaries of Job Market.
* Attend Community Day on 31 October.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Went over the health monitor Lambda and how it compares identities across the pipeline run, the Silver state, and the ingestion manifest | 26/10/2026 | 26/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |
| Tue | - Went over the CloudWatch metrics (Healthy, SourceSuccessRatio), alarms, and SNS notifications | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |
| Wed | - Went over the dashboard reader role and what it may read: published Gold, metadata, Athena, the Catalog, query results, and the pipeline lock | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> |
| Thu | - Went over the dashboard checks before and after reading from Athena: a stale publication, a run still in progress, or one that just changed | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> |
| Fri | - Looked over the Community Day agenda for the next day <br> - Refreshed SQS (visibility timeout, DLQ, long polling) to keep up with the asynchronous processing session | 30/10/2026 | 30/10/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html> ||
| Sat | - Attended First Cloud AI Journey: Community Day at Bitexco Financial Tower. Six sessions: an AWS learning path, building software with AI, a serverless game made by an intern, Lambda Web Adapter, asynchronous processing with SQS, and contributing to AWS CDK | 31/10/2026 | 31/10/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html> |

### Week 18 Achievements:

* A clearer picture of how the health monitor and the dashboard reader notice stale or inconsistent data.
* The SQS session at Community Day gave me three things to check in my projects: the visibility timeout must be longer than processing time, there must be a DLQ, and consumers must cope with the same message arriving twice.
* The 863,000-request story from the serverless game session made me pay more attention to the cost of using a service for the wrong job.
