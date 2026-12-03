# Incident: 2026-12-03 09-08-05

All times are America/Denver (MST, UTC-7).

## Summary

Between 09:08:05 and 14:24:58 on December 3, 2026, every pizza order sent to JWT Pizza failed with an HTTP 500. The Pizza Factory, the third-party service that fulfills orders, was rejecting them. The failure was injected on purpose as a chaos test, which I had scheduled the evening before by selecting `Initiate chaos` in the Pizza Factory vendor account.

Grafana had raised an alert by 09:09, about a minute after the first failed order, and I was paged at 09:11. I did not have access to my computer between the pages and the afternoon, so the failure lasted much longer than it needed to. The incident was resolved by opening the support link that the factory included in each failed response. No code was changed or deployed.

This was a high severity incident because no pizzas could be sold for 5 hours and 17 minutes. Browsing the menu, logging in, and logging out kept working.

## Detection

The incident was detected by Grafana alerts, delivered to my phone through Grafana IRM (OnCall). The alerts recorded in Grafana IRM included:

- "Error log spike", created at 09:09
- "No pizzas sold", created at 09:14

I received pages at 09:11 and 09:17. The first failed order was at 09:08:05, so an alert was raised about a minute after the incident began, and the first page reached me about 3 minutes after it began. Simulated traffic placed an order about every 20 seconds, which gave the alerts failures to detect right away.

Detection could be faster. The alert rules are evaluated once a minute, and notifications wait another 10 seconds for grouping. Evaluating the purchase failure rule more often would shorten this. However, detection was a small part of this incident: almost all of the 5 hours and 17 minutes came after the first page.

## Impact

- **Duration:** 5 hours 17 minutes (09:08:05 to 14:24:58).
- **Orders:** All 937 orders recorded by the traffic script failed. They contained 2,691 pizzas. No order succeeded during the incident.
- **Users:** The recorded orders came from a traffic simulation using one test diner account. I did not measure whether anyone else tried to order. Any real customer would have been unable to buy a pizza.
- **Not affected:** Every menu, login, and logout request from the traffic script succeeded.

## Timeline

**December 2 (lead-up)**

- _21:51_ - Deployed the logging and metric changes listed under "Changes made".
- _21:52_ - Started the traffic simulation against production.
- _About 22:01_ - Selected `Initiate chaos` in the Pizza Factory vendor account.
- _By 22:24_ - Created 8 Grafana alert rules, routed to my phone through Grafana IRM.
- _22:26_ - Tested the alerts by sending six orders of 21 pizzas, which the factory rejects. The "Pizza purchase failures" alert reached my phone by text and phone call. This was a test and not part of the incident.

**December 3 (incident)**

- _08:09_ - Checked the traffic simulation. It had run all night with no failures apart from the alert test.
- _09:07:43_ - Last successful order before the incident.
- _09:08:05_ - **Incident began.** First order failed with HTTP 500 and the message `Failed to fulfill order at factory`.
- _09:09_ - Grafana IRM created an alert group for "Error log spike".
- _09:11_ - First page received.
- _09:14_ - Grafana IRM created an alert group for "No pizzas sold".
- _09:17_ - Second page received.
- _09:17 to 14:24_ - Orders kept failing. I did not have access to my computer, so I could not investigate.
- _About 14:24_ - Reviewed the traffic log, AWS service health, and the factory's responses. Identified the factory as the source of the failure and found the support link in its response.
- _Between 14:24:37 and 14:24:58_ - Opened the support link. It returned `Problem resolved. Pizza is back on the menu!`
- _14:24:58_ - **Incident ended.** First successful order.
- _14:27:06_ - Confirmed recovery after 8 successful orders in a row, including one of 20 pizzas.
- _14:28:42_ - Stopped the traffic simulation. All 12 orders since recovery had succeeded.

## Response

I was the only person on call. I was paged at 09:11 and again at 09:17, but I did not have access to my computer, so the diagnosis did not start until about 14:24. There was no one else to escalate to. That delay of more than 5 hours accounts for almost all of the outage.

