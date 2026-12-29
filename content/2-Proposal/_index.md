---
title: "Proposal"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## 1. Summary

Job Market AWS Pipeline is a data pipeline that runs every night on AWS. It pulls job postings from the public APIs of several hiring platforms, keeps the raw copy, cleans and de-duplicates the data, and produces analysis tables that answer questions such as which roles are in demand, which companies hire the most, and how many postings allow remote work.

I came up with the idea and built a first prototype on my own in late June 2026, before the internship. The pipeline has been running on AWS on a nightly schedule since 15 September 2026. In the project phase of the internship (from Week 13), I used what I learned in the twelve theory weeks to redefine the scope, redesign the architecture, tighten security, and add data quality checks, monitoring, and tests.

## 2. Problem

The easiest way to see what the market is hiring for is a script that downloads postings. But a script that finishes without errors does not tell you much:

| Difficulty | What goes wrong if it is ignored |
|---|---|
| Each platform (Greenhouse, Lever, Ashby, Arbeitnow) returns data in its own shape | sources cannot be combined or compared |
| A source can fail, move, or return nothing | the count drops and nobody knows whether the market or the source changed |
| The same posting shows up several times, or is removed and re-posted | numbers are double-counted |
| Unchecked data gets used | reports are wrong and nobody notices |
| Running it on a personal laptop | runs get forgotten, or two runs overwrite each other |

## 3. Objectives and success criteria

### Objectives

1. Collect postings every day from a configured list of boards, without depending on a personal machine.
2. Keep the raw copy of every collection so any record can be traced back to its source.
3. Normalise everything into one structure, remove duplicates, and track each posting's lifecycle (first seen, last seen, open or closed).
4. Publish data only after it passes quality checks.
5. Build analysis tables that can be queried in SQL by role, company, location, and work mode.
6. Never let two runs write at the same time, and release the lock automatically when a run stops halfway.
7. Tell me when the pipeline fails or the data goes stale, without anyone watching a screen.
8. Write all infrastructure in Terraform so it can be rebuilt and torn down.

### Success criteria

| Criterion | How it is checked |
|---|---|
| The pipeline runs reliably on schedule | Step Functions history: successful runs out of total runs |
| Unchecked data is never published | The "latest" pointer only moves when Glue Data Quality passes; there is a test for the failing case |
| A broken source is noticed | Source success-rate metric and an alarm through SNS |
| Two runs never overwrite each other | DynamoDB lock; a Lambda clears stuck locks |
| Permissions are minimal | One role per job; checked with IAM Access Analyzer and Checkov in CI |
| Cost is low and measured | Cost per run compared with Cost Explorer |

## 4. Proposed architecture

![Job Market AWS Pipeline architecture: EventBridge starts Step Functions at 01:00, Step Functions holds a lock in DynamoDB and runs three Glue jobs (ingest, bronze to silver, silver to gold); data sits in an S3 data lake with bronze, silver, gold_iceberg and control prefixes; Athena reads through the Data Catalog; a health-check Lambda, CloudWatch alarms and SNS send email; a local Streamlit dashboard reads only, through AssumeRole](../images/5-Workshop/5.1-JobMarket/architecture.png)

The system runs in ap-southeast-1 and has three main flows:

- **Data flow:** EventBridge starts Step Functions at 01:00 each day. Step Functions takes a lock in DynamoDB and then runs three Glue jobs in turn: fetch postings from the APIs into `bronze/`, clean and quality-check them into `silver/`, and write the analysis tables as Apache Iceberg into `gold_iceberg/`. At the end, Step Functions records the published version in `state/`.
- **Read flow:** the Streamlit dashboard runs on my laptop, takes a read-only role through AssumeRole, and queries the Gold tables with Athena through the Glue Data Catalog.
- **Monitoring flow:** a health-check Lambda runs every 15 minutes, reads the state in `state/` and the manifest in `control/`, and pushes metrics to CloudWatch. Alarms send email through SNS. AWS Budgets sends an email when spending reaches 80% of the monthly budget.

## 5. AWS services and why they were chosen

| Service | Role | Why |
|---|---|---|
| Amazon S3 | data lake split into bronze, silver, gold_iceberg, and control prefixes | cheap, durable, clear separation of layers |
| AWS Glue (Python Shell and Spark) | collecting and transforming data | no servers to manage; Python Shell is light enough for API calls |
| AWS Glue Data Quality | seven rules on the Silver layer | stops bad data before it is published |
| Apache Iceberg + Glue Data Catalog | Gold tables | every write is a snapshot, so the published version can be read back exactly |
| AWS Step Functions | orchestration | built-in retries, timeouts, and a history of every run |
| Amazon EventBridge | daily schedule and health-check schedule | simple, serverless |
| Amazon DynamoDB | writer lock | conditional writes let only one run hold the lock |
| AWS Lambda | clearing stuck locks, health checks | small, short tasks |
| Amazon Athena | SQL on Gold | pay per data scanned, with a scan limit on the workgroup |
| Amazon CloudWatch + Amazon SNS | metrics, alarms, email | built in and cheap at this scale |
| AWS Budgets | cost alert | warns before the budget is exceeded |
| AWS IAM | one role per job, a read-only role for the dashboard | least privilege; a problem in one job does not spread |

