---
name: aion-kids
description: Help a guardian draft family screen-time agreements and prepare reviewed rule changes for AION Kids devices. Use when a guardian asks to plan screen time, review authorized AION Kids rules, or request changes to app limits, sleep schedules, or install and uninstall permissions.
---

# AION Kids

## Draft an agreement

Ask what the family wants to improve and what already works. Draft one or two changes the family can discuss, with a time, a way to end the session, the exceptions, and a review date. Distinguish what the family agrees to do from rules the device can enforce. Use the family's goals to set proposed limits.

## Prepare a device rule

Read [the rule request format](references/rule-request.md) when the guardian wants a device setting changed. Use an authorized parent PWA snapshot for the chosen child and its bound KSP phones. State the current rule, the proposed change, and which phones will be affected. A request is for one change.

Present the unsigned request for guardian review in the AION parent PWA. The guardian enters the PIN there. Keep credentials out of files, chat, and command output. If the rule revision or a binding changes, use a fresh snapshot and prepare a new request. A request's JSON output means that review is needed. Treat a saved revision and each phone's application report as separate statuses. Only report that a phone applied the rule after the PWA shows its execution receipt.
