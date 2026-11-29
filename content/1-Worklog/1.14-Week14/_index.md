---
title: "Week 14 Worklog"
date: 2026-10-04
weight: 14
chapter: false
pre: " <b> 1.14. </b> "
---

### Week 14 Objectives:

* Add automated tests and a role used only for reading the dashboard, then redeploy and keep the evidence.
* Tighten permissions so that each pipeline step has its own role.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Wrote more tests for the dashboard, the data freshness check, and the health monitor <br> - Built the dashboard reader: it reads through AssumeRole and only sees published data <br> - Redeployed and saved the check results | 28/09/2026 | 28/09/2026 | <https://docs.pytest.org/> |
| Tue | - Went over the bucket settings: private access, encryption, versioning, HTTPS only, and retention | 29/09/2026 | 29/09/2026 | <https://developer.hashicorp.com/terraform/docs> |
| Wed | - Ran the IAM permission checks and security checks and saved dated results | 30/09/2026 | 30/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html> |
| Thu | - Split separate roles for Silver, Gold, and the crawler; checked the policies with IAM Access Analyzer <br> - Took dashboard screenshots and ran the pre-handoff check | 01/10/2026 | 01/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html> |
| Fri | - After going over the bucket encryption settings, went back to AWS KMS: AWS managed keys versus customer managed keys, key policies, and the cost of KMS calls | 02/10/2026 | 02/10/2026 | <https://docs.aws.amazon.com/kms/latest/developerguide/overview.html> ||

### Week 14 Achievements:

* More automated tests, and a dashboard reader that can only read what it needs.
* Each step has its own role, so a permission problem in one step does not spill over into the others.
* This is where the IAM material from Week 3 came back. Writing a real policy is much harder than reading a sample one, especially when limiting it to the right resources.
* A second pass at KMS made the difference between AWS managed and customer managed keys clearer, but how key policies combine with IAM policies is still not fully clear to me.
