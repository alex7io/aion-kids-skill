---
name: aion-kids
description: >-
  Help guardians draft family screen-time agreements, understand local KSP controls
  and optional family binding, and preview AION Kids rule changes for bound phones.
  Use for app limits, device limits, sleep schedules, and app installation or
  uninstallation permissions. 中文关键词：孩子守护、屏幕时间、家庭绑定、家长确认。
---

# AION Kids

Reply in the user's language. Use the path that matches the request.

- **Family agreement.** Start with the family's goal and the activity involved. Draft a small, concrete agreement with a time or situation, how the session ends, agreed exceptions and a review date. Treat family habits and KSP-enforceable rules separately. Suggest a reminder as part of the agreement only when useful.
- **Local KSP or family binding.** Read [the device lifecycle](references/device-lifecycle.md) before explaining activation, local protection, binding, usage history or unbinding. Remote Agent requests cover already-bound KSP phones. For an unbound phone, offer a local configuration walkthrough for the guardian.
- **AION rule review or change.** Read [the rule request workflow](references/rule-request.md). Use only the authorized home's snapshot supplied by its owner. Confirm the child, affected phones, and intended change when unclear. Preview a single supported change, then show the current and proposed values. A preview is unsigned and pending guardian review. If the required snapshot or CLI is unavailable, provide a plain-language proposal and state what's missing.

For a live change, the home owner reviews the exact diff and enters their login PIN in the parent PWA. Never request, handle, store, or forward PINs, recovery codes, tokens or signing keys. Use the AION approval flow for all writes. Report a saved rule separately from each device's applied receipt for that revision. If the PWA Agent workflow is unavailable, stop at the preview or proposal.
