---
title: "Cost and Cleanup"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 5.2.7. </b> "
---

## Cost Estimate



With the replayer running every 15 minutes (about 1,900 orders and 9,000 events a day), I estimate **about USD 3–5 per month**. DynamoDB writes are the largest item, because every event writes a status item and a history item in one transaction.

| Service | What drives the cost | Note |
|---|---|---|
| DynamoDB (on-demand) | writes per event, plus queries from the dashboard | largest item |
| Lambda (arm64) | API, processor, and replayer invocations | mostly within the free tier |
| API Gateway (HTTP API) | webhook and dashboard requests | |
| SQS FIFO | messages and retries | |
| S3 | event lake, dataset, website | small amounts of data |
| Athena | bytes scanned | capped at 1 GB per query, and most queries are served from cache |
| CloudFront, Cognito, CloudWatch, SNS | traffic, users, logs, alarms, emails | low use |

### Measured cost from Cost Explorer

![Cost Explorer from 16 to 26 November 2026, grouped by service, usage charges only and Bedrock services excluded: total 3.90 USD, 0.35 USD per day on average; Glue 1.52, Cost Explorer 1.45, S3 0.47, DynamoDB 0.31, API Gateway 0.14 USD; the other services are close to zero](../../../images/5-Workshop/5.2-OnTimeRadar/cost-explorer.jpg)

*Cost Explorer, 16–26 November 2026, usage charges before credits. The Bedrock services belong to my thesis and are excluded. The account ID is hidden.*

How to read it:

- The account runs both projects, so **3.90 USD over 11 days** covers Job Market and OnTime Radar together.
- **Glue (1.52 USD)** is all Job Market.
- **S3 (0.47), DynamoDB (0.31), and API Gateway (0.14 USD)** are the main OnTime Radar items. S3 and DynamoDB are shared with Job Market, so they cannot be split yet. Counting all of them against OnTime Radar gives an upper bound of about 0.92 USD for 11 days, or **about 2.5 USD per month**, below the first estimate of 3–5 USD.
- Lambda, SQS, CloudFront, Cognito, SNS, and CloudWatch all show 0.00 USD for this period.
- **Cost Explorer (1.45 USD)** is not a running cost. It is the charge for Cost Explorer API calls (0.01 USD each), which rose from 24 November, most likely from running the cost-measurement script. Lesson: automating cost measurement costs money too.

### Measured Again After 20 Days

On 6 December I pulled Cost Explorer again for 16 November – 5 December, 20 days before credits. The account is shared with other projects, so I give two bounds:

- **Lower bound, about 0.84 USD:** only the services that OnTime Radar alone uses: DynamoDB 0.57, API Gateway 0.25, and Athena 0.02 USD.
- **Upper bound, about 1.73 USD:** adding all of S3 (0.89 USD), even though part of it belongs to other projects.

Per month that is **about 1.25–2.59 USD**. Over the same 20 days the API received 210,224 requests, so 1,000 requests cost about 0.004–0.008 USD. Lambda, SQS, SNS, and Cognito are still at zero thanks to the free tier.

### Saved Pricing Calculator estimate

