---
title: "Week 13 Worklog"
date: 2026-09-27
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

### Week 13 Objectives:

* Turn Job Market (a prototype I started on my own in late June 2026, before the internship) into a proper project by redefining the problem and scope.
* Pick a way to write the infrastructure as code so it can be rebuilt any time.
* Draw a first architecture on AWS.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Refreshed Infrastructure as Code and compared writing templates with clicking resources together in the console | 21/09/2026 | 21/09/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html> |
| Tue | - Went to the office and talked about project ideas with the other interns <br> - Read about building data pipelines on AWS | 22/09/2026 | 22/09/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html> |
| Wed | - Looked at the public APIs of four job platforms (Greenhouse, Lever, Ashby, Arbeitnow) and noted where their data differs | 23/09/2026 | 23/09/2026 | <https://developers.greenhouse.io/job-board.html> |
| Thu | - Wrote down what the project needs: daily ingestion, traceable data, knowing whether data is fresh, quality checks, analytics, and monitoring | 24/09/2026 | 24/09/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html> |
| Fri | - Sketched a Bronze, Silver, Gold layout and gave each job to an AWS service | 25/09/2026 | 25/09/2026 | <https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html> |

### Week 13 Achievements:

* The problem and scope of Project 1 are clearer, with criteria for when it counts as done.
* Went with a serverless batch design on S3, Glue, Step Functions, and Athena, because the data only needs a daily refresh and I did not want to run servers.
* The four sources return data in four different shapes, so normalising them will probably take the most work.
* There is a first architecture, but only on paper; it will certainly change once I start building.
