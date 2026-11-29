---
title: "Week 11 Worklog"
date: 2026-09-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Learn Amazon API Gateway and how it works with Lambda and EventBridge.
* Take part in Day 02 of the Prove It series.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Refreshed API basics: client/server, HTTP methods, status codes, headers, JSON | 07/09/2026 | 07/09/2026 | <https://aws.amazon.com/what-is/api/> |
| Tue | - Read about API Gateway: REST APIs and HTTP APIs, routes, stages, deployments, and Lambda integration | 08/09/2026 | 08/09/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html> |
| Wed | - Went to the office and talked about serverless architecture with the other interns <br> - Walked through how a request travels from a client through API Gateway to Lambda <br> - Looked at how EventBridge routes events to targets and how that compares with SNS and SQS | 09/09/2026 | 09/09/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html> |
| Thu | - Read about protecting an API: IAM authorization, API keys, throttling, CORS, input validation, and logging | 10/09/2026 | 10/09/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/security.html> |
| Fri | - Read about Amazon EventBridge: event buses, rules, targets, schedules <br> - Made a comparison table of EventBridge, SNS, and SQS | 11/09/2026 | 11/09/2026 | <https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html> |
| Sat | - Took part in **Day 02: INVESTIGATE · From Signal to Root Cause** with Team **HCM15 (Tyrex)** <br> - Investigated a deliberately misconfigured cloud environment without accepting the Agent's first answer <br> - Kept several hypotheses open and checked each one against evidence <br> - Built an Evidence Table and a Causal Graph and wrote the **Incident Report**; the submission scored **93.6/100** | 12/09/2026 | 12/09/2026 | <https://docs.cloudthinker.io/learn/workshops/prove-it/day-02-investigate> |

### Week 11 Achievements:

* I can picture the basic path: the client calls API Gateway, API Gateway calls Lambda, and the result goes back the same way.
* REST APIs and HTTP APIs differ in features and price. I only know this roughly and could not yet pick one for a specific case.
* EventBridge, SNS, and SQS are easy to mix up. After making the comparison table I can see better which situation each one suits.
* Day 02 scored 93.6/100. The biggest lesson: do not trust the first answer, even from an AI, until there is evidence for it.
