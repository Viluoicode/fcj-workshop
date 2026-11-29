---
title: "Week 8 Worklog"
date: 2026-08-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Learn what serverless means and how AWS Lambda works.
* Create a simple Lambda myself to see it run.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Read about serverless and compared Lambda with an EC2 instance that runs all day | 17/08/2026 | 17/08/2026 | <https://aws.amazon.com/serverless/> |
| Tue | - Went to the office and talked with the other interns about how serverless differs from a traditional server <br> - Read the Lambda introduction and the idea of event-driven design <br> - Looked at a simple flow: API Gateway or S3 calls Lambda, and the logs go to CloudWatch | 18/08/2026 | 18/08/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/welcome.html> |
| Wed | - Read more closely about function settings: runtime, handler, execution role, memory, timeout, environment variables | 19/08/2026 | 19/08/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/welcome.html> |
| Thu | - Read about the services that can trigger Lambda, such as S3, EventBridge, and API Gateway | 20/08/2026 | 20/08/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/lambda-services.html> |
| Fri | - Created a simple Lambda in the console and ran it with a sample event <br> - Opened its logs in CloudWatch and read how Lambda is billed | 21/08/2026 | 21/08/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html> |

### Week 8 Achievements:

* The biggest difference is clear: Lambda only runs, and only costs money, when an event arrives, while EC2 keeps running even when nobody uses it.
* Created and ran a function and found its logs in CloudWatch.
* The execution role is where I got confused: the function's permissions come from the role attached to it, not from the user logged in to the console.
* Cold starts and how to tune memory and timeout are still unclear to me; I expect to meet them again in the project.
