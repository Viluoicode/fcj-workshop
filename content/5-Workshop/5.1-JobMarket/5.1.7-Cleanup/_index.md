---
title: "Cost, Cleanup, and Reflection"
date: 2026-11-12
weight: 7
chapter: false
pre: " <b> 5.1.7. </b> "
---

# Cost, Cleanup, Limitations, and Reflection

## Cost Controls

The project uses daily batch processing, serverless query, small Glue worker settings, stage timeouts, retention rules, Athena scan limits, and a monthly budget alert.

### Measured Cost

`scripts/run_metrics.py` measured the 7 scheduled runs of 14–20 November 2026 and compared them with Cost Explorer. These are list prices before credits:

| Item | Per run (median) |
|---|---:|
| Glue jobs (3 jobs, 517 DPU-seconds) | USD 0.064 (Cost Explorer: USD 0.0635) |
| Glue crawler | USD 0.049 |
| **Glue total** | **about USD 0.11** |
| Lambda, Step Functions, EventBridge, 6 alarms | within the free tier |
| S3, DynamoDB | a few cents per day |

With one run per day, that is about **USD 3.4 per month** for Glue. These runs were measured before parallel fetching and Iceberg were added. That change removed the crawler, which was about 44% of the Glue cost per run, so the current cost should be closer to USD 2 per month. This lower figure is an estimate until a full week is measured again.

The saved [AWS Pricing Calculator estimate](https://calculator.aws/#/estimate?id=68dbe46c901beacca1aad5dc31709c348e7c48c5) (Singapore, made on 27 November 2026) uses these figures and gives **about 2.41 USD per month**:

| Service | Input | USD per month |
|---|---|---:|
| AWS Glue | Spark job, 2 DPU, 129 minutes per month (about 517 DPU-seconds × 30 runs) | 1.89 |
| Amazon S3 | 18 GB Standard (the real size of the lake bucket on 26/11/2026), 10,000 PUT, 50,000 GET | 0.52 |

Lambda, Step Functions, EventBridge, the lock table and the alarms stay within the free tier, so they are left out of the estimate.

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

1. Disable the EventBridge pipeline schedule.
2. Confirm that no Step Functions execution, Glue job, or crawler is running.
3. Confirm the DynamoDB lock state and follow the recovery runbook if a run was interrupted.
4. Export any evidence that must be retained.
5. Review `terraform plan -destroy`.
6. Use the explicit bucket cleanup option only after confirming that retained project data may be deleted.
7. Run `terraform destroy`.
8. Verify that subscriptions, alarms, log groups, buckets, and scheduled rules are removed as intended.

Destroying the stack can remove retained data. Cleanup must never be performed without reviewing exact targets and required evidence.

## Known Limitations

- Arbeitnow pagination is capped at two pages.
- Gold publication is not atomic across all three marts.
- Role classification uses title rules and can overlap.
- Missing remote metadata does not prove that a posting is onsite.
- The configured sources do not represent the complete labor market.
- The local dashboard is not a public multi-user application.
- Historical results are not proof of current pipeline health.

## Personal Reflection

The project helped me connect individual AWS services into an operational data system. The most important learning was that successful data processing is not enough: the system must preserve observation identity, distinguish source failure from business change, enforce quality before publication, restrict permissions, expose health signals, and give consumers a way to reject stale results.

AI support accelerated research, implementation, review, and documentation, but it also made validation more important. I needed to inspect proposed code, compare it with AWS service behavior, run tests, review permissions, and verify results instead of accepting generated output without evidence.

