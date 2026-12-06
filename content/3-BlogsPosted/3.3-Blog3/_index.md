---
title: "Already delivered, so why does the system say out for delivery? Handling duplicate and out-of-order events with SQS FIFO + DynamoDB"
menuTitle: "Blog 3"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

| | |
|---|---|
| **Published** | 29 November 2026 |
| **Link on AWS Study Group** | [Read the post on AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2353644462067179/) |
| **Type** | Original post on how OnTime Radar (section 5.2) handles duplicate and out-of-order webhooks |

## What the post is about

The post opens with a situation anyone can picture: "Delivered" arrives first, and a delayed "Out for delivery" arrives after it. If the system simply keeps whatever came last, the order goes back to "Out for delivery" although the customer already has the parcel. The post describes how OnTime Radar avoids this with SQS FIFO and DynamoDB, what I was able to verify, and what the system still cannot do. It also says up front that the webhooks use a simulated format and are replayed by the Replayer; no real carrier is connected.

## Key points

**1. FIFO is only the first filter.** Each shipment is one message group, so events of the same shipment are handled one after another, and copies sent within 5 minutes are dropped in the queue. A copy sent after 5 minutes still gets through, and FIFO keeps the order in which messages reach the queue, not the order in which things happened.

**2. DynamoDB stops the rest.** Every event has a fixed ID hashed from the carrier, tracking code, raw status, and time of occurrence. The history record is written only if that ID does not exist yet, in the same transaction as the current state. The state also carries a version number so that two writers cannot overwrite each other; that is a safety net, not the deduplication mechanism.

**3. Business rules decide out-of-order events.** An event older than the latest applied one is marked Stale, and one that moves backwards or arrives after the shipment is finished is marked Rejected. Both stay in the history without changing the state. The image shows one test shipment: three older events arriving after "Delivered" became Stale, and the final state is still Delivered.

![Image from the post: history of one simulated shipment in DynamoDB, sorted by processing time (UTC); the three events that arrived after Delivered are all Stale](../../images/3-BlogsPosted/chaos-out-of-order.png)

**4. Verified by tests with known answers.** Besides unit tests, I ran 100 different arrival orders of the same set of events, and the final state always matched. In the AWS test run at 12:12 UTC on 24 November, 518 simulated events were sent about 4.8 times each; the result was exactly 518 history records and no mismatches. I then resent 50 copies after more than 5 minutes, and DynamoDB recognised all 50 as duplicates. An earlier run at 11:42 UTC did not pass (41 of 50) because the test tool sent in a burst and measured the 5 minutes wrongly, while the data still matched the answers; I fixed the tool before running again. This detail is not in the post and is described in section 5.2.6.

![Processor log from 24 November: 50 Duplicate lines, the copies resent when FIFO could no longer drop them](../../images/3-BlogsPosted/chaos-duplicate-log.png)

**5. An incident in operation.** Between 16 and 24 November, 13 of 798 Replayer runs had one webhook rejected by API Gateway with status 429 on all 5 attempts, because of the limit of 10 requests per second I set on each route. The Replayer kept its position and the next run resent the whole group of orders. As a result, 11 webhooks arrived after a newer event and were stored only as Stale. At the end of that period the event lake held 78,397 rows for exactly 78,397 event IDs.

**6. What is still missing.** When two events share the same timestamp, the result still depends on arrival order. A promised delivery date that appears only in a late event is lost. If the Processor stops after writing to DynamoDB but before writing to S3, that event is missing from the analytics data. The system also does not keep the original payload yet or verify a separate signature for each carrier.

## What I learned from writing it

After this project, I no longer assume that an event arrives exactly once and in the right order. A queue filters a lot, but it does not replace checks at the data layer: deduplication needs a stable ID for each occurrence, and handling out-of-order events needs rules that compare when things happened. I also found that writing down a system's limits matters as much as showing off results, and that instead of believing my code is right, I should have a test that proves it.