Once that diagnosis started, it took about a minute to find the cause and resolve it. I worked with Claude Code, an AI assistant, which analyzed the traffic log and AWS status. The evidence was:

1. **Only orders were failing.** Menu, login, and logout requests still returned 200, so the service and its database were working.
2. **Our infrastructure was healthy.** ECS was running its one task, the load balancer reported it healthy, the database was available, and nothing had been deployed since the night before.
3. **The failures were fast and did not depend on order size.** They came back in under a second, even for one pizza. That ruled out a timeout or the factory's limit on large orders.
4. **The response pointed to the factory.** Each failed order returned `Failed to fulfill order at factory`, along with a `followLinkToEndChaos` link that did not appear in responses before the incident.

## Root cause

The Pizza Factory was rejecting every order sent from our vendor account. This was caused by the chaos test that I had scheduled through the factory's vendor site, not by a defect or change in JWT Pizza.

The underlying weakness is that JWT Pizza depends on a single external factory to fulfill orders. It has no retry, queue, or fallback, so when the factory rejects orders, sales stop completely.

## Resolution

I opened the support link from the factory's error response, which reported the problem to the factory and ended the failure. Orders began succeeding within about 20 seconds. I considered the incident over after 8 orders in a row succeeded.

The time to mitigate could have been far shorter. The support link was in the very first failed response at 09:08:05, so the incident could have been resolved within minutes of the first page. The biggest improvement would be being able to respond without my computer, either from my phone or by escalating to a second person.

## Prevention

There are no earlier incident reports in this repository, so I have no record of this root cause happening before.

We cannot prevent an external factory from failing, but we can shorten the outage. A similar failure should be resolved much faster if each page leads directly to the factory's response, and if unresolved pages keep escalating.

## Action items

These are proposed and have not been completed. I am responsible for all of them.

1. Write a playbook for factory failures: check the factory response, look for a support link, open it, and confirm that orders succeed.
2. Add a link to that playbook and to the factory logs in the "Pizza purchase failures" alert.
3. Make the escalation chain page repeatedly until the incident is resolved, and add a second person to it who can respond when I am away from my computer.
4. Make the factory's support link usable from Grafana logs. The link contains our factory API key, which the logger masks, so the link has to be read from the order response instead.
5. Evaluate the "Pizza purchase failures" alert more often than once a minute.

## Changes made

These changes were made on December 2, before the incident. The alerts caught the chaos, so no alert rules were changed afterward.

**Metrics** (`jwt-pizza-service`, commit `28d6d3a`)

- Added `http_responses`, which counts responses by HTTP method and status code. Previously, requests were only counted by method.

**Logging** (`jwt-pizza-service`, commit `28d6d3a`)

- The factory's full response body is now logged even when it is not valid JSON. Previously only the parsing error was logged.
- The underlying cause is now logged when the factory cannot be reached.

**Alerts** (`grafana/applyAlerts.mjs`, evaluated every minute)

| Alert                       | Condition                                                 |
| --------------------------- | --------------------------------------------------------- |
| Pizza purchase failures     | More than 0 in 2 minutes                                  |
| Pizza creation latency high | Average above 2 seconds over 2 minutes                    |
| HTTP 5xx spike              | More than 3 in 2 minutes                                  |
| Error log spike             | More than 5 in 5 minutes, ignoring 4xx errors             |
| No traffic                  | No PUT or POST requests for 5 minutes, held for 2 minutes |
| No pizzas sold              | None sold for 5 minutes, held for 1 minute                |
| CPU high                    | Above 80% for 2 minutes                                   |
| Memory high                 | Above 80% for 2 minutes                                   |

**Paging**

- Created a Grafana IRM integration and escalation chain that sends me a text, then calls 1 minute later.

**Traffic simulation** (`scripts/simulate-traffic.sh`)

- Added a script that continuously browses the menu, logs in and out, and orders pizzas. It records the full response of any failed order, which is where the support link was found.
