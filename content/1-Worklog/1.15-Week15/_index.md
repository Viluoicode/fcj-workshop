---
title: "Week 15 Worklog"
date: 2026-10-11
weight: 15
chapter: false
pre: " <b> 1.15. </b> "
---

### Week 15 Objectives:

* Go back over the Silver layer built earlier and write it up: how postings are identified, how their lifecycle is tracked, and how data quality is checked.
* Attend the AWS event on 8 October.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Went over the standard Silver fields, how a stable job_id is built, and the dedup_hash that spots the same posting across sources | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html> |
| Tue | - Went over duplicate removal within one source, timestamp normalisation, and required-field checks | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html> |
| Wed | - Went over lifecycle tracking: first_seen_at, last_seen_at, the active flag, and the reason for a status change | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html> |
| Thu | - Attended AWS for Software & Financial Services Companies Day and joined the Track B workshop on Kiro and Amazon Bedrock AgentCore | 08/10/2026 | 08/10/2026 | <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html> |
| Fri | - Went over the seven Silver quality rules, and the rule that the "latest" pointer only moves after the checks pass | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html> |

### Week 15 Achievements:

* Better notes on how Silver identifies postings, tracks their lifecycle, and checks quality.
* Going back over it, cross-source duplicate detection looks like the easiest place to get wrong, since the same posting can have a slightly different title or location on each site.
* At the event, the talk about data needing to be clean and governed before it goes to AI was close to what I am doing in the Silver layer.
