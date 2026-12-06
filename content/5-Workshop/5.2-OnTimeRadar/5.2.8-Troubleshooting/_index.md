---
title: "Troubleshooting and Future Work"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 5.2.8. </b> "
---

This page tells the story of the problems that came up while building and running OnTime Radar. The commit hashes belong to the ontime-radar repository.

## The three problems I remember best

### The API answered 503 once real traffic arrived

When the Olist replay started, API Gateway answered some webhooks with 503. A new AWS account can run only 10 Lambdas at the same time, and the processor opened one more instance for each shipment group, so it took all 10 and left nothing for the API.

I limited the processor to 2 concurrent instances (commit e835dd5, 16 November) to leave room for the API. I then asked for a higher quota, and on 2 December AWS raised the limit from 10 to 1,000. I have not rerun the burst test of 80 requests since then, so there is no new measurement for that case yet.

### The late-delivery alarm kept flipping

The first alarm fired at 5 or more late deliveries in an hour. With about 80 deliveries an hour, it went off three times in one morning. The number 5 is fixed, so any busy hour looked like an incident.

I changed it to a late rate: it fires only when 20% or more of deliveries are late in 2 of 3 consecutive 15-minute windows, counting only windows with at least 10 deliveries. It also sends an email when the problem is over (commit b6c2dfa, 19 November).

### A file with a secret nearly went to GitHub

The SAM configuration file holds the webhook secret and was listed in .gitignore, yet git still showed it as untracked. I had put a comment right after the file name on the same line. Git does not treat that as a comment but as part of the file name, so the line never matched. Moving the comment to its own line fixed it (commit d77358c, 16 November).

## Other problems

| Problem | What I did | Commit |
|---|---|---|
| The first OIDC deployment was denied, because GitHub's token now includes the owner and repository IDs while the trust policy compared names only | Match the fixed IDs; a new repository with the same name cannot use the role either | 01b4e9c (20/11) |
| When a few webhooks in a run failed, the replay cursor still moved on, so those orders were never sent again | The cursor moves only when no temporary failure is left; resending is safe because duplicates are dropped | 81576a1 (20/11) |
| Payloads with the wrong structure made the API return 500, and a carrier keeps retrying a 500 | Every adapter checks the structure first and returns 400, with 7 regression tests | ac243b0 (23/11) |

## Known Limitations

| Limitation | Effect today | Possible fix |
|---|---|---|
| **R1:** two events with exactly the same timestamp; the one that arrives later wins | 0 shipments affected: the replay data never has equal timestamps | Break ties with a fixed order (status rank, then source code) |
| **R2:** a promised date sent only on an event that arrives late is lost, so the shipment is not counted in the on-time rate | 0 shipments affected: the replayer sends the promised date on every webhook | Let a late-arriving event fill empty fields without changing the status |
| The late-delivery alarm uses 15-minute periods with only about 20 deliveries each | When the late rate hovers around the 20% threshold, the alarm flips back and forth: between 4 and 6 December it went to ALARM 19 times, each time with an email. It costs nothing extra | Use 1-hour periods, or send email only on entering ALARM |
| DynamoDB and S3 are not written in one transaction | If the Lambda stops between the two writes, the event is missing from Athena. Lookups and alarms are not affected | Write the lake from DynamoDB Streams |
| Lateness compares the UTC date with the promised date | 280 of 96,470 orders (0.29 percentage points) are counted late although they arrived in the evening of the promised day in Brazil | Compare in the delivery region's time zone |
| Carriers, tracking codes, and in-transit steps are simulated | Failed-attempt rates do not reflect real carriers | Connect real carrier APIs |
| The data is from Brazil | Regions are Brazilian states, not Vietnamese provinces | Use Vietnamese order data when available |

Each R1/R2 gap has a test named `Known_gap_...` that records today's behaviour, so fixing the rule forces the test to change too.

Two findings from my own review were closed on 24 November (commit 97a052e): an Athena query is stopped when it times out or its request is cancelled, and results under `athena-results/` expire after 7 days.

## Future Work

If I continue, I want to take OnTime Radar from a demo to something a real shop can use. The three directions I find most worthwhile:

1. **Several shops on one system (multi-tenant).** Add a `tenantId` to the DynamoDB keys and separate Cognito per shop, so one system can serve many stores without their data mixing.
2. **Adapters for real carriers.** Write adapters for GHN, GHTK, Viettel Post, J&T, and SPX. The architecture already keeps one adapter per carrier, so most of the work is reading their API documentation.
3. **COD reconciliation or early warnings to buyers.** Match cash-on-delivery payments against delivered orders, or message the buyer through Zalo ZNS or SMS when an order is about to be late, before they have to ask.

Some technical work also remains: a separate secret per carrier or HMAC-signed webhooks stored in Secrets Manager, narrower IAM permissions for the API, processor, and replayer, writing the event lake from DynamoDB Streams, and upgrading the AWS SDK to v4.
