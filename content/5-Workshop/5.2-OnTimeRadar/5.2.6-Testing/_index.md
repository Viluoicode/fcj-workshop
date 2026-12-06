---
title: "Monitoring and Testing"
date: 2026-11-23
weight: 6
chapter: false
pre: " <b> 5.2.6. </b> "
---

## Alarms

| Alarm | Fires when | Why it is built this way |
|---|---|---|
| `LateDeliveryAlarm` | late deliveries are 20% or more of deliveries in 2 of 3 consecutive 15-minute windows, counting only windows with at least 10 deliveries | The first version fired on "5 late per hour" and flipped three times in one morning as traffic grew (see 5.2.8). A rate that must last is quieter and still catches real problems |
| `DlqAlarm` | the dead-letter queue holds at least one message | A message that failed five times needs a person to look at it |

Both alarms email through SNS, once when they go to ALARM and once when they return to OK. The late-delivery email links to the "needs attention" page. The trade-off is that a real problem is reported after about 30–45 minutes instead of at once.

All Lambda logs are kept in CloudWatch Logs for 30 days.

![CloudWatch alarm list filtered by shipment-sla: LateDeliveryAlarm with condition late delivery rate at least 20 percent for 2 datapoints within 45 minutes, and DlqAlarm with condition at least 1 visible message, both OK](../../../images/5-Workshop/5.2-OnTimeRadar/cloudwatch-alarms.jpg)

*The two alarms of OnTime Radar and their conditions.*

![Email from AWS Notifications on 16 November 2026: the shipment-sla-LateDeliveryAlarm moved from OK to ALARM because 5 shipments were late within one hour, threshold 5.0 for 1 period of 3600 seconds; the account ID is hidden](../../../images/5-Workshop/5.2-OnTimeRadar/alarm-email.jpg)

*A real alert email from 16 November 2026, sent by the **first version** of the alarm, which fired on 5 or more late shipments in an hour. A raw count like this fires even at low traffic, so on 19 November I changed it to the sustained late rate over 2 of 3 periods shown in the table above. The account ID is hidden.*

## Daily Check

One read-only command checks the whole system in about 40 seconds:

```powershell
.\tools\daily-check.ps1 -SaveTo docs\evidence
```

Result on 23 November 2026 at 18:16:

| # | Check | Result |
|---|---|---|
| 1 | CloudFormation stack | `UPDATE_COMPLETE` |
| 2 | Replayer schedule | `ENABLED` |
| 3 | Replayer in the last hour | 4 runs, 404 events sent, 0 failed; 13,580 of 98,202 orders replayed |
| 4 | Lambda in the last 24 hours | 0 errors, 0 throttles |
| 5 | SQS and DLQ | 0 waiting, DLQ 0 |
| 6 | Event lake today | 688 files in `events/dt=2026-11-23/` |
| 7 | CloudWatch alarms | both OK |
| 8 | API | `/health` 200, report without token 401 |
| 9 | Website | HTTP 200, 4 of the 4 security headers this command checks (for Referrer-Policy see 5.2.5) |
| 10 | Alert email | 1 confirmed subscription |

Every check passed. The command prints 11 lines because check 3 takes two. The latest run, at 12:51 on 6 December, still passed all 11 lines: 4 replayer runs in one hour with 414 events and 0 failed, 37,460 of 98,202 orders replayed, 493 files in that day's event lake, DLQ 0.

## Two Weeks of Real Operation

From 16 November to the end of 1 December (UTC), I let the replayer run every 15 minutes and then counted the results with Athena, CloudWatch, and the replayer logs, reading only and changing nothing:

- All 16 of 16 days had data, with 1,510 replayer runs in total. The system received 29,460 shipments with 147,872 events, and 28,839 of those shipments were delivered.
- Lambda ran about 190 thousand times with no errors. The dead-letter queue held no message the whole time.
- The event lake holds 147,872 rows for exactly 147,872 distinct event IDs, so no event was written twice. No shipment had Delivered applied twice either.
- Out of 167,999 requests, the API returned 102 errors of 5xx, all on the first two days: 55 on the first replayer run on 16 November and 47 in the burst test of 80 requests on 20 November. That was while the account was still limited to 10 concurrent Lambdas (see 5.2.8). There has been no 5xx since 21 November.
- 1,075 of 28,839 shipments were delivered late, or 3.73%. This is the rate for the orders replayed so far, not the late rate of the whole Olist dataset (6.77%), because the replayer goes in order of purchase date.

