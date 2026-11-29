---
title: "Week 17 Worklog"
date: 2026-10-25
weight: 17
chapter: false
pre: " <b> 1.17. </b> "
---

### Week 17 Objectives:

* Add orchestration, the writer lock, and IAM boundaries to the architecture diagram.
* Compare the diagram with the Terraform code to make sure they match.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Drew the Step Functions workflow: ingestion, Silver, Gold, crawler check, and completion marker | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html> |
| Tue | - Drew the DynamoDB writer lock and the daily EventBridge schedule | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html> |
| Wed | - Drew the IAM role boundaries: ingestion, Silver, Gold, crawler, orchestration, monitoring, and dashboard reader | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> |
| Thu | - Compared the diagram with the Terraform files in infra/ and fixed what did not match | 22/10/2026 | 22/10/2026 | <https://developer.hashicorp.com/terraform/docs> |
| Fri | - Kept looking into project maintenance: updating libraries and the Terraform provider version, running terraform plan regularly to catch drift between the live setup and the code, and keeping an eye on the monthly cost | 23/10/2026 | 23/10/2026 | <https://developer.hashicorp.com/terraform/tutorials/state/resource-drift> ||

### Week 17 Achievements:

* A draft diagram with data flow, control flow, and IAM boundaries; not exported to PNG yet.
* Comparing it with Terraform showed a few missing or wrong pieces. Redrawing from the code helped me understand my own system better.
* Got clear again on why the DynamoDB writer lock exists: so two runs never overwrite the same data.
* Learned that terraform plan is not only for before a deploy; running it regularly also shows whether someone changed things by hand in the console.
