---
title: "Week 23 Worklog"
date: 2026-12-06
weight: 23
chapter: false
pre: " <b> 1.23. </b> "
---

### Week 23 Objectives:

* OnTime Radar: harden operations (data recovery, protection against accidental deletion, log retention) and rehearse the Clean Up on a temporary stack.
* Job Market: measure the cost again after removing the crawler, and update the Workshop to match the running system.
* Job Market Radar: make CV matching stable and faster.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Job Market: measured 5 runs again after removing the crawler (about USD 0.084 per run) and checked them against Cost Explorer; updated the Workshop because Gold now has six tables, and added check commands to the lab and Clean Up <br> - Job Market Radar: limited CV matching to 200 a day with DynamoDB, reduced cold starts, read level, country, and years of experience from a CV, and redesigned the home page | 30/11/2026 | 30/11/2026 | <https://github.com/Viluoicode/Job-Market-Pipeline-cloud> <br> <https://github.com/Viluoicode/job-market-radar> <br> <https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html> |
| Tue | - OnTime Radar: kept CloudWatch logs for 30 days, enabled point-in-time recovery on DynamoDB, pinned NuGet versions with Dependabot watching them; deployed through GitHub Actions with an approval step <br> - Job Market Radar: fixed the loader so postings missing from a load are closed, fixed CV matching to use title and skills; recorded the demo video | 01/12/2026 | 01/12/2026 | <https://github.com/Viluoicode/ontime-radar> <br> <https://github.com/Viluoicode/job-market-radar> <br> <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Point-in-time-recovery.html> |
| Wed | - OnTime Radar: rehearsed the Clean Up on the temporary stack `shipment-sla-test` in us-east-1: built in 4 min 57 s, deletion refused while termination protection was on, deleted in 3 min 55 s, and all 16 resource types left at 0 <br> - Added the operating results for 16 November – 1 December to the README; AWS raised the Lambda quota from 10 to 1,000 | 02/12/2026 | 02/12/2026 | <https://github.com/Viluoicode/ontime-radar> <br> <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-protect-stacks.html> |
| Thu | | 03/12/2026 | 03/12/2026 | |
| Fri | - OnTime Radar: `LateDeliveryAlarm` went to ALARM at 12:26 when the replayer reached Black Friday week of 2017; I looked into the late rate and the alarm history | 04/12/2026 | 04/12/2026 | <https://github.com/Viluoicode/ontime-radar> <br> <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| Sat | - Attended the AWS re:Invent 2026 Watch & Build Party at the AWS office; competed in Build Time, building a full-stack web shop with Kiro and AgentWorks in 90 minutes (see 4.4) | 05/12/2026 | 05/12/2026 | <https://kiro.dev/docs/> |

### Week 23 Achievements:

* OnTime Radar can now restore its table to any second in the last 35 days, and the stack cannot be deleted by mistake while protection is on.
* The Clean Up rehearsal gave me proof that the template really deletes cleanly, not just instructions on paper. The real system passed 11 of 11 checks before and after.
* Job Market's Glue cost without the crawler is about USD 2.5 per month, higher than the USD 2 I had estimated. The lesson is to measure estimates again instead of keeping them.
* The alarm caught the wave of late deliveries in Black Friday week 2017 on real data. I also saw it flip back and forth because the 15-minute period is short, and recorded that as a limitation.
