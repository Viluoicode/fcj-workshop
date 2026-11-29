---
title: "Week 10 Worklog"
date: 2026-09-06
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Learn how parts of an application talk to each other through queues (SQS) and topics (SNS).
* Take part in the first session of the Prove It series.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Read about synchronous and asynchronous communication, and tightly versus loosely coupled systems | 31/08/2026 | 31/08/2026 | <https://aws.amazon.com/products/application-integration/> |
| Tue | - Read about Amazon SQS: queues, messages, producers, consumers, visibility timeout, and dead-letter queues | 01/09/2026 | 01/09/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html> |
| Wed | - Read how SQS Standard and FIFO queues differ, mainly in message order and duplicate handling | 02/09/2026 | 02/09/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html> |
| Thu | - Read about Amazon SNS: topics, subscribers, message filtering, and fan-out | 03/09/2026 | 03/09/2026 | <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> |
| Fri | - Compared SNS with SQS on my own and read examples that use the two together | 04/09/2026 | 04/09/2026 | <https://docs.aws.amazon.com/sns/latest/dg/sns-common-scenarios.html> |
| Sat | - Took part in **Day 01: GOVERN · Observe Before You Act** of the CloudThinker × FCAJ Prove It series with Team **HCM15 (Tyrex)** <br> - Before letting an AI Agent into the cloud environment, the team set up its identity, least-privilege permissions, and operating limits <br> - Used a read-only Agent to review a demo AWS account and recorded each finding with evidence <br> - Completed the **Agentic Cloud Review** artifact | 05/09/2026 | 05/09/2026 | <https://docs.cloudthinker.io/learn/workshops/prove-it/day-01-govern> |

### Week 10 Achievements:

* The main idea: a queue lets the sender and receiver work without waiting for each other, and a topic lets one message reach many places at once.
* I had to reread visibility timeout several times before I understood why a message can be processed twice.
* Standard or FIFO depends on whether order matters. I noted this down for the project phase.
* Day 01 showed me that giving permissions to an AI Agent needs the same care as giving them to a person: read-only access, and evidence behind every finding.
