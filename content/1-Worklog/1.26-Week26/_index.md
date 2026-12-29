---
title: "Week 26 Worklog"
date: 2026-12-25
weight: 26
chapter: false
pre: " <b> 1.26. </b> "
---

### Week 26 Objectives:

* Relearn the topics the theory weeks still marked as unclear: IAM policy conditions, KMS key policies, partition key choice, Lambda cold starts, and REST versus HTTP APIs.
* Review the account's December costs.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Read how AWS evaluates a request: an explicit deny wins, then an allow, and the default is deny <br> - Learned to write Conditions (string and ARN comparisons, several conditions in one statement). Week 3 noted that I still had to look this up. Checked it against OnTime Radar's OIDC trust policy, which trusts only the exact owner and repository IDs | 21/12/2026 | 21/12/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition.html> <br> <https://github.com/Viluoicode/ontime-radar> |
| Tue | - Reviewed December costs in Billing and Cost Explorer (signed in as root because the IAM user has no billing access) <br> - Read about KMS key policies: the key policy is the first gate, and IAM policies only apply when the key policy lets the account use IAM. Week 5 noted this as unclear | 22/12/2026 | 22/12/2026 | <https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html> <br> <https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html> |
| Wed | - Learned how to choose a partition key that spreads load evenly, so no single key takes too many requests <br> - Checked OnTime Radar's table: one key per shipment spreads the load naturally, while Job Market's lock table holds a single item written only a few times a day, so it is not a concern | 23/12/2026 | 23/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html> <br> <https://github.com/Viluoicode/ontime-radar> <br> <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> |
| Thu | - Reread the Lambda execution environment lifecycle (init, invoke, shutdown) and why cold starts happen <br> - Learned that memory also sets the CPU share, so more memory can make a function faster without costing more. Related it to the cold-start work on Job Market Radar on 30 November | 24/12/2026 | 24/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html> <br> <https://docs.aws.amazon.com/lambda/latest/dg/configuration-memory.html> <br> <https://github.com/Viluoicode/job-market-radar> |
| Fri | - Compared REST and HTTP APIs in API Gateway: HTTP APIs are cheaper and have a built-in JWT authorizer, while REST APIs add usage plans, API keys, and request validation <br> - Wrote down why OnTime Radar uses an HTTP API, which Week 11 noted I could not yet decide on my own | 25/12/2026 | 25/12/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html> <br> <https://github.com/Viluoicode/ontime-radar> |

### Week 26 Achievements:

* I can read an IAM policy with Conditions without looking up every line.
* I understand how key policies and IAM policies work together, the missing piece of KMS from Weeks 5 and 24.
* I can explain why OnTime Radar uses an HTTP API and why its table is keyed by shipment, instead of just saying I followed a guide.
* I understand cold starts well enough to explain the Job Market Radar optimisation: most of the time is in init, so keeping functions warm and loading fewer libraries at start-up helps more than raising the timeout.
