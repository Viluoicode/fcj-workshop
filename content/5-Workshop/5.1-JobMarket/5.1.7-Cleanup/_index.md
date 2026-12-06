---
title: "Cost, Cleanup, and Reflection"
date: 2026-11-12
weight: 7
chapter: false
pre: " <b> 5.1.7. </b> "
---

On this page I sum up the real cost of the pipeline, how to clean up at the end, and what I took away from the project. The cost was measured twice, and the second measurement came out higher than I expected; I explain why right below.

## Cost Controls

The project uses daily batch processing, serverless query, small Glue worker settings, stage timeouts, retention rules, Athena scan limits, and a monthly budget alert.

### Measured Cost

`scripts/run_metrics.py` measured two sets of runs and compared them with Cost Explorer: the 7 scheduled runs of 14–20 November, with the crawler, and the 5 scheduled runs of 26–30 November, without it. These are list prices before credits, as the median per run:

| Item | 14–20 Nov (with crawler) | 26–30 Nov (no crawler) |
|---|---:|---:|
| Glue jobs (3 jobs) | 517 DPU-seconds, USD 0.064 | 684 DPU-seconds, USD 0.084 |
| Glue crawler | USD 0.049 | 0 |
| **Glue total** | **about USD 0.11** | **about USD 0.084** |
| Glue jobs in Cost Explorer | USD 0.0635 | USD 0.0843 |
| Lambda, Step Functions, EventBridge, 6 alarms | within the free tier | within the free tier |
| S3, DynamoDB | a few cents per day | a few cents per day |

With one run per day, Glue went from about 3.4 down to about **USD 2.5 per month**. Before measuring again I had estimated about USD 2, which turned out too low. Removing the crawler saved what I expected, but the Silver-to-Gold job became more expensive: from 207 to 408 DPU-seconds per run, over the period in which it moved to Iceberg and gained three tables. The ingestion and Silver jobs barely changed. The second set covers 5 runs, and the run of 26 November came before the new tables.

The saved [AWS Pricing Calculator estimate](https://calculator.aws/#/estimate?id=68dbe46c901beacca1aad5dc31709c348e7c48c5) (Singapore, made on 27 November 2026) uses the 14–20 November figures for Glue and gives **about 2.41 USD per month**:

| Service | Input | USD per month |
|---|---|---:|
| AWS Glue | Spark job, 2 DPU, 129 minutes per month (about 517 DPU-seconds × 30 runs) | 1.89 |
| Amazon S3 | 18 GB Standard (the real size of the lake bucket on 26/11/2026), 10,000 PUT, 50,000 GET | 0.52 |

Lambda, Step Functions, EventBridge, the lock table and the alarms stay within the free tier, so they are left out of the estimate.

With the 684 DPU-seconds measured in late November, the Glue part becomes about 2.51 USD and the total about **3.03 USD per month**.

Budget alerts notify; they do not stop spending.

## Storage Retention

| Data | Default retention |
|---|---:|
| Bronze and ingestion manifests | 30 days |
| Quality results | 90 days |
| Athena query results | 7 days |
| Glue temporary data | 7 days |
| Silver, Gold, and state | No automatic expiration |

Versioned noncurrent objects can remain billable after current-object expiration.

## Safe Cleanup

The steps below follow the runbook in the repository. The pipeline is in use, so the deletion is for the end of the project.

**Step 1 - Stop the schedule and confirm nothing is running.** Check the account first, disable the schedule, then make sure no execution is RUNNING and the lock table is empty. If a lock remains, follow the recovery runbook. Set `$arn`, `$lock`, and `$lake` as in 5.1.4 and 5.1.5.

```powershell
aws sts get-caller-identity
aws events disable-rule --name jobmarket-aws-pipeline-schedule --region ap-southeast-1
aws stepfunctions list-executions --state-machine-arn $arn --status-filter RUNNING --region ap-southeast-1
aws dynamodb scan --table-name $lock --query Count --region ap-southeast-1
```

**Step 2 - Save the evidence you need to keep.**

```powershell
aws s3 sync "s3://$lake/state" ./backup/state
aws s3 sync "s3://$lake/control" ./backup/control
```

**Step 3 - Delete the infrastructure.** Buckets that still hold data are protected. Only when the data is no longer needed, set `enable_schedule = false` and `allow_bucket_force_destroy = true` in `terraform.tfvars`. The first two commands apply that change; the last two delete. Read each plan before applying it.

```powershell
terraform -chdir=infra plan -out=flag.tfplan
terraform -chdir=infra apply flag.tfplan
terraform -chdir=infra plan -destroy -out=cleanup.tfplan
terraform -chdir=infra apply cleanup.tfplan
```

**Step 4 - Check that nothing is left.** The Terraform state bucket and Glue's shared log groups are outside the destroy, so delete them separately if they are no longer used. Review the SNS subscriptions and scheduled rules as well.

```powershell
terraform -chdir=infra state list
aws cloudwatch describe-alarms --alarm-name-prefix jobmarket --query "MetricAlarms[].AlarmName" --region ap-southeast-1
aws s3 ls
```

Destroying the stack can remove retained data. Cleanup must never be performed without reviewing exact targets and required evidence.

## Known Limitations

- Arbeitnow pagination is capped at two pages.
- Gold publication is not atomic across the six tables.
- Role classification uses title rules and can overlap.
- Missing remote metadata does not prove that a posting is onsite.
- The configured sources do not represent the complete labor market.
- The local dashboard is not a public multi-user application.
- Historical results are not proof of current pipeline health.

## Personal Reflection

The project helped me connect individual AWS services into an operational data system. The most important learning was that successful data processing is not enough: the system must preserve observation identity, distinguish source failure from business change, enforce quality before publication, restrict permissions, expose health signals, and give consumers a way to reject stale results.

AI support accelerated research, implementation, review, and documentation, but it also made validation more important. I needed to inspect proposed code, compare it with AWS service behavior, run tests, review permissions, and verify results instead of accepting generated output without evidence.

