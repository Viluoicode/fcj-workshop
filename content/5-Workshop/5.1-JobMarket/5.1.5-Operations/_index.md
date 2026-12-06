---
title: "Orchestration, Security, and Monitoring"
date: 2026-11-23
weight: 5
chapter: false
pre: " <b> 5.1.5. </b> "
---

The pipeline runs at 01:00, while I am asleep, so it has to handle three things on its own: never let two runs write over each other, release the lock when a run is stopped halfway, and tell me when something is wrong.

## The Workflow

EventBridge starts the state machine every day at 18:00 UTC, which is 01:00 the next morning in Vietnam. The Step Functions states, in order:

1. **InitializeRun** fixes one run ID and one UTC date. Every stage receives both.
2. **AcquireLock** writes the lock item to DynamoDB only if no lock exists. If one already exists, the run ends at **PipelineBusy** without touching any data.
3. **Ingest**, **BronzeToSilver**, and **SilverToGold** each start a Glue job and wait for it to finish.
4. **ReadGoldVersions** reads the record the Gold job wrote, and **GoldVersionsValid** checks that it belongs to this run and names all six tables.
5. **BuildCompletion** and **PublishCompletion** write the completion marker with the six Iceberg snapshot IDs.
6. **ReleaseLock** deletes the lock, but only if this execution still owns it.

If any step fails, the workflow goes to **ReleaseFailedLock** and ends as failed. The whole run has a 90-minute limit, and each Glue job has its own timeout and allows only one run at a time.

The check in step 4 is written in `infra/stepfunctions.tf`; shortened, it looks like this:

```hcl
GoldVersionsValid = {
  Type = "Choice"
  Choices = [{
    And = [
      { Variable = "$.gold.record.run_id", StringEqualsPath = "$.run.run_id" },
      { Variable = "$.gold.record.status", StringEquals = "SUCCEEDED" },
      { Variable = "$.gold.record.tables.fact_job_posting.snapshot_id", IsPresent = true },
      # ... conditions for snapshot_date and the other five tables
    ]
    Next = "BuildCompletion"
  }]
  Default = "GoldVersionsInvalid"
}
```

### Run It and Check

Start one run by hand, look at its status, then check the lock. Every run costs Glue money (see 5.1.7), and after it ends the lock table must be back to 0 items:

```powershell
$arn  = terraform -chdir=infra output -raw state_machine_arn
$lock = terraform -chdir=infra output -raw pipeline_lock_table
aws stepfunctions start-execution --state-machine-arn $arn --region ap-southeast-1
aws stepfunctions list-executions --state-machine-arn $arn --max-results 3 --region ap-southeast-1 --query "executions[].[status,startDate]" --output text
aws dynamodb scan --table-name $lock --query Count --region ap-southeast-1
```

![Graph view of a successful execution on 26 November 2026: every state is green from InitializeRun to Succeeded; the ReadGoldVersions output shows the Iceberg snapshot ID and row count of each of the three Gold tables](../../../images/5-Workshop/5.1-JobMarket/sfn-execution-graph.jpg)

*A successful nightly run, captured before the three new Gold tables were added, so the record names three tables. The panel on the right is the record read by ReadGoldVersions: one snapshot ID per Gold table, which is what the completion marker publishes.*

### When a Run Is Killed

A timeout or a manual abort skips ReleaseLock, so the lock would stay and block the next night's run. The lock-janitor Lambda handles this case. It runs when an execution ends as FAILED, TIMED_OUT, or ABORTED, and again every 15 minutes. It deletes the lock only when:

- the execution that owns the lock has ended, and
- none of the three Glue jobs is still running.

The delete is conditional on the owner it just inspected. The janitor never starts or stops anything. On every run it logs whether it released the lock, is waiting for Glue, found the owner still running, or found no lock.

## Security

- Every stage has its own IAM role: ingestion, Silver, Gold, Step Functions, EventBridge, the health monitor, the janitor, and the dashboard reader. Each role can touch only the S3 prefixes it needs.
- Runtime roles can read their scripts but cannot change them. Only Step Functions can write the completion marker.
- The dashboard role can read published data, run Athena queries, and write its own query results. It cannot change the lake or start a job.
- All three buckets are private, encrypted, and reject plain HTTP. The lake and script buckets keep versions for 30 days.
- No access key is stored anywhere. AWS services use their roles, and I use short-lived credentials.
- `scripts/check_permissions.py` runs IAM policy simulations against the deployed roles (62 of 62 passed on the check of 26 November 2026). Checkov scans the Terraform code on every pull request, and every accepted finding has a written reason next to the resource.

```powershell
$lake    = terraform -chdir=infra output -raw lake_bucket
$scripts = terraform -chdir=infra output -raw scripts_bucket
$results = terraform -chdir=infra output -raw athena_results_bucket
python scripts/check_permissions.py --lake $lake --scripts $scripts --results $results
```

![Output of scripts/check_permissions.py: passed true, 62 checks, no failures, followed by the table of simulated decisions per role, action, and resource](../../../images/5-Workshop/5.1-JobMarket/check-permissions.png)

*39 of the 62 checks expect a denial, so least privilege is tested rather than assumed.*

## Monitoring

The health-monitor Lambda runs every 15 minutes and reads only metadata: the completion marker, the Silver pointer, and the manifest. It sends two metrics to CloudWatch:

- Healthy: 1 when the run IDs match, ingestion succeeded, and the data is under 26 hours old.
- SourceSuccessRatio: the share of boards that answered successfully.

Six alarms send email through SNS:

| Alarm | Fires when |
|---|---|
| `pipeline-failed` | an execution fails |
| `pipeline-timed-out` | an execution hits the 90-minute limit |
| `pipeline-aborted` | an execution is stopped |
| `pipeline-unhealthy` | Healthy is below 1, or missing, for two 15-minute periods |
| `source-coverage-low` | fewer than 100% of boards succeed for two periods |
| `lock-janitor-errors` | the janitor Lambda itself throws an error |

A missing Healthy metric counts as unhealthy. So if the monitor itself stops running, that is noticed too.

Check the schedule, the alarm states, and data freshness (`$lake` is set as in 5.1.4):

```powershell
aws events describe-rule --name jobmarket-aws-pipeline-schedule --query State --output text --region ap-southeast-1
aws cloudwatch describe-alarms --alarm-name-prefix jobmarket --query "MetricAlarms[].[AlarmName,StateValue]" --output text --region ap-southeast-1
python scripts/check_freshness.py --bucket $lake --region ap-southeast-1
```

On 6 December 2026 the schedule was ENABLED and all six alarms were OK.

Logs are kept for 30 days for Glue and 14 days for Lambda. They live in CloudWatch Logs, under one log group per job and per function.

![CloudWatch alarm list filtered by jobmarket: the six alarms source-coverage-low, lock-janitor-errors, pipeline-failed, pipeline-timed-out, pipeline-unhealthy and pipeline-aborted, all OK with actions enabled, and their conditions](../../../images/5-Workshop/5.1-JobMarket/cloudwatch-alarms.jpg)

*The six alarms of the pipeline, all in the OK state. The account ID is hidden.*
