---
title: "Blogs Posted"
date: 2026-11-27
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

The posts below were published on [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) during the internship.

### [Blog 1 - "It works on my machine": lessons from moving a project to AWS](3.1-blog1/)

Times when code that ran fine locally failed on AWS in the Job Market project: IAM blocking a Spark marker file, different PySpark versions on my laptop and on Glue, and time zones. I picked this topic because beginners hit these problems often, yet they are rarely written about.

### [Blog 2 - Terraform or AWS SAM? Notes from using both](3.2-blog2/)

A comparison of Terraform (Job Market) and AWS SAM (OnTime Radar) from real use: how state is kept, `terraform plan`, the 40-resource SAM stack, a `.gitignore` mistake that nearly leaked a secret, and turning schedules off for the first deployment. I picked the topic because "which tool should I use" is a common question for people new to infrastructure as code.

### [Blog 3 - Already delivered, so why does the system say out for delivery? Handling duplicate and out-of-order events with SQS FIFO + DynamoDB](3.3-blog3/)

How OnTime Radar keeps the right shipment status when webhooks are duplicated or arrive out of order: SQS FIFO filters first, DynamoDB stops the rest, and business rules decide which events apply. The post includes test results from AWS and the limits that remain. I picked the topic because any system that receives external events can run into it.

