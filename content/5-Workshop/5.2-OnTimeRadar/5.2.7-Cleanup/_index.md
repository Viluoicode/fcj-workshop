---
title: "Cost and Cleanup"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 5.2.7. </b> "
---

# Cost and Cleanup

## Cost Estimate

{{% notice warning %}}
The estimate below was made before deployment. Measured figures from Cost Explorer are in the next section. The saved Pricing Calculator estimate is at the end of that section.
{{% /notice %}}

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

The estimate sits between the measured upper bound (about 2.5 USD per month) and the first guess of 3–5 USD. Lambda and SQS show a cost here but 0.00 USD in Cost Explorer because the free tier covers them.

## How the Design Keeps Cost Down

- **No servers and no VPC:** Lambda and managed services only, so there is no NAT gateway, which would cost more than the whole application.
- **arm64 (Graviton) Lambdas:** about 20% cheaper than x86 for the same running time.
- **DynamoDB on-demand:** pay per request, with nothing to pay while the system is idle.
- **Athena limits:** a 1 GB cap per query, partition projection so only the requested days are scanned, and a two-layer cache that served 79% of report queries without a scan.
- **Throttling** at API Gateway, so a flood of requests is rejected before it runs Lambda.
- **14-day log retention** instead of keeping logs forever.

## Cleanup

Delete the resources only after the project has been graded. Follow this order:

1. Stop the replay: set `ReplayState` to `DISABLED` and deploy, or disable the schedule in EventBridge Scheduler.
2. Save any evidence you need: the daily-check files, screenshots, and Cost Explorer exports.
3. Empty the two buckets. CloudFormation cannot delete a bucket that still contains objects.

   ```powershell
   aws s3 rm "s3://<DataBucketName>" --recursive
   aws s3 rm "s3://<web bucket>" --recursive
   ```

4. Delete the application stack:

   ```powershell
   sam delete --stack-name shipment-sla
   ```

   This removes the API, Lambdas, queues, table, Cognito user pool, CloudFront distribution, alarms, Glue table, and Athena workgroup.
5. Delete the deployment stack `github-oidc-deploy` (the OIDC provider, the deploy role, and the boundary):

   ```powershell
   aws cloudformation delete-stack --stack-name github-oidc-deploy --region ap-southeast-1
   ```

6. In GitHub, remove the `AWS_DEPLOY_ROLE_ARN` secret and the `production` environment.
7. Check that nothing is left: in the console, look at CloudFormation, S3, CloudFront, and CloudWatch log groups in `ap-southeast-1`. Then check the bill a day later.
