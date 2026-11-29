---
title: "\"It works on my machine\": lessons from moving a project to AWS"
menuTitle: "Blog 1"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

| | |
|---|---|
| **Published** | 27 November 2026 |
| **Link on AWS Study Group** | [Read the post on AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2351506108947681/) |
| **Type** | Original post, based on the Job Market AWS Pipeline project (section 5.1) |

## What the post is about

The post tells the story of code that ran fine on my laptop but failed once it ran on AWS, while I was building a pipeline that collects and analyses job postings (S3, Glue, Step Functions, Athena). It is written for people who are new to AWS, so it keeps jargon light and focuses on what happened.

![Job Market AWS Pipeline architecture diagram](../../images/5-Workshop/5.1-JobMarket/architecture.png)

## Key points

**1. The first run works, the rerun is blocked.** Each Glue job may only write to its own folder. The first write of the day was fine, but a rerun that overwrote data made Spark create an extra marker file just outside the allowed folder, which caused `AccessDenied`. Instead of opening up the whole bucket, I allowed only those marker files.

![A rerun failing with AccessDenied in the Glue console; the account ID is hidden](../../images/5-Workshop/5.1-JobMarket/glue-accessdenied.jpg)

**2. Same code, works locally but not on AWS.** My laptop ran Spark 3.5, while Glue 4.0 runs PySpark 3.3, which has a bug fixed in later versions, so local tests could not catch it. It did no harm because the new version was running side by side with the old one for comparison. I changed how the data is written and added a test that mimics the AWS version.

![The failed run with "Column is not iterable", the one-line fix, and test results before and after](../../images/5-Workshop/5.1-JobMarket/iceberg-spark33.png)

**3. Other small differences between a laptop and AWS:** my laptop uses Vietnam time while AWS uses UTC, so a 1 a.m. run in Vietnam still belongs to the previous day; the linter wanted newer Python syntax that Glue (Python 3.9) does not support; and on AWS each part may only do its own job.

**4. Three checks I now run before deploying:** test with the exact version AWS uses, check each job's permissions in advance, and run the new version next to the old one and compare results before switching over.

![Output of the IAM permission check script](../../images/5-Workshop/5.1-JobMarket/check-permissions.png)

## What I learned from writing it

Writing for beginners forced me to explain why each error happened without hiding behind jargon. It made clear to me that code running on my machine only proves the logic is right; the runtime (versions, permissions, time zone) is part of the system and needs testing too.
