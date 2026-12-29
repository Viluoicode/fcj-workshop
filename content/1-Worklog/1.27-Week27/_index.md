---
title: "Week 27 Worklog"
date: 2026-12-29
weight: 27
chapter: false
pre: " <b> 1.27. </b> "
---

### Week 27 Objectives:

* Finish the RDS-in-a-private-subnet topic left from Week 7.
* Start the Job Market Clean Up: turn the schedules off after the last run.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Learned how to place RDS in a private subnet: the subnet group, a security group that opens the port only to the right source, and why a database should not have a public IP. Related it to Job Market Radar's RDS Postgres; in Week 7 I read this slowly because my VPC basics were weak | 28/12/2026 | 28/12/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html> <br> <https://github.com/Viluoicode/job-market-radar> |
| Tue | - Job Market: the 01:00 run succeeded. I then started the Clean Up with step 1: turned off the three EventBridge rules (pipeline, health monitor, lock janitor) and the three Job Market Radar schedules, then checked that no execution was running and the lock table was empty <br> - The `pipeline-unhealthy` alarm went to ALARM at 11:11. This was expected: the health monitor stopped sending its metric, and the alarm treats a missing metric as unhealthy <br> - OnTime Radar is still running and will be cleaned up following part B of 5.2.7 | 29/12/2026 | 29/12/2026 | <https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html> <br> <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> |

### Week 27 Achievements:

* Before the schedules were turned off, the Job Market pipeline had 105 of 105 scheduled runs succeed, from 15 September to 28 December 2026 (UTC dates).
* Step 1 of the Clean Up is done as described in 5.1.7: no run was left half-way and the lock was released. The next steps are to save the evidence and only then run `terraform destroy`.
* The `pipeline-unhealthy` alarm also behaved as designed: once the health monitor stopped sending its metric, the alarm fired straight away instead of staying silent.