## The Alarm Found Black Friday 2017 on Its Own

My favourite example is one I did not set up. The replayer sends Olist orders in order of purchase date, and in early December it reached Black Friday week of 2017. On 24 November 2017 alone there were 996 orders, against about 210 on a normal day. Orders bought that week were 17.7% late, compared with 2.5–5% in the weeks before.

As those orders were delivered, the late rate by processing day climbed: 4.8% on 3 December, then 9.8%, 17.4%, and 22.7% on 6 December. `LateDeliveryAlarm` went to ALARM and sent an email without me doing anything. Delivery dates and promised dates are real Olist data, but the carriers are simulated, so the only conclusion I can draw is that the system caught a real wave of late deliveries, not that any particular carrier was late.

The example also showed me a weakness of the alarm, which I note in 5.2.8: between 4 and 6 December it went to ALARM 19 times and back to OK 19 times.

## Automated Tests

`dotnet test` runs 242 tests (167 in Core, 75 in Service; all passed on 30 November) without AWS or Docker:

- **Core:** the status rules, the three adapters, and the simulator.
- **Service:** the real API, processor, and store code, running against small in-memory fakes of DynamoDB, SQS, S3, and Athena. A fake throws an error for any call it does not understand, so a code change cannot silently bypass it.

To prove the tests catch real mistakes, I broke the code on purpose in three risky places and checked that the tests failed (mutation testing):

| Area | Deliberate bug | Result |
|---|---|---|
| Store | treat any failed condition as a duplicate | test fails |
| Processor | ignore the FIFO rule after a failure in a batch | 2 tests fail |
| Authorization | remove the role check from `/sla/trend` | 2 tests fail |

GitHub Actions runs the build, the tests, and `sam validate --lint` on every push.

## Chaos Test Against the Deployed API

This test sends deliberately messy traffic to the real API and compares the final state with an answer key generated separately. I first ran it on 23 November. Reading the result again, I saw that every copy had arrived within 5 minutes and been dropped by SQS, so the DynamoDB layer had not been exercised on AWS. On 24 November I therefore added a last phase: 50 copies resent after more than 5 minutes.

| Item | 23 Nov, 11:42 UTC | 24 Nov, 12:12 UTC |
|---|---|---|
| Shipments / distinct events | 87 / 480 | 92 / 518 |
| Webhooks sent, including broken payloads | 2,375 (24 broken) | 2,533 (25 broken) |
| Average copies per event | about 4.9 | about 4.8 |
| Accepted (202) / rejected (400) | 2,351 / 24 | 2,508 / 25 |
| Copies resent after 5 minutes and stopped by DynamoDB | not part of this run | 50 / 50 |
| History items in DynamoDB | 480, one per event | 518, one per event |
| Differences from the answer key | **0** | **0** |
| DLQ before → after | 0 → 0 | 0 → 0 |
| Time from receive to processed, p50 / p95 / max | 17 / 40 / 192 ms | 17 / 42 / 519 ms |

One run before that, at 11:42 UTC on 24 November, **did not pass**: DynamoDB recognised only 41 of the 50 resent copies as duplicates, and 6 webhooks were refused with status 429 after all retries. The state and history still matched the answer key, so I read the logs before drawing a conclusion. The fault was in the test tool. Sending paused for about 5 minutes mid-run (cause not confirmed, possibly the laptop going to sleep), and the tool then sent in a burst to catch up, exceeding the API Gateway limit. It also counted the 5 minutes from the first copy instead of the last one, so 9 resent copies fell into a new SQS deduplication window and were dropped before reaching DynamoDB. I fixed both and ran the test again at 12:12.

The test data used `DEMO` tracking codes, so it does not affect the SLA reports.

## Demo Script

`tools/demo.ps1` walks through five scenes, each showing one customer problem and how the system answers it:

| Scene | Problem | What the system shows |
|---|---|---|
| 1 | every carrier has its own format | 3 different webhooks become the same status |
| 2 | duplicates and wrong order | 8 webhooks still end at `Delivered`; duplicates dropped, old ones `Stale`, backwards ones `Rejected` |
| 3 | customer service opens several sites | one API call returns a whole real timeline |
| 4 | late parcels found only after complaints | late orders → alarm → email within minutes |
| 5 | carriers chosen by feel | on-time rate per carrier and region from Athena |

