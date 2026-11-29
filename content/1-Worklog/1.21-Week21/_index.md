---
title: "Week 21 Worklog"
date: 2026-11-22
weight: 21
chapter: false
pre: " <b> 1.21. </b> "
---

### Week 21 Objectives:

* Start Project 2, OnTime Radar (Shipment SLA Service): a serverless backend that takes shipment updates from carriers and warns when an order is likely to arrive late.
* Fix the weaker parts of Job Market before writing the workshop.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - OnTime Radar: built the first end-to-end flow. Webhooks come into API Gateway, go through an SQS FIFO queue so events for the same shipment stay in order, then the state is saved in DynamoDB and the raw event in S3 <br> - Added Cognito login and an SLA report that runs on Athena <br> - Reorganised the report's worklog into two phases | 16/11/2026 | 16/11/2026 | <https://github.com/Viluoicode/ontime-radar> <br> <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html> |
| Tue | - Looked at the new stack in the CloudFormation console, fixed the IAM permissions of the deploy user, and checked Billing to see what it was costing <br> - Looked at a few UI examples for dashboard ideas <br> - Signed up for AWS Student Community Day Vietnam 2026 | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> <br> <https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html> |
| Wed | - Thesis project `kfc-force-agent` (separate from the Workshop): opened issue #12 and a pull request adding an agent that understands Vietnamese, built on Amazon Bedrock AgentCore and DynamoDB | 18/11/2026 | 18/11/2026 | <https://github.com/HuynhHao080/kfc-force-agent> <br> <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html> |
| Thu | - OnTime Radar: made the dashboard page and hosted it on S3 + CloudFront <br> - Changed the late-delivery alert so it only fires when the late rate stays high for 2 of 3 periods, to cut false alarms <br> - Redrew the architecture diagram to match what was actually deployed | 19/11/2026 | 19/11/2026 | <https://github.com/Viluoicode/ontime-radar> <br> <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html> |
| Fri | - OnTime Radar: moved deployment to GitHub Actions with OIDC and a manual approval step; limited the request rate on the API and added a permissions boundary to the roles <br> - Job Market: grouped job postings into 15 role families and reworked which copy is kept when duplicates are removed | 20/11/2026 | 20/11/2026 | <https://github.com/Viluoicode/ontime-radar> <br> <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services> |
| Sat | - Job Market: moved Terraform state to S3, added a Lambda that clears stuck locks, added Checkov to CI and fixed what it flagged <br> - Found that the Mistral AI job board had moved from Lever to Ashby and updated the source | 21/11/2026 | 21/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://developer.hashicorp.com/terraform/language/backend/s3> |
| Sun | - Job Market: called the board APIs in parallel to speed things up, tried writing the Gold tables as Apache Iceberg, and rewrote the README | 22/11/2026 | 22/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html> |

### Week 21 Achievements:

* OnTime Radar runs end to end on AWS: it receives webhooks, processes them in order, and has a dashboard with login and alarms. I have not measured the real cost yet.
* Job Market no longer needs a manual lock cleanup when a run stops halfway.
* The Mistral AI source had been returning 404 since 6 November without me noticing. The lesson: I need some way to be told when a source suddenly returns no jobs.
* This was my first time connecting GitHub Actions to AWS through OIDC. I get the idea of not storing access keys, but I had to go back to the docs several times before the trust policy was right.
