---
title: "Terraform or AWS SAM? Notes from using both"
menuTitle: "Blog 2"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

| | |
|---|---|
| **Published** | 28 November 2026 |
| **Link on AWS Study Group** | [Read the post on AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2352287608869531/) |
| **Type** | Original post comparing the two infrastructure-as-code tools I used in Job Market (section 5.1) and OnTime Radar (section 5.2) |

## What the post is about

My two projects use different tools to define infrastructure as code: Terraform for the Job Market data pipeline, and AWS SAM for the OnTime Radar serverless backend. The post does not try to crown a winner. It describes the differences I ran into in practice, so that people new to AWS have one more point of view before they choose.

## Key points

**1. The difference is who keeps the state.** Terraform records every resource in a state file, so I created a separate S3 bucket for it by hand and kept it outside the stack, so that `terraform destroy` can never delete its own state. State locking uses `use_lockfile` directly on S3, with no DynamoDB table. With SAM, CloudFormation keeps the state and there is no file to manage.

**2. Terraform is strong at previewing changes.** `terraform plan` lists every resource about to be created or changed, which means everything about to start costing money. While preparing the image for the post I ran plan again: Terraform refreshed 81 resources and reported no changes, so the resources Terraform manages still match the code.

![Rendered from real output: the S3 backend block with use_lockfile and a terraform plan result showing No changes; no account ID appears in the image](../../images/3-BlogsPosted/terraform-plan.png)

**3. SAM is more compact.** My template declares 29 resources and the stack holds 40. SAM generates the difference, including the IAM roles and permissions for the Lambda functions. `sam deploy --guided` asks for parameters the first time and saves them in `samconfig.toml`.

![Resources tab of the shipment-sla CloudFormation stack with 40 resources; the account ID is hidden](../../images/5-Workshop/5.2-OnTimeRadar/cfn-resources.jpg)

**4. The surprises.** A comment written on the same line as a file name in `.gitignore` made the pattern never match, and a file holding a secret nearly went to GitHub. CloudFormation cannot delete a bucket that still holds objects, so emptying the buckets has to be part of the cleanup plan (I have not deleted the stack; the project is still running). In both projects the first deployment had its schedule turned off (`enable_schedule = false` and `ReplayState = DISABLED`) until a manual run had been checked.

**5. Automated deployment does not depend on the tool.** OnTime Radar has deployed through GitHub Actions with OIDC and an approval step since 20 November, while Job Market CI still stops at tests, `terraform validate`, and Checkov. Terraform can do the same; I simply built it for OnTime Radar first.

![A deploy run on GitHub Actions: test, wait for approval on the production environment, then deploy](../../images/5-Workshop/5.2-OnTimeRadar/gha-deploy-approval.jpg)

## What I learned from writing it

Putting the two projects side by side showed me that most of the difference is not syntax but how each tool keeps state and lets you preview changes. Writing also made me name habits I already had, such as turning schedules off for the first deployment, and admit that `.gitignore` is only the last line of defence: in the long run, secrets belong in Secrets Manager or SSM Parameter Store. What matters most is writing infrastructure as code from day one; which tool you pick comes second.