The infrastructure is written in Terraform with its state stored in S3. CI runs the tests, ruff, and Checkov before a change goes in.

## 6. Security and operations

- Each Glue job, Step Functions, EventBridge, the health check, and the dashboard has its own role that can only touch the prefixes and resources it needs.
- Buckets are private, encrypted, and versioned, and only accept HTTPS.
- The dashboard only reads the published version and refuses to show data that is stale, still being written, or has just been replaced.
- The DynamoDB lock stops two runs from writing together; the lock-janitor Lambda releases the lock once the run holding it has ended.
- Temporary data has a retention period: Bronze 30 days, Athena results 7 days, Glue logs 30 days.
- The Athena workgroup has a scan limit, so a badly written query cannot cost much.

## 7. Timeline

| Week | Dates | Work | Status |
|---|---|---|---|
| Before the internship | late 06/2026 | First prototype | Exists |
| 13 | 21/09 – 25/09 | Redefine the problem, scope, requirements, and AWS architecture | Done |
| 14 | 28/09 – 02/10 | Automated tests, dashboard reader, one role per step, security checks | Done |
| 15–16 | 05/10 – 16/10 | Review Silver (identity, lifecycle, quality) and Gold, Catalog, Athena | Done |
| 17–18 | 19/10 – 30/10 | Architecture diagram, comparison with Terraform, monitoring review | Done |
| 19–20 | 02/11 – 13/11 | Full project review, Workshop documentation | Done |
| 21–22 | 16/11 – 27/11 | Terraform state in S3, lock janitor, Checkov, parallel ingestion, Gold moved to Iceberg and crawler removed, AWS Pricing Calculator estimate saved, console screenshots added | Done |
| 23 | 30/11 – 04/12 | Re-measure cost without the crawler, update the Workshop to match the running system, final review and submission | Done |
| 24–25 | 07/12 – 18/12 | Watch the pipeline after submission, relearn VPC, KMS, and secret storage | Done |
| 26–27 | 21/12 – 29/12 | Self-study of IAM, DynamoDB, Lambda, API Gateway, and RDS; schedules turned off to start the Clean Up | Done |

## 8. Budget

Cost was measured with `scripts/run_metrics.py` in two sets, before and after the crawler was removed (25 November), and checked against Cost Explorer. These are list prices before credits, as the median per run:

| Item | 14–20 Nov (7 runs) | 26–30 Nov (5 runs) |
|---|---:|---:|
| Glue jobs (3 jobs) | about 0.064 USD | about 0.084 USD |
| Glue crawler | about 0.049 USD | removed |
| **Glue total per run** | **about 0.11 USD** | **about 0.084 USD** |
| Glue per month, one run a day | about 3.4 USD | about 2.5 USD |
| Lambda, Step Functions, EventBridge, alarms | within the free tier | within the free tier |
| S3, DynamoDB | a few cents per day | a few cents per day |

The [AWS Pricing Calculator estimate](https://calculator.aws/#/estimate?id=68dbe46c901beacca1aad5dc31709c348e7c48c5) (27 November 2026) uses the first set and gives about **2.41 USD per month**: Glue 1.89 and S3 0.52 USD. With the second set the total is about **3.03 USD per month**. Section 5.1.7 explains how this was measured and why it differs.

## 9. Risks and mitigations

| Risk | Mitigation |
|---|---|
| A source changes its API or platform | Source success-rate metric and alarm. One source did move from Lever to Ashby and returned 404 from 6 November before I noticed, so an alert for a source that suddenly returns nothing is still needed |
| Wrong data gets published | Seven Glue Data Quality rules; the "latest" pointer only moves when they pass |
| Two runs overlap | DynamoDB lock and the lock-janitor Lambda |
| Unexpected cost | Athena scan limit, retention periods, Budgets alert at 80% |
| Permissions too broad | One role per job, IAM Access Analyzer, Checkov in CI |
| AI-suggested code is wrong | My own review, automated tests, and checking the real behaviour on AWS before accepting it |
| Numbers are misread | State clearly that the data is a sample from 36 configured boards, not the whole market |

## 10. Deliverables

- Source repository with Terraform, Glue scripts, Lambdas, the Streamlit dashboard, and tests: <https://github.com/Viluoicode/Job-Market-Pipeline-cloud>
- The draw.io architecture diagram (exported in section 4).
- The step-by-step Workshop in section 5.1 of this report.
- Evidence from real runs: 82 of 82 scheduled runs succeeded between 15 September and 5 December 2026 (UTC dates); the 21 November snapshot holds 8,672 open postings from 467 companies, collected from all 36 boards.
- The measured cost table (two sets) and the AWS Pricing Calculator estimate in section 8.
