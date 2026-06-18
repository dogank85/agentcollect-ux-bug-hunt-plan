# PLAN.md — AgentCollect UX Bug Hunt From PostHog Replays

## Goal

Automatically catch likely UX bugs in AgentCollect from PostHog session replays before a debtor or client reports them.

I would not start with a generic "rage click = bug" alert. PostHog signals are clues, not proof. The detector should compare real user friction against expected AgentCollect behavior, then produce a small evidence packet for human review.

## Product Surfaces

I would separate the product into surfaces first, because the same replay signal means different things in different places:

- **Debtor payment page** — highest severity when a user cannot pay, cannot reach checkout, or payment state does not change.
- **Debtor dispute page** — high severity when a user cannot submit a dispute, cannot understand why submission is blocked, or abandons after trying.
- **Client case management** — medium to high severity when a client action appears to work but the case state does not change.
- **Client reports/imports** — medium severity unless it blocks recovery work, hides critical reporting, or breaks imports.

The anchor bug I would plan around is a debtor dispute flow: the user reaches `Reply / Submit dispute`, clicks repeatedly, gets no visible response or explanation, and leaves. That is only a bug if the expected behavior says the debtor should be able to submit, should see validation, or should see a clear reason why the button is disabled.

## Signals I Would Start From

I would start with general friction signals that can catch bugs I did not predict:

- repeated clicks on the same element
- rage clicks
- dead clicks
- clicking a disabled control repeatedly
- action click followed by no route change, UI change, semantic event, or backend state change
- page leave shortly after an important action attempt
- long pause after a click
- repeated back-and-forth navigation
- form validation loops
- 404 or blank page after navigation
- exception after interaction, when available

I would not rely only on `$exception` or `$dead_click`, because those are often incomplete in real replay data. Autocaptured clicks, rage clicks, page leaves, route changes, and conversion/state events are more important.

## Expected-Behavior Ground Truth

The hard part is deciding whether the behavior is actually broken or intended. I would check each suspicious replay against expected behavior from:

- product specs or design notes
- frontend route/action definitions
- semantic PostHog events such as `payment_started`, `payment_succeeded`, `dispute_submitted`, `case_updated`, `report_exported`
- backend state transitions such as payment created, dispute submitted, case status changed, import processed, report exported
- successful-session baselines for the same surface and persona

The core rule:

> suspicious behavior + missing expected state change + repeated pattern across sessions = likely UX bug.

Example: five clicks on `Reply / Submit dispute` is not automatically a bug. It becomes a strong bug signal if no submit event fires, no validation appears, no state changes, and similar sessions abandon.

## Detection Approach

1. **Normalize sessions by surface and persona.** Split debtor payment, debtor dispute, client case management, and client reports/imports.
2. **Extract interaction windows.** Look at the 30-90 seconds around important actions: pay, confirm payment, submit dispute, update case, upload/process import, export report.
3. **Score friction signals.** Add weight for repeated clicks, rage clicks, dead clicks, disabled-control clicks, long pauses, errors, loops, and abandonment after interaction.
4. **Check expected state change.** Look for route changes, visible UI state changes, semantic events, or backend state transitions that should follow the action.
5. **Compare with successful sessions.** If healthy sessions show a clear next state and suspicious sessions do not, confidence increases.
6. **Cluster repeated patterns.** One odd session is a clue; repeated similar friction across users or accounts is a product bug candidate.
7. **Emit a finding, not a fix.** The detector should flag likely broken UX with evidence and a suggested human check.

## Finding Output

Each finding should be small enough for a product engineer to inspect quickly:

- affected surface
- suspected UX bug
- severity
- signal or signals that fired
- short event sequence
- replay links
- expected behavior that appears missing
- confidence
- suggested next human check

Example output:

```text
Surface: Debtor dispute page
Severity: High
Signal: repeated disabled-button clicks + abandon-after-interaction
Reason: Users click "Reply / Submit dispute" five times, no submit event or validation appears, and they leave without converting.
Expected behavior to verify: submit should be enabled after required text, or the page should show why it is blocked.
```

## Severity

I would rank severity by product and business impact:

- **High:** blocks debtor payment, blocks dispute submission, sends user to a broken page, or creates no visible result after a critical action.
- **Medium:** blocks client case work, imports, exports, or reporting needed for recovery operations.
- **Low:** confusing interaction where users eventually succeed, or isolated friction without repeated evidence.

This avoids treating every rage click equally.

## AI Use

I would use AI lightly, after reducing and masking the data. AI can help summarize event sequences, cluster similar friction patterns, and draft a plain-English finding. It should not see raw replay video or debtor PII, and it should not decide alone whether something is broken.

The final decision should be grounded in expected behavior and evidence from events, route changes, state changes, and repeated replay patterns.

## Privacy

Debtor payment and dispute sessions can include sensitive data. Before using AI or storing findings, I would:

- mask names, emails, phone numbers, invoice numbers, account identifiers, payment details, and typed text
- avoid sending raw replay video or screenshots to a third-party LLM
- use masked event summaries for AI-assisted clustering
- keep replay access limited to the team that needs it
- retain only the minimum evidence needed to debug the issue

## Questions I Would Ask

1. **Where is expected behavior defined for each critical flow?**
   - Why it matters: I need to know whether a click doing nothing is broken or intentionally blocked.
   - Default assumption if unanswered: infer expected behavior from routes, semantic events, backend state changes, and successful sessions.
   - What changes if answered: with specs or state diagrams, the detector can be stricter and produce fewer false positives.

2. **Which PostHog events are semantic and which are only autocaptured?**
   - Why it matters: semantic events make it much easier to verify that an action caused the intended state change.
   - Default assumption if unanswered: use autocapture, rage clicks, page views, page leaves, and available route/status metadata.
   - What changes if answered: with semantic events, I would build stronger action-to-outcome checks for payment, dispute, case update, import, and report/export flows.

3. **What counts as conversion or success for each surface?**
   - Why it matters: abandonment is only meaningful if I know what success should have looked like.
   - Default assumption if unanswered: payment success page, dispute submitted page/event, case updated event, import processed event, report exported event.
   - What changes if answered: severity and confidence can be tied to business impact rather than generic session friction.

4. **What replay fields are masked today?**
   - Why it matters: debtor replays can contain PII or payment-sensitive data.
   - Default assumption if unanswered: treat all debtor replay text and screenshots as sensitive and use event summaries only.
   - What changes if answered: if masking is already strong, more replay context can be used internally; if not, the first work item is privacy hardening.

5. **Which surfaces are most costly when they break?**
   - Why it matters: the same signal should not have the same severity everywhere.
   - Default assumption if unanswered: debtor payment and dispute flows are highest risk, then client case management, then reports/imports.
   - What changes if answered: alert thresholds and escalation paths can match the real business priority.

## What I Would Not Do First

- I would not build a checklist of known bugs only.
- I would not trust rage clicks alone.
- I would not send raw debtor replays to an external LLM.
- I would not start with Playwright clicking every button. Playwright is useful after a replay pattern confirms a bug, because the fix can become a regression test.
- I would not auto-create product tickets without a human-readable evidence packet.

## Why This Should Generalize

The detector is based on behavior patterns and missing expected outcomes, not hardcoded button names. It can catch a broken report link, a disabled dispute submit button, a payment page that never advances, an import flow that throws after processing, or an export button that looks clickable but never produces a file.

The common shape is the same: the user tries to do something important, the product does not produce the expected next state, the user repeats or abandons, and the pattern appears across sessions.
