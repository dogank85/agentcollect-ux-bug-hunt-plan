# PLAN.md — AgentCollect UX Bug Hunt From PostHog Replays

## Goal

Automatically catch likely UX bugs in AgentCollect from PostHog session replays before a debtor or client reports them.

I would not start with a generic "rage click = bug" alert. PostHog signals are clues, not proof. The detector should compare real user friction against expected AgentCollect behavior, then produce a short evidence summary a human can check quickly.

The first question is: is this actually broken, or is the product behaving as intended? A declined card with a visible payment error may be correct behavior. A dead "Need help?" link after that error, or repeated clicks with no explanation, is the bug candidate. The test is: did the user get a visible reason or reach a terminal state?

In debt collection the stakes are not only conversion. A debtor who cannot submit a dispute may be blocked from contesting a debt they should not owe, so debtor dispute and payment failures deserve the strictest severity.

## Product Surfaces

I would separate the product into surfaces first, because the same replay signal means different things in different places:

- **Debtor payment page** — highest severity when a user cannot pay, cannot reach checkout, or payment state does not change.
- **Debtor dispute page** — high severity when a user cannot submit a dispute, cannot understand why submission is blocked, or abandons after trying.
- **Client case management** — medium to high severity when a client action appears to work but the case state does not change.
- **Client reports/imports** — medium severity unless it blocks recovery work, hides critical reporting, or breaks imports.

## Signals I Would Start From

I would start with general friction signals, chosen so they catch bugs I did not predict. None of them names a specific button or page:

- **Rage / repeated clicks**, including repeated clicks on a disabled control that looks live but is not.
- **Dead interaction**, meaning an action click with no following route change, UI change, semantic event, or backend state change.
- **Abandonment after intent**, such as page leave, long pause, validation loop, or back-and-forth navigation shortly after an important action attempt.
- **Error or blank state after navigation**, such as a 404, broken page, or empty render where content was expected.
- **Exception after interaction**, when it is captured.

I would not lean on `$exception` or `$dead_click` alone, because those are often incomplete in real replay data. Autocaptured clicks, rage clicks, inferred dead interactions, page leaves, and route/state events carry more weight.

## Expected-Behavior Ground Truth

The hard part is deciding whether the behavior is actually broken or intended. I would use product specs or design notes to define the critical actions and expected outcomes, but the automated detector should mainly infer ground truth from:

- frontend route/action definitions
- semantic PostHog events such as `payment_started`, `payment_succeeded`, `dispute_submitted`, `case_updated`, `report_exported`
- backend state transitions such as payment created, dispute submitted, case status changed, import processed, report exported
- successful-session baselines for the same surface and persona

The core rule:

> friction signal + missing expected state change = bug candidate.

Recurrence across sessions raises confidence and severity, but it should not be a gate. One session is enough to flag when the failure is catastrophic, such as a 404 on a critical link or an unhandled exception during an import.

Abandonment alone is not a bug. A client who opens a case, reads it, and leaves has no conversion event, but nothing broke. I would only flag when abandonment or retry coincides with a friction signal and a missing expected state change.

## Detection Approach

This is the direction I would build, not a finished spec. Every step depends on the answers below, especially which semantic events and backend state transitions actually exist.

1. **Normalize sessions by surface and persona.** Split debtor payment, debtor dispute, client case management, and client reports/imports.
2. **Extract important interaction windows.** Look at the 30-90 seconds around pay, submit dispute, update case, import, or export actions.
3. **Score friction plus outcome.** Combine repeated clicks, inferred dead clicks, errors, pauses, loops, or abandonment with whether the expected route, event, UI state, or backend state happened.
4. **Compare with healthy sessions.** If successful sessions show a clear next state and suspicious sessions do not, confidence increases.
5. **Cluster repeated patterns.** Repeated similar friction becomes a stronger product bug candidate; single catastrophic failures still get flagged.

## Finding Output

Each finding should be small enough for a product engineer to inspect quickly:

- affected surface
- severity
- signal or signals that fired
- one-line reason
- short event sequence and replay link
- confidence

Example output:

```text
Surface: Debtor dispute page
Severity: High
Signal: repeated disabled-button clicks + abandon-after-interaction
Reason: Users click "Reply / Submit dispute" five times, no submit event or validation appears, and they leave without converting.
Expected behavior to verify: submit should be enabled after required text, or the page should show why it is blocked.
```

Severity should follow business risk, not click volume. Blocking payment or dispute submission is high severity. Blocking case work, imports, or reports is medium to high depending on operational impact. Confusing friction where users eventually succeed is lower severity unless it repeats heavily.

## Privacy

Debtor payment and dispute sessions can include sensitive data, including invoice IDs, payment context, and debt-collection details. Client dashboard sessions are still sensitive business data, but debtor pages should get the strictest handling. Before using AI or storing findings, I would:

- mask at capture time where possible, so sensitive inputs are not recorded by PostHog in the first place
- mask names, emails, phone numbers, invoice numbers, account identifiers, payment details, and typed text
- tokenize route parameters too, because paths like `/pay/INV-90011` or `/dispute/INV-88213` can expose invoice IDs
- avoid sending raw replay video or screenshots to a third-party LLM
- use only masked event summaries for AI-assisted clustering or wording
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

3. **What is the success event or terminal state for each surface?**
   - Why it matters: abandonment is only meaningful if I know the exact state that should have followed the action.
   - Default assumption if unanswered: payment success page, dispute submitted page/event, case updated event, import processed event, report exported event.
   - What changes if answered: severity and confidence can be tied to business impact rather than generic session friction.

4. **Can backend state transitions be joined safely to PostHog sessions?**
   - Why it matters: the strongest signal is not the click itself, but whether the expected state change happened afterward.
   - Default assumption if unanswered: use route changes, semantic events, and successful-session baselines as proxies.
   - What changes if answered: if safe joining is available, confidence improves; if not, findings need clearer uncertainty labels.

5. **What is the false-positive tolerance, and who acts on a flag?**
   - Why it matters: a replay detector dies from alert fatigue if it flags every noisy session.
   - Default assumption if unanswered: tune for high precision, and only flag when a friction signal and missing expected state line up.
   - What changes if answered: if a human triages a daily digest, thresholds can be broader; if it pages engineers, thresholds must be stricter.

## Unknowns

- Whether semantic events exist for every critical action, or whether some flows only have autocapture.
- How much replay data is sampled, and whether low-volume surfaces need lower-confidence handling.
- How to build a healthy baseline for a new surface before many successful sessions exist.

## Why Not Playwright First?

I would not start with Playwright clicking every button. Synthetic tests only catch bugs we already knew to write a test for; replay analysis finds the unknowns. After replay confirms one, that becomes a Playwright regression test so it does not come back.

## Why This Should Generalize

Every bug I want to catch has the same shape, regardless of which button or page: a user signals intent, the expected next state never appears, the user retries or abandons, and the pattern recurs across sessions. The detector keys on that shape, not on hardcoded element names, so a broken export, a dead help link, a stalled import, or a payment that never advances all surface the same way.
