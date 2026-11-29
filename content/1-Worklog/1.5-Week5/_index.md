---
title: "Week 5 Worklog"
date: 2026-08-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Learn Amazon S3 and how data in a bucket is protected.
* Install the AWS CLI and start working from the command line instead of only the console.

### Tasks completed this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Read about object storage and the S3 basics: buckets, objects, keys, prefixes, Regions | 27/07/2026 | 27/07/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> |
| Tue | - Read about S3 access control: Block Public Access, bucket policies, and IAM policies <br> - Read about server-side encryption (SSE-S3 and SSE-KMS), which led me to read about AWS KMS | 28/07/2026 | 28/07/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html> <br> <https://docs.aws.amazon.com/kms/latest/developerguide/overview.html> |
| Wed | - Read about versioning, storage classes, and lifecycle rules | 29/07/2026 | 29/07/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html> |
| Thu | - Installed the AWS CLI and set up credentials, profiles, and a default Region | 30/07/2026 | 30/07/2026 | <https://docs.aws.amazon.com/cli/latest/userguide/getting-started-quickstart.html> |
| Fri | - Tried `aws sts get-caller-identity`, `aws configure list`, `aws s3 ls`, `aws s3 cp`, and `aws s3 sync` | 31/07/2026 | 31/07/2026 | <https://docs.aws.amazon.com/cli/latest/reference/s3/> |

### Week 5 Achievements:

* S3 has no real folders; what the console shows as a folder is just part of the object key.
* Block Public Access should stay on, and access should only be opened through a policy when it is really needed.
* KMS is the part I have not got yet. I understand that SSE-KMS uses a key managed by KMS, but I am not sure how key policies and IAM policies work together, or when SSE-KMS is worth it over SSE-S3. I will come back to it.
* The CLI is set up and the basic S3 commands work. `aws sts get-caller-identity` is a handy check that I am in the right account before running anything else.
