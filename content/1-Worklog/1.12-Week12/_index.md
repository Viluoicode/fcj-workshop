---
title: "Week 12 Worklog"
date: 2026-09-20
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Get to know containers and the AWS container services (ECR, ECS, Fargate).
* Compete in Day 03 of the Prove It series.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Read an introduction to containers and compared them with virtual machines | 14/09/2026 | 14/09/2026 | <https://aws.amazon.com/what-are-containers/> |
| Tue | - Read about Docker: images, containers, Dockerfiles, registries, port mapping, volumes, and environment variables | 15/09/2026 | 15/09/2026 | <https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/> |
| Wed | - Read about Amazon ECR: repositories, tags, logging in to push and pull images, and lifecycle policies | 16/09/2026 | 16/09/2026 | <https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html> |
| Thu | - Read about Amazon ECS: clusters, task definitions, tasks, services, and desired count | 17/09/2026 | 17/09/2026 | <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html> |
| Fri | - Read about AWS Fargate and compared ECS on EC2 with ECS on Fargate <br> - Sketched a simple container application to check my own understanding | 18/09/2026 | 18/09/2026 | <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html> |
| Sat | - Competed in **Day 03: OPERATE · Prove It Arena** with Team **HCM15 (Tyrex)** <br> - Did a quick review of a brand-new cloud environment and handled incidents injected partway through, under a time limit <br> - Split roles, built an Environment Map, gathered timestamped evidence, and drew a Causal Graph <br> - Completed the **Investigation Dossier** and the Final Defence <br> - Day 03 on its own did not go as well as hoped; across all three days, the team won **Most Impressive HCM Team** | 19/09/2026 | 19/09/2026 | <https://docs.cloudthinker.io/learn/workshops/prove-it/day-03-prove-it-arena> |

### Week 12 Achievements:

* Containers are lighter than virtual machines because they share the host's operating system kernel, and an image works like a mould for creating containers.
* The ECS pieces (task definition, task, service) stack on top of each other. I can picture how they relate but have not run one myself.
* Day 03 showed where the team is weak: splitting roles, managing time, and defending our conclusions when questioned.
* This closes the 12 theory weeks. The material is broad, so for many topics I am only at the "know what it is" level; I will go deeper on whatever the project needs.
