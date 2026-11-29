---
title: "Week 3 Worklog"
date: 2026-07-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Learn IAM, since almost every AWS service depends on access permissions.
* Get clear on the difference between users, groups, roles, and policies.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Went to the office and rewatched two recordings of earlier events on the **AWS Study Group** YouTube channel <br> - Went back through the learning material shared on Notion and noted the parts about IAM | 13/07/2026 | 13/07/2026 | |
| Tue | - Read about authentication and authorization, IAM users, and user groups | 14/07/2026 | 14/07/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> |
| Wed | - Read how a JSON IAM policy is put together (Effect, Action, Resource, Condition) and tried reading a few sample policies from the docs | 15/07/2026 | 15/07/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html> |
| Thu | - Read about IAM roles and temporary credentials and noted how a role differs from a user | 16/07/2026 | 16/07/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> |
| Fri | - Read the best-practice page: least privilege, MFA, password policy, and handling access keys | 17/07/2026 | 17/07/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |

### Week 3 Achievements:

* The split makes sense now: users are for people, roles are for services or anyone needing temporary access, and policies hold the actual permissions.
* I can follow simple policies. When a policy has Conditions or several overlapping statements, I still need the docs open.
* I see why a role is better than keeping a long-lived access key in code.
* My notes from the videos and Notion gave me a list of topics for the following weeks.
