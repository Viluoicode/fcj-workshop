---
title: "Troubleshooting and Future Work"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 5.1.8. </b> "
---

# Troubleshooting and Future Work

This page tells the story of the problems I hit or found while building the pipeline. The three I remember best are written out, and the rest are in a table at the end. Commit hashes are included so everything can be checked against the repository.

## The three problems I remember best

### A job board that moved

From 6 November the source-coverage alarm stayed on and Mistral AI postings stopped updating. The company had moved its careers page from Lever to Ashby, so the old board answered 404 and was counted as a failed board every day.

The fix was quick: I replaced the Lever entry with the Ashby board and kept the catalog at 36 boards. I also added a test that rejects a company listed on two platforms, because its postings would be counted twice (commit be0e63f, 21 November). What stayed with me is that the alarm had been firing for two weeks before I acted on it. An alarm is only useful if someone reads it.

![Graph of the source-coverage-low alarm from 31 October to 27 November 2026: SourceSuccessRatio drops from 1 to about 0.97 on 6 November and returns to 1 on 21 November](../../../images/5-Workshop/5.1-JobMarket/alarm-source-coverage.jpg)

*SourceSuccessRatio fell to about 0.97 (35 of 36 boards) on 6 November and went back to 1 after the fix on 21 November.*

### The first run works, the rerun is blocked

On 30 September, right after I split the IAM roles per job, the first Gold run succeeded but a rerun on the same day failed with AccessDenied. When Spark overwrites a partition it also writes a folder marker file, and that file sits outside the part of S3 the Gold role may write to. The first run did not overwrite anything, so it never hit the problem.

I did not open up the whole bucket. I allowed exactly the three marker files of the three tables, and the rerun succeeded seven minutes later. The permission check from that day covers both the allowed cases and one case that must be denied, and is kept in the docs/evidence folder of the repository.

![Glue console, run details of jobmarket-aws-silver-to-gold on 30 September 2026: the run failed because the Gold role was not authorized to perform s3:PutObject on the gold/fact_job_posting_$folder$ key; the account ID is hidden](../../../images/5-Workshop/5.1-JobMarket/glue-accessdenied.jpg)

*The failed rerun in the Glue console.*

### Moving Gold from Parquet to Iceberg

I did not switch in one step. The job wrote both copies for several days and I compared them row by row. The first comparison looked strange: all three tables had the same row counts (8,682, 15, and 15), yet every row was reported as different. Athena reads Parquet timestamps at millisecond precision, while Iceberg keeps Spark's microseconds. After rounding to milliseconds, not a single row differed (commit 7ab87d9, 23 November).

In the 01:00 run of 24 November, which handles the data of 23 November, the Iceberg write failed with "Column is not iterable", although every local test had passed. On the first day the table did not exist, so the code only created it; the second day was the first time it took the overwrite branch. My laptop runs Spark 3.5, while Glue 4.0 runs PySpark 3.3, which still has a bug when passing the overwrite condition to Java. I now call the Java writer directly, and a test that mimics PySpark 3.3 makes the old call fail locally too (commit daf28a3, 24 November).

No data was lost: readers still used Parquet, and the Parquet copy of 23 November has all 8,630 rows. Only the Iceberg table is missing that day.

![The shadow write record of 24 November with status FAILED and the error Column is not iterable, the one-line code change, and pytest results before and after the fix](../../../images/5-Workshop/5.1-JobMarket/iceberg-spark33.png)

*Failure record, code change, and the test that reproduces the old PySpark version.*

## Other problems

| Problem | What I did | Commit |
|---|---|---|
| If a run times out or is stopped, the step that releases the lock is skipped, the lock stays behind, and later runs cannot start | Added a lock-janitor Lambda that deletes the lock only when the owning run has ended and no Glue job is still running | 9dacb34 (21/11) |
| A test showed that rerunning a day with an empty result left the old rows in Gold | Overwrite exactly the requested day, in one Iceberg commit | d733030 (22/11) |
| Fetching 36 boards in parallel and writing once at the end would hold about 150 MB of JSON in memory, while Glue Python Shell has about 1 GB of RAM | 5 threads fetch, S3 writes are sequential, and at most 10 boards are held in memory | 066c331 (22/11) |
| The linter wanted Python 3.11 syntax, while Glue Python Shell runs Python 3.9 | Set Python 3.9 as the linter's target version | 37d537f (21/11) |
| A unit test failed because Spark could not infer the type of a column holding only null values | Declared the schema explicitly in the test | d1136a4 (28/07) |
| Streamlit warned about a parameter that had been removed | Switched to the new parameter | a9dd23e (29/07) |
| Vietnamese text in the docs turned into broken characters | Forced UTF-8 and added a test that checks the encoding | e829916 (20/11) |
| CI failed because pandas was missing | Added it to the test requirements | 44cf03d (20/11) |

## Future Work

- Lift the Arbeitnow page limit. The feed is capped at two pages, so some postings are skipped.
- A shared dashboard. The Streamlit app runs only on my machine. A hosted, read-only version would let other people use it without AWS credentials.
- Deploy from CI. CI already runs tests, `terraform validate`, and Checkov. The next step is a reviewed `plan` on each pull request, using short-lived OIDC credentials.
- Better role classification. Titles are mapped to roles with rules. A labelled sample would show how often those rules are wrong.
- Job Market Radar. A separate application, started on 26 November 2026, that loads the Gold tables into Postgres and serves trends and job search through an API. The next version moves to .NET 10, a Blazor dashboard, and Lambda with RDS in Terraform.
