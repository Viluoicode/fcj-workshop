---
title: "Troubleshooting and Future Work"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 5.1.8. </b> "
---

# Troubleshooting and Future Work

This page records problems I actually ran into while building and running the pipeline, what caused them, and how I fixed them. Each entry points to the commit where the fix landed, so the story can be checked against the repository.

## Problems I Hit

### 1. One job board stopped returning data

- **Symptom:** from 6 November the `source-coverage-low` alarm stayed in ALARM, and Mistral AI postings stopped updating.
- **Cause:** the company moved its careers page from Lever to Ashby. The old Lever board answered with HTTP 404, so the ingestion job counted it as a failed board every day.
- **Fix:** I replaced the Lever entry with the Ashby board `mistral.ai` in `ingestion/sources.json`, which kept the catalog at 36 boards. I also added a test that rejects a company listed under two platforms, because that would count its postings twice.
- **Lesson:** a coverage alarm is only useful if someone reads it. This one fired for two weeks before I acted on it.
- **Commit:** `be0e63f` (21/11/2026).

![Graph of the source-coverage-low alarm from 31 October to 27 November 2026: SourceSuccessRatio drops from 1 to about 0.97 on 6 November and returns to 1 on 21 November](../../../images/5-Workshop/5.1-JobMarket/alarm-source-coverage.jpg)

*SourceSuccessRatio fell to about 0.97 (35 of 36 boards) on 6 November and went back to 1 after the fix on 21 November.*

### 2. The next day's run refused to start (`PipelineBusy`)

- **Symptom:** the 01:00 run stopped immediately with `PipelineBusy`.
- **Cause:** a previous execution had timed out. A timeout skips the `ReleaseLock` step, so the DynamoDB lock stayed in the table, and every later run saw it and backed off.
- **Fix:** I added a small Lambda ("lock janitor"). It runs when an execution ends as FAILED, TIMED_OUT, or ABORTED, and again every 15 minutes. It deletes the lock only when the owning execution has finished and no Glue job or crawler is still running, and the delete is conditional on the owner it inspected.
- **Verification:** `terraform apply` added 11 resources, and a real invoke returned `no_lock`.
- **Commit:** `9dacb34` (21/11/2026).

### 3. Re-running a day could leave old rows in Gold

- **Symptom:** a test showed that re-running a day whose mart came out empty still left the previous rows in the table.
- **Cause:** Spark's dynamic partition overwrite only replaces partitions that receive new rows. An empty result touches no partition, so nothing is replaced.
- **Fix:** the Gold job overwrites the requested `snapshot_date` explicitly, in a single Iceberg commit.
- **Commit:** `d733030` (22/11/2026).

### 4. Iceberg and Parquet tables "did not match"

- **Symptom:** after the first Iceberg shadow write, both copies had the same row counts (8,682 / 15 / 15), but an `EXCEPT` comparison reported every row as different.
- **Cause:** Athena reads Parquet timestamps at millisecond precision, while Iceberg keeps Spark's microseconds. The values were the same moment written with different precision.
- **Fix:** the comparison script rounds timestamps to milliseconds before comparing. Day 1 then showed 0 differing rows in both directions.
- **Commit:** `7ab87d9` (23/11/2026).

### 5. Parallel fetching could run out of memory

- **Symptom (found during design, before it failed in production):** a single run produces about 150 MB of Bronze JSON, while Glue Python Shell has about 1 GB of RAM.
- **Cause:** fetching all 36 boards in parallel and only writing at the end would hold every response in memory at once.
- **Fix:** 5 worker threads fetch the boards. Results are written to S3 one at a time, in board order, and at most 10 boards are held in memory. A failed S3 write still aborts the whole run.
- **Commit:** `066c331` (22/11/2026).

### 6. A lint upgrade would have broken the Glue job

- **Symptom:** after adding `ruff`, its upgrade rules wanted to rewrite code to use `datetime.UTC`.
- **Cause:** `datetime.UTC` only exists from Python 3.11, but Glue Python Shell runs Python 3.9.
- **Fix:** I set `target-version = "py39"` in `pyproject.toml` so the linter only suggests syntax the runtime supports.
- **Commit:** `37d537f` (21/11/2026).

### 7. Smaller fixes

| Problem | Fix | Commit |
|---|---|---|
| A unit test failed because Spark guessed the Bronze schema differently from production | Declared the schema explicitly in the test fixture | `d1136a4` (28/07) |
| The dashboard broke after a Streamlit upgrade removed `use_container_width` | Switched to `width="stretch"` | `a9dd23e` (29/07) |
| Vietnamese text in the docs turned into broken characters | Forced UTF-8 and added a test that checks file encoding | `e829916` (20/11) |
| CI failed because `pandas` was missing | Added it to `requirements-dev.txt` | `44cf03d` (20/11) |

### 8. `AccessDenied` when rerunning the Gold job on the same day

- **Symptom:** on 30 September, right after splitting the IAM roles, the first Gold run succeeded but a rerun on the same day failed with `AccessDenied` on `s3:PutObject`.
- **Cause:** when Spark overwrites a partition it also writes a folder marker, `gold/fact_job_posting_$folder$`. That key sits outside the `gold/fact_job_posting/*` prefix the Gold role was allowed to write, so only the overwrite case hit it.
- **Fix:** allow exactly the three marker keys of the three marts, not the whole lake. The fixed run succeeded seven minutes later.
- **How I checked:** the permission check from that day includes the three allowed markers and one denied marker for a table that does not exist (`docs/evidence/security-permissions-20260930.json`).

![Glue console, run details of jobmarket-aws-silver-to-gold on 30 September 2026: the run failed because the Gold role was not authorized to perform s3:PutObject on the gold/fact_job_posting_$folder$ key; the account ID is hidden](../../../images/5-Workshop/5.1-JobMarket/glue-accessdenied.jpg)

*The failed rerun in the Glue console.*

### 9. Iceberg write failed on Glue 4.0: "Column is not iterable"

- **Symptom:** on the second day of shadow writes (24 November), the Iceberg write of `fact_job_posting` failed with `TypeError: Column is not iterable`, while all local tests had passed.
- **Cause:** Glue 4.0 runs PySpark 3.3, which passes the overwrite condition to Java without converting it. My local tests ran Spark 3.5, where this is already fixed.
- **Fix:** call the Java writer with the converted condition, and add a test that reproduces the PySpark 3.3 behaviour, so the old call now fails locally too.
- **Why it did no harm:** readers still used Parquet at that time, so the shadow comparison caught the problem before anything depended on Iceberg.
- **Commit:** `daf28a3` (24/11/2026, PR #21).

![The shadow write record of 24 November with status FAILED and the error Column is not iterable, the one-line code change, and pytest results before and after the fix](../../../images/5-Workshop/5.1-JobMarket/iceberg-spark33.png)

*Failure record, code change, and the test that reproduces the old PySpark version.*

## Future Work

- **Lift the Arbeitnow page limit.** The feed is capped at two pages, so some postings are skipped.
- **A shared dashboard.** The Streamlit app runs only on my machine. A hosted, read-only version would let other people use it without AWS credentials.
- **Deploy from CI.** CI already runs tests, `terraform validate`, and Checkov. The next step is a reviewed `plan` on each pull request, using short-lived OIDC credentials.
- **Better role classification.** Titles are mapped to roles with rules. A labelled sample would show how often those rules are wrong.
- **Job Market Radar.** A separate application, started on 26 November 2026, that loads the Gold tables into Postgres and serves trends and job search through an API. The next version moves to .NET 10, a Blazor dashboard, and Lambda with RDS in Terraform.
