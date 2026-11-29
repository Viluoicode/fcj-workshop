---
title: "Week 16 Worklog"
date: 2026-10-18
weight: 16
chapter: false
pre: " <b> 1.16. </b> "
---

### Week 16 Objectives:

* Go back over the Gold layer, the Glue Catalog, and Athena.
* Start the architecture diagram with AWS icons.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Went over the fact_job_posting table and cross-source duplicate removal | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/athena/latest/ug/what-is.html> |
| Tue | - Went over demand_by_role, role_opportunity, and how roles are grouped from job titles | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/athena/latest/ug/what-is.html> |
| Wed | - Went over the Glue Crawler, Data Catalog, Athena workgroup, and its scan limit <br> - Ran the analysis queries in sql/athena_analysis.sql | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/athena/latest/ug/what-is.html> |
| Thu | - Listed the services, data flows, and control flows to draw, then started the diagram in draw.io | 15/10/2026 | 15/10/2026 | |
| Fri | - Looked into how to maintain the project after deployment: where to look when a run fails, how to rerun a failed day, and how to clean up old data <br> - Read the Operational Excellence part of AWS Well-Architected for reference | 16/10/2026 | 16/10/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/welcome.html> ||

### Week 16 Achievements:

* Back on top of the three Gold tables and how Athena only reads partitions that have been published.
* The scan limit on the workgroup made me less worried about cost while trying out queries.
* The architecture diagram (docs/diagrams/AWS architecture.drawio) has its outline but is not detailed yet.
* Started thinking about maintaining the project over time, not just getting it deployed. There is no clear process yet; so far I only have notes on what to do when a run fails.
