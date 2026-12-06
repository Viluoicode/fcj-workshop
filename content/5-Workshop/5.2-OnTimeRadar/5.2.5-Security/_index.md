---
title: "Dashboard, Login, and Security"
date: 2026-11-23
weight: 5
chapter: false
pre: " <b> 5.2.5. </b> "
---

## The Website

The dashboard is plain HTML, CSS, and JavaScript (about 90 KB, no build step), with Chart.js for charts. It has a light and a dark theme and also works on a phone. There are three pages:

| Page | Who sees it | What it shows |
|---|---|---|
| SLA overview | manager | on-time rate, late rate per week, per carrier, and the regions with the most late deliveries |
| Shipment lookup | customer service + manager | current status and the full timeline of one shipment |
| Needs attention | customer service + manager | late, failed-attempt, and overdue shipments, filtered by carrier and region |

![SLA overview page: on-time rate, weekly late-rate chart, late rate by carrier and by region](../../../images/5-Workshop/5.2-OnTimeRadar/overview.jpg)

*SLA overview, 19 November 2026. The signed-in email is replaced with an example address.*

![Shipment lookup in dark mode: current status and a timeline with a failed attempt and a late delivery](../../../images/5-Workshop/5.2-OnTimeRadar/lookup.jpg)

*Looking up one shipment. Blocked events are shown with the reason they did not change the status.*

![Needs attention page listing shipments that had a failed delivery attempt](../../../images/5-Workshop/5.2-OnTimeRadar/attention.jpg)

*The "needs attention" list. Clicking a row opens that shipment's timeline.*

## Login and Roles

Staff sign in through the Cognito hosted page, using the authorization code flow with PKCE, so the browser holds no client secret. The token is kept only in the open browser tab and expires after one hour. Multi-factor authentication is optional, and each person can turn it on.

| Request | No token | Token, no group | Customer service | Manager |
|---|---|---|---|---|
| `GET /shipments...` | 401 | 403 | ✅ | ✅ |
| `GET /sla/summary`, `GET /sla/trend` | 401 | 403 | 403 | ✅ |

The checks happen in two layers:

1. The API Gateway JWT authorizer stops a missing, invalid, or expired token with **401**, before any Lambda runs.
2. API Gateway cannot check Cognito groups, so the Lambda does it and returns **403** for the wrong role. A unit test fails if any read route except the health check is left without a role check.

Carrier webhooks do not use Cognito. They must send a secret in a header.

## Protecting the Website

- The web files sit in their own private S3 bucket, separate from the order data. Only CloudFront can read it, through Origin Access Control.
- CloudFront forces HTTPS and adds five security headers: Content-Security-Policy (no other site may embed the page), HSTS, X-Frame-Options, X-Content-Type-Options, and Referrer-Policy.
- Chart.js is loaded with Subresource Integrity, and every value from the API is escaped before it is shown.
- The API's CORS setting and Cognito's callback URLs accept only the CloudFront domain and localhost for local testing.

## Protecting the API and the Account

- **Throttling:** each route accepts 10 requests per second, with bursts of 20. Extra requests get 429 at the gateway, so a flood is stopped before it can run Lambdas and push up the bill. The replayer retries 429 safely, because the same payload produces the same event ID.
- **Input validation:** tracking codes, query parameters, and payload shapes are all checked, and bad input returns 400.
- **Least privilege:** every Lambda role gets only the actions it needs on this stack's resources.
- **Permissions boundary:** every role in the stack carries the same boundary. The deploy role may create or change a role only if that boundary is attached, and it is explicitly denied removing or editing the boundary. Even a stolen deploy token could not create an administrator role.
- **No long-lived keys:** GitHub Actions gets a temporary role through OIDC. The role trusts only this repository, matched by GitHub's fixed numeric owner and repository IDs, and only the approved production environment.

![Permissions tab of the shipment-sla web bucket: Block all public access is On, and the bucket policy has one statement, CloudFrontReadOnly, allowing only the cloudfront.amazonaws.com service principal](../../../images/5-Workshop/5.2-OnTimeRadar/s3-web-bpa.jpg)

*The web bucket blocks all public access; only CloudFront may read it.*

![DevTools Network tab filtered to Doc, request for the dashboard page on CloudFront: the response headers include Content-Security-Policy with frame-ancestors none, Strict-Transport-Security max-age 31536000 includeSubDomains, X-Frame-Options DENY, X-Content-Type-Options nosniff and Referrer-Policy no-referrer](../../../images/5-Workshop/5.2-OnTimeRadar/response-headers.png)

*The dashboard page's response headers in DevTools: all five security headers added by CloudFront. Request headers are collapsed so the login token is not shown.*

## Data Protection and Maintenance

On 1 December I spent a session on the things that would save me during an incident, not only the things that keep strangers out:

- **Point-in-time recovery on DynamoDB.** If something is deleted or written wrongly, I can restore the table to any second in the last 35 days.
- **Termination protection on the stack.** CloudFormation refuses to delete the stack until I turn the protection off myself. I tried this for real in the Clean Up rehearsal (5.2.7).
- **CloudWatch logs kept for 30 days** instead of 14, so there are still logs when I need to look back at last week's problem.
- **Pinned NuGet versions**, with Dependabot checking NuGet every month, so libraries do not change between two builds.

One item I know about but have not fixed: the AWS SDK for .NET v3 reached end of support on 1 June 2026. On 1 December, `dotnet list package --vulnerable` reported no published vulnerabilities. I tried the Dependabot pull request for v4 and closed it, because v4 drops `MetricDatum.TimestampUtc`, which the processor uses. I am leaving the upgrade until after 16 December so the running system is not touched while it is being graded.
