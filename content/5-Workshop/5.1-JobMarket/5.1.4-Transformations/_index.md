---
title: "Silver, Data Quality, and Gold"
date: 2026-11-23
weight: 4
chapter: false
pre: " <b> 5.1.4. </b> "
---

This is the part I found hardest: knowing whether a posting is still open when a source can fail at any time. The rule I kept throughout is that a failed board must never close a posting.

## Bronze to Silver

The Silver job reads only the files named in this run's manifest. Before it starts, it checks that the manifest belongs to the same run and UTC date, that the run succeeded, and that the manifest is recent.

### Giving Each Posting an Identity

- `job_id` is a SHA-256 hash of platform, board, and the platform's job ID. The board is part of the key because two employers on the same platform can reuse the same internal ID.
- `dedup_hash` is built from the normalized company, title, and location. Gold uses it to spot the same job posted on two platforms.

### Deciding Whether a Posting Is Still Open

The job compares today's observations with the previous Silver run:

| What happened today | What Silver records |
|---|---|
| The posting was seen | Keep the first-seen time, update last-seen, mark active |
| The board answered completely and the posting was missing | Closed: missing from a complete board |
| The board failed or was cut short | Keep the last observation: the board could not be verified |
| Not seen for seven days | Closed: the observation is too old |
| A closed posting appears again | Reopen it and keep the original first-seen time |

The key rule is that a broken board never closes anything. If Lever is down for a day, its postings keep their last observation, instead of looking like a wave of closures.

### Data Quality Gate

Before Silver is published, Glue Data Quality checks seven rules:

1. There is at least one row.
2. Every row has a `job_id`.
3. No `job_id` appears twice.
4. Every row has a `dedup_hash`.
5. At least 30% of rows have a known work mode. The threshold is low because many boards do not state it.
6. The platform is one of the four supported ones.
7. At least 90% of rows have a company name.

The rules are declared in DQDL inside the Silver job (`glue/jobs/bronze_to_silver.py`):

```python
DQ_RULESET = """Rules = [
    RowCount > 0,
    IsComplete "job_id",
    IsUnique "job_id",
    IsComplete "dedup_hash",
    Completeness "is_remote" >= 0.3,
    ColumnValues "source" in [ "greenhouse", "lever", "ashby", "arbeitnow" ],
    Completeness "company" >= 0.9
]"""
```

If any rule fails, the run stops and the previous Silver stays the published one. Only after the rules pass does the job write the new run and move `state/silver/latest.json` to point at it.

To check, read the Silver pointer and compare its run ID with the run that just finished:

```powershell
$lake = terraform -chdir=infra output -raw lake_bucket
aws s3 cp "s3://$lake/state/silver/latest.json" - --region ap-southeast-1
```

## Silver to Gold

Gold keeps postings that are active and were seen within the freshness window. Six tables are built:

| Table | One row per | Used for |
|---|---|---|
| `fact_job_posting` | unique open posting | browsing jobs, companies, locations, work mode, and apply links |
| `demand_by_role` | role family per day | comparing demand between roles |
| `role_opportunity` | role family per day | demand rank, remote share, and the top employer for each role |
| `job_detail` | open posting | description, the skills found in it, and the salary range when the source publishes one |
| `skill_demand` | skill within a role family (or all roles) per day | ranking skills by number of postings and employers |
| `skill_dictionary` | skill | the dictionary of 83 skills with the regex the job matches them with |

The last three were added on 26 and 29 November for Job Market Radar, a separate application that reads Gold and is outside this workshop. Some screenshots taken earlier therefore show only the first three tables.

When the same job appears on two platforms, Gold keeps the most recently seen copy, then the one with a posting date, then the lowest `job_id`, so the choice is always the same.

### Role Families

Each title is matched against 15 role families in a fixed priority order, for example Forward Deployed / Solutions, ML / AI Engineer, Data Engineer, DevOps / SRE, Backend Engineer, and finally Software Engineer (General). A posting gets at most one family, so the counts add up. Titles such as recruiter or account executive are excluded on purpose. On 20 November about 60% of postings matched no family, mostly sales, legal, and hardware jobs. They stay in the totals but not in the role charts.

### Writing Gold as Iceberg

Each table is an Apache Iceberg table under `gold_iceberg/` in the lake bucket. A run replaces exactly one `snapshot_date` per table in a single commit, even when the result is empty, so a reader sees either yesterday's version or today's, never a half-written day.

The job then writes a small record with the new snapshot ID of each table. Step Functions checks that this record belongs to the current run and copies the six IDs into the completion marker. Readers query `FOR VERSION AS OF <snapshot id>`, so all the tables are read at the same point in time.

### Check

List the Gold tables and read the completion marker:

```powershell
$db = terraform -chdir=infra output -raw gold_database
aws glue get-tables --database-name $db --query "TableList[].Name" --output text --region ap-southeast-1
aws s3 cp "s3://$lake/state/pipeline/latest.json" - --region ap-southeast-1
```

When I checked on the morning of 6 December 2026, all six tables were there. The marker recorded 8,758 rows for `fact_job_posting` and `job_detail`, 816 for `skill_demand`, 83 for `skill_dictionary`, and 15 each for `demand_by_role` and `role_opportunity`. Take `snapshot_id` and `snapshot_date` from the marker and run this in Athena; the count must equal the table's `rows` in the marker:

```sql
SELECT count(*) AS postings
FROM fact_job_posting FOR VERSION AS OF <snapshot_id>
WHERE snapshot_date = DATE '<snapshot_date>';
```

Before switching, I ran Iceberg in "shadow" mode next to the old Parquet tables for several days and compared them row by row (see 5.1.8). The old Parquet tables are kept, read-only, as history.

![Glue Data Quality tab of jobmarket-aws-bronze-to-silver for the run of 26 November 2026: DQ score 100 percent, 7 of 7 rules passed, and a 30-day trend that stays at 100](../../../images/5-Workshop/5.1-JobMarket/glue-dq-score.jpg)

*Data Quality result of one nightly run, and the 30-day trend.*

![The seven Silver rules with their measured values: RowCount 47557, job_id complete and unique, dedup_hash complete, is_remote completeness 0.90 against a 0.3 threshold, source values all allowed, company completeness 1.00](../../../images/5-Workshop/5.1-JobMarket/glue-dq-rules.jpg)

*The seven rules and the value each one measured on that run.*

![Athena query reading fact_job_posting FOR VERSION AS OF snapshot 7341989610745604202 for snapshot date 25 November 2026, returning 9021 postings](../../../images/5-Workshop/5.1-JobMarket/athena-version-as-of.jpg)

*Reading the table at the exact snapshot ID recorded by the run of 26 November returns 9,021 rows, the same count the run itself recorded.*
