---
title: "Workshop"
date: 2026-11-27
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

This workshop shows how I built **Job Market AWS Pipeline**, a data pipeline that runs every night on AWS. It pulls job postings from the public APIs of 36 boards on Greenhouse, Lever, Ashby, and Arbeitnow, keeps the raw copy, cleans and de-duplicates the data, and publishes analysis tables that can be queried with Athena and viewed on a dashboard. Between 15 September and 29 November 2026 (UTC dates), all 76 scheduled runs succeeded.

#### Why this project

I wanted to see which roles the market is hiring for, but a download script alone is not trustworthy: every platform returns data differently, a source can break without telling anyone, and the same posting can be counted more than once. This project is where I put the services from the twelve theory weeks together into a system that really runs, with quality checks, monitoring, and a measured cost.

#### What you will build

- A Glue job that fetches from several sources in parallel and stores the raw copy in S3.
- A Silver layer that normalises the data, removes duplicates, tracks each posting's lifecycle, and blocks bad data with Glue Data Quality.
- A Gold layer in Apache Iceberg, queried with Athena through the Glue Data Catalog.
- Step Functions orchestration with a DynamoDB writer lock and a Lambda that clears stuck locks.
- A health check, CloudWatch alarms, email through SNS, and a budget alert.
- All infrastructure in Terraform, with a separate IAM role for each job.

#### Who this is for

Anyone who knows the basics of S3, IAM, and Lambda and wants to see a data pipeline made trustworthy, not just made to run. You need an AWS account, Terraform, and Python. Section 5.1.2 lists every tool.

#### Content

1. [Job Market AWS Pipeline](5.1-jobmarket/)
   1. [Architecture and design](5.1-jobmarket/5.1.1-architecture/)
   2. [Prerequisites and environment](5.1-jobmarket/5.1.2-prerequisites/)
   3. [Ingestion and the Bronze layer](5.1-jobmarket/5.1.3-ingestion/)
   4. [Silver, data quality, and Gold](5.1-jobmarket/5.1.4-transformations/)
   5. [Orchestration, security, and monitoring](5.1-jobmarket/5.1.5-operations/)
   6. [Dashboard, testing, and results](5.1-jobmarket/5.1.6-validation/)
   7. [Cost, cleanup, and reflection](5.1-jobmarket/5.1.7-cleanup/)
   8. [Troubleshooting and future work](5.1-jobmarket/5.1.8-troubleshooting/)

#### Additional project

2. [OnTime Radar - Shipment SLA Service](5.2-ontimeradar/): a serverless service I started on 16 November 2026. It takes shipment status webhooks from several carriers through API Gateway and SQS FIFO, keeps a timeline in DynamoDB, and raises an alert when the late-delivery rate climbs. As of 30 November 2026 it is fully deployed and runs every 15 minutes. It is included here as a second case study.
