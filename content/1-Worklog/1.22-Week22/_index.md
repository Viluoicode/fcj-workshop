---
title: "Week 22 Worklog"
date: 2026-11-29
weight: 22
chapter: false
pre: " <b> 1.22. </b> "
---

### Week 22 Objectives:

* Job Market: move the Gold layer fully to Apache Iceberg and start the application that uses the Gold data (Job Market Radar).
* OnTime Radar: see how the system copes when events arrive out of order, duplicated, or malformed.
* Finish the report: console screenshots and measured cost.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Job Market: fixed the Iceberg vs Parquet comparison (it was off on millisecond timestamps); once the first day matched exactly, switched reads to Iceberg and removed the Glue crawler <br> - OnTime Radar: return 400 instead of 500 for a malformed payload; wrote a "chaos" scenario generator (duplicates, reordering) with its own expected answers, then ran it against the deployed API <br> - Updated the report's Workshop to the new Job Market architecture | 23/11/2026 | 23/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://github.com/Viluoicode/ontime-radar> <br> <https://iceberg.apache.org/docs/latest/> |
| Tue | - Job Market: the previous night's Iceberg write failed with "Column is not iterable" because Glue 4.0 runs PySpark 3.3; fixed the call and added a test that reproduces that version <br> - Redrew the architecture diagram: Gold is Iceberg, no crawler <br> - OnTime Radar: resent duplicates after the SQS deduplication window to test the DynamoDB layer; wrote 4 architecture decision records (ADRs) and a known-limitations section; stop Athena queries on timeout or cancel | 24/11/2026 | 24/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://github.com/Viluoicode/ontime-radar> |
| Wed | - Job Market: saved the Iceberg vs Parquet comparison for 24 and 25 November (both matched) and recorded before/after measurements of the move to Iceberg <br> - Added automatic expiry of Iceberg snapshots older than 30 days that never touches the pinned version, and ran the first expiry on AWS | 25/11/2026 | 25/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://iceberg.apache.org/docs/latest/maintenance/> |
| Thu | - Job Market: fixed how the Glue cost is split when a day has several runs; redesigned the dashboard; added two Gold tables, `job_detail` and `skill_demand` (descriptions, skills, salaries) <br> - Started Job Market Radar: load the Gold data into Postgres and serve trends and job search through an API <br> - Took console screenshots and reran the IAM permission check for the report | 26/11/2026 | 26/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://github.com/Viluoicode/job-market-radar> |
| Fri | - Job Market Radar: fixed two 500 errors found by integration tests and skipped runs already loaded before calling Athena; started the next step with .NET 10, a Blazor dashboard, and Lambda plus RDS in Terraform <br> - Report: rewrote the worklog, moved the Proposal and main Workshop to Job Market, added console screenshots, and measured cost in Cost Explorer | 27/11/2026 | 27/11/2026 | <https://github.com/Viluoicode/job-market-radar> <br> <https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html> |

### Week 22 Achievements:

* Job Market's Gold layer is now read from Iceberg, the Glue crawler is gone, and old snapshots are cleaned up automatically.
* The chaos run against the real API sent 2,375 webhooks: the final state matched the expected answers and the DLQ stayed empty. Before this I only assumed it worked; now there is evidence.
* The Iceberg failure on Glue 4.0 did no harm because the write was still in shadow mode. Lesson: local tests must run the same Spark version that Glue uses.
* First measured cost for both projects: about 3.90 USD over 11 days. Calling the Cost Explorer API alone cost 1.45 USD, so measuring cost has a cost too.