The [AWS Pricing Calculator estimate](https://calculator.aws/#/estimate?id=65af9ad3652b18af07f6f560e59e2e7ff85779cd) (Singapore, made on 27 November 2026) gives **about 3.04 USD per month**. The calculator does not subtract the free tier, so this is a list-price ceiling:

| Service | Input | USD per month |
|---|---|---:|
| DynamoDB (on-demand) | 0.54 million transactional writes (2 items per event), 0.6 million reads, 1 GB (the table holds about 44 MB) | 1.09 |
| S3 Standard | 1 GB, 100,000 PUT, 20,000 GET | 0.53 |
| Lambda (Arm) | 600,000 requests, 200 ms, 256 MB | 0.52 |
| SQS FIFO | 0.9 million requests | 0.45 |
| API Gateway (HTTP API) | 0.3 million requests | 0.38 |
| Athena | 5 queries a day, 0.1 GB each | 0.07 |

The 20-day measurement (about 1.25–2.59 USD per month) is below this estimate, so I keep 3.04 USD as a safe ceiling. Lambda and SQS show a cost here but 0.00 USD in Cost Explorer because the free tier covers them.

## How the Design Keeps Cost Down

- **No servers and no VPC:** Lambda and managed services only, so there is no NAT gateway, which would cost more than the whole application.
- **arm64 (Graviton) Lambdas:** about 20% cheaper than x86 for the same running time.
- **DynamoDB on-demand:** pay per request, with nothing to pay while the system is idle.
- **Athena limits:** a 1 GB cap per query, partition projection so only the requested days are scanned, and a two-layer cache that served 79% of report queries without a scan.
- **Throttling** at API Gateway, so a flood of requests is rejected before it runs Lambda.
- **30-day log retention** instead of keeping logs forever.

## Cleanup

Writing deletion steps is easy, but I wanted to be sure the template really deletes cleanly. So this part has two halves: a rehearsal on a temporary stack, and deleting the real system after grading. The full command list is in `docs/cleanup.md` in the repository.

### Part A - Rehearsal on a Temporary Stack (2 December 2026)

I built a stack named `shipment-sla-test` from the exact `template.yaml` of the real system, but in `us-east-1`. I did not use the same region because it would clash with the running system: the Glue database name, the Scheduler schedule name, and the metric names are fixed, and the Lambda concurrency limit is counted per region.

The stack was ready after 4 minutes 57 seconds, with 39 resources. I sent 3 webhooks, one of them a duplicate, and the table held exactly 3 items, then uploaded the website so both buckets had files, just like the real system. Then I tried to delete it with termination protection still on, and CloudFormation refused, as expected:

![aws cloudformation delete-stack on the shipment-sla-test stack is refused with a ValidationError because TerminationProtection is enabled, exit code 254, and the stack stays CREATE_COMPLETE](../../../images/5-Workshop/5.2-OnTimeRadar/cleanup-blocked.png)

*The delete is blocked while termination protection is on.*

Next I deleted in the right order: wait for the queue to reach 0, empty both buckets, turn the protection off, then delete the stack. The deletion took 3 minutes 55 seconds. Finally I counted 16 resource types in `us-east-1` and the global ones, and all of them were 0. The real system passed 11 of 11 daily-check lines both before and after the rehearsal.

![Check after deletion: CloudFormation, Lambda, DynamoDB, SQS, S3, CloudWatch Logs, CloudWatch Alarm, API Gateway, Cognito, Glue, Athena, SNS, Scheduler, CloudFront, IAM role and IAM policy all at 0; the real system's daily check then passed 11 of 11](../../../images/5-Workshop/5.2-OnTimeRadar/cleanup-remaining.png)

*Nothing from the temporary stack is left. The only remainder is the DynamoDB backup that PITR creates automatically when a table is deleted.*

### Part B - Deleting the Real System (After Grading)

I will do this only after the project has been graded, in the order tested in part A:

1. Stop the replay: set `ReplayState` to `DISABLED` and deploy, then wait for the queue to reach 0. Otherwise new files land in a bucket that was just emptied.
2. Save the evidence to keep: the daily-check files, screenshots, and Cost Explorer exports.
3. Empty the two buckets, because CloudFormation cannot delete a bucket that still holds files:

   ```powershell
   aws s3 rm "s3://<DataBucketName>" --recursive
   aws s3 rm "s3://<WebBucketName>" --recursive
   ```

4. Turn off termination protection, then delete the stack:

   ```powershell
   aws cloudformation update-termination-protection --no-enable-termination-protection --stack-name shipment-sla --region ap-southeast-1
   sam delete --stack-name shipment-sla --region ap-southeast-1
   ```

5. Delete the deployment stack `github-oidc-deploy`. It must go after the application stack, because the roles are still attached to the boundary it contains:

   ```powershell
   aws cloudformation delete-stack --stack-name github-oidc-deploy --region ap-southeast-1
   ```

6. In GitHub, remove the `AWS_DEPLOY_ROLE_ARN` secret and the `production` environment, then check the bill a day later.

This account also holds resources from other projects, so I leave the `Logistics-*` and `CDKToolkit` stacks, the "Job Market Radar" CloudFront distribution, and the `job-market-radar-*` schedules alone.
