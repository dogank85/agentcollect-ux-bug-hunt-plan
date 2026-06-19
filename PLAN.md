# PLAN.md — AgentCollect UX Bug Hunt From PostHog Replays

## Goal

Automatically catch likely UX bugs in AgentCollect from PostHog session replays before a debtor or client reports them.

I would not start with a generic "rage click = bug" alert. PostHog signals are clues, not proof. The detector should compare real user friction against expected AgentCollect behavior, then produce a short evidence summary a human can check quickly.

## Product Surfaces

I would separate the product into surfaces first, because the same replay signal means different things in different places:

- **Debtor payment page** — highest severity when a user cannot pay, cannot reach checkout, or payment state does not change.
- **Debtor dispute page** — high severity when a user cannot submit a dispute, cannot understand why submission is blocked, or abandons after trying.
- **Client case management** — medium to high severity when a client action appears to work but the case state does not change.
- **Client reports/imports** — medium severity unless it blocks recovery work, hides critical reporting, or breaks imports.

Instead of hardcoding for known issues, the detector should look for a generic pattern: friction without resolution. For example, if a user repeatedly clicks a submit button and abandons the page, I would not blindly flag a rage click. I would check whether the session ever reached the expected success state, such as `dispute_submitted`, or showed a clear reason why it could not.

## Signals I Would Start From

I would start with general friction signals that can catch bugs I did not predict:

- repeated clicks on the same element
- rage clicks
- dead clicks inferred from a click with no following route change, UI change, or state event
- clicking a disabled control repeatedly
- action click followed by no route change, UI change, semantic event, or backend state change
- page leave shortly after an important action attempt
- long pause after a click
- repeated back-and-forth navigation
- form validation loops
- 404 or blank page after navigation
- exception after interaction, when available

I would not rely only on `$exception` or `$dead_click`, because those are often incomplete in real replay data. Autocaptured clicks, rage clicks, inferred dead clicks, page leaves, route changes, and conversion/state events are more important.

## Expected-Behavior Ground Truth

The hard part is deciding whether the behavior is actually broken or intended. I would use product specs or design notes to define the critical actions and expected outcomes, but the automated detector should mainly infer ground truth from:

- frontend route/action definitions
- semantic PostHog events such as `payment_started`, `payment_succeeded`, `dispute_submitted`, `case_updated`, `report_exported`
- backend state transitions such as payment created, dispute submitted, case status changed, import processed, report exported
- successful-session baselines for the same surface and persona

The core rule:

> suspicious behavior + missing expected state change + repeated pattern across sessions = likely UX bug.

There is one important discriminator: an expected failure with a clear explanation is not the same as broken UX. A declined card with a visible payment error may be the product working correctly. A dead help link after that error, or repeated clicks with no explanation, is the bug candidate. So I would lower confidence when the session shows a handled error or validation message, and raise confidence when the product gives no visible reason, no terminal event, and no state change.

## Detection Approach

1. **Normalize sessions by surface and persona.** Split debtor payment, debtor dispute, client case management, and client reports/imports.
2. **Extract interaction windows.** Look at the 30-90 seconds around important actions: pay, confirm payment, submit dispute, update case, upload/process import, export report.
3. **Score friction signals.** Add weight for repeated clicks, rage clicks, dead clicks, disabled-control clicks, long pauses, errors, loops, and abandonment after interaction.
4. **Check expected state change.** Look for route changes, visible UI state changes, semantic events, or backend state transitions that should follow the action.
5. **Compare with successful sessions.** If healthy sessions show a clear next state and suspicious sessions do not, confidence increases.
6. **Cluster repeated patterns.** One odd session is a clue; repeated similar friction across users or accounts is a product bug candidate.
7. **Emit a finding, not a fix.** The detector should flag likely broken UX with a short evidence summary a human can check in under a minute.

## Finding Output

Each finding should be small enough for a product engineer to inspect quickly:

- affected surface
- suspected UX bug
- severity
- signal or signals that fired
- short event sequence
- replay links
- expected behavior that appears missing
- whether the failure looked handled or silent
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

Debtor payment and dispute sessions can include sensitive data, including invoice IDs, payment context, and debt-collection details. Client dashboard sessions are still sensitive business data, but debtor pages should get the strictest handling. Before using AI or storing findings, I would:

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

## Unknowns

- Whether semantic events exist for every critical action, or whether some flows only have autocapture.
- Whether backend state transitions can be joined safely to PostHog sessions.
- How much replay data is sampled, and whether low-volume surfaces need lower-confidence handling.
- How to build a healthy baseline for a new surface before many successful sessions exist.

## Why Not Playwright First?

I would not start with Playwright clicking every button. Synthetic testing only catches bugs we already know to write tests for. Playwright is useful after a replay pattern confirms a new bug, because the fix can then become a regression test. Passive replay analysis is for catching the unknowns.

## Why This Should Generalize

Every bug I want to catch has the same shape, regardless of which button or page: a user signals intent, the expected next state never appears, the user retries or abandons, and the pattern recurs across sessions. The detector keys on that shape, not on hardcoded element names, so a broken export, a dead help link, a stalled import, or a payment that never advances all surface the same way.
