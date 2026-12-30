---
status: current
title: Playbooks
description: The playbook entity — the structured strategy document that defines setup, entry, risk, management, and invalidation logic the AI follows on every cycle.
sidebar:
  order: 30
---

This reference explains a playbook's strategy fields, structured risk settings, schedule, and context requirements.

## What this is

The playbook is the strategy layer in Cortiq. It encodes the rules the AI must follow on every cycle — setup, entry, invalidation, risk, and management — in a structured document the AI can apply consistently and you can review later.

Playbooks live under `Preparation` → `My Playbooks`. A single playbook can drive multiple sessions; a single session can stack multiple playbooks at different priorities.

## How it fits into Cortiq

Playbooks pair with data access policies: the playbook says *what to look for*; the data access policy says *what to look at*. Both are referenced by sessions. For the design guide, read [Playbook design guide](/cortiq-public/trading-cycle/playbook-design/).

## How to use it

A pinned playbook version tells Cortiq which conditions you require and where the AI can use judgment. Cortiq reads the sections together.

- **Market bias, primary/entry timeframes** — set the reasoning frame.
- **Setup conditions** — describe the market context a valid setup needs.
- **Entry conditions** — gate whether to act.
- **Risk rules** — frame the trade.
- **Trade-management rules** — drive post-entry behavior.
- **Invalidation conditions** — let the AI walk away.

For a discretionary playbook, describe what establishes a setup and which entry decisions you delegate. For example, you can require a failed breakout on M15 and let the AI decide whether to enter on rejection or wait for a retest. Label examples and preferences so the AI can distinguish them from requirements.

In autonomous sessions and backtests, Cortiq asks the AI to compare scenarios and outline a provisional setup before choosing an action. A poor entry price can leave a setup worth tracking. If the setup still needs evidence, the AI can watch for it. If the setup exists and the next reaction determines the entry, the AI can create a Trade Idea for review.

The AI can revisit the previous plan when new evidence arrives. The plan alone places no order and creates no alert. Check the recorded action, watches and Trade Ideas to see what Cortiq will follow.

Cortiq shortens long notes and uses the action reason when a plan lacks a decision. For an entry with a target in R, check Cortiq's calculated prices at the admission quote. The execution record shows the actual fill.

When only a measurable price condition remains, the AI can plan a mechanical entry with protection and cancellation rules. If the next reaction still needs judgment, the AI can ask to review the setup then. When the data is available, Cortiq shows the AI examples of stops at different ATR distances, targets and the prices that would leave room for the target. Your playbook and risk limits still apply.

For a position review, specify what to reassess and whether to wait for elapsed time or a number of primary candle closes. An automatic trade idea can carry its own review question and timing. A price alert alone only asks the AI to reconsider the entry. Timing for a position review starts at the actual fill. On M15, a fill at 05:13 followed by a one-hour wait means the first close at or after 06:13, usually 06:15. Four closes would mean 06:00.

Check the entry decision for the scheduled review. A time mentioned only in the AI's explanation creates no reminder. Cortiq checks that the position is still open. Your management rules continue to apply.

## Sources, versions and evidence

Open a Current Learning and select **Draft Playbook**, or start independently from **New Playbook**. A draft may link several current conclusions for the same instrument. Save a numbered Draft version before strategy research.

On Playbook detail, select the saved version to read its rules and evidence together. **Backtest this version** opens replay setup on those rules. **Research this strategy** explores declared candidates; changed selected rules become a new saved version before untouched Validation. Results stay with the exact version and policy tested.

In **Execution**, exact version counts include only records that saved
that version. A replay link opens its backtest. A paper trade link opens
its session. Two additional groups can help explain older activity.

- **Same rules** lists completed Speed-1 runs with matching compiled
  rules. Several versions can share the same run. **Holdout** identifies
  a reserved test. Its presence alone does not mean the test passed.
  The market overview can show a completed test even when the sample
  is too small to graduate. Check the validation receipt for a passing
  result on the independent holdout check (G3).
- **Paper history** shows older trades whose saved signals match the
  session's pinned version. The original trade did not record its version,
  so these matches stay separate from the exact counts.

Learning sources show Current, Changed or Unavailable. Source changes do not silently rewrite saved rules or refresh historical proof. Combined runs remain combined-context evidence, and current-Learning replay is disclosed. Mechanical-policy validation covers its declared subset; it does not certify discretionary AI execution or future returns.

Storage cleanup preserves an unchanged Learning's source links in saved versions and unfinished drafts. Review a source again when its conclusion or evidence changes.

Set **Draft**, **Backtested**, **Sessions** or **Production** only on the current version. A new save starts in Draft; earlier version evidence remains available. Stage is an operator decision rather than automatic certification.

## Reference

### Playbook sections

| Section | Job |
| --- | --- |
| Market bias | Strategy hint: trend, mean reversion, breakout, range, news-driven. |
| Primary timeframe | Where broader structure is judged. |
| Entry timeframe | Where the trigger appears. |
| Setup conditions | What the market must look like before the setup is real. |
| Entry conditions | What must happen before the AI is allowed to act. |
| Risk rules | Stop placement, take-profit logic, reward-to-risk thresholds, sizing boundaries. |
| Trade-management rules | Trailing, partials, break-even, hold-or-reduce. |
| Invalidation conditions | When the setup is no longer trustworthy. |
| Instrument preferences and entry windows | Identifies fit; pinned entry days, windows, and close offsets also govern execution eligibility. |

### Structured risk and context

| Setting | Meaning |
| --- | --- |
| `Risk Multiplier (% of base risk)` | Scales base sizing risk. 100 means base risk, 25 means one quarter, and 200 means double; blank uses base risk. Global and account limits still apply. |
| `Minimum reward-to-risk` | Optional positive lower bound; blank lets the AI choose for each setup. |
| `Maximum reward-to-risk` | Optional upper bound; it must be at least the minimum when both are set. |
| Preparation, sentiment, and profile requirements | Each is `Off`, `Optional`, or `Required`. The strongest requirement across enabled playbooks applies to the session. Required reports must have usable coverage and validity. |
| Generation skills | Separate instructions for generating the corresponding context artifacts, included in their input review. |
| Default data access policy | Proposed execution inputs for new setup; the actual selected policy is checked. |

Free-text risk rules explain stop, target, and management reasoning. Structured numeric settings provide execution bounds; prose does not replace those controls.

The pinned version owns active days, entry windows, and automatic-close offsets in your configured local time zone. A closed entry window suppresses new entries for that playbook while the session continues managing exposure. The session's `End Date` separately limits its lifetime.

### What a playbook should not be

Saving a playbook creates a version. Sessions and backtests pin the selected version rather than silently adopting later edits. Review the execution policy and compatibility findings before saving; **Save as draft** preserves unfinished work without establishing launch readiness.

A playbook is not a catch-all idea list, a macro-news summary, or a one-off active thesis. Those belong in trade ideas or sentiment reports.

## What to read next

1. [Playbook design guide](/cortiq-public/trading-cycle/playbook-design/) — the section-by-section authoring guide.
2. [Data access policies](/cortiq-public/trading-cycle/entities/data-packages/) — the natural pair to a playbook.
3. [Trade ideas](/cortiq-public/trading-cycle/entities/trade-ideas/) — for opportunities that shouldn't become playbooks.

## Related

- [Playbooks & data access policies](/cortiq-public/playbooks-and-data/)
- [Sessions](/cortiq-public/trading-cycle/entities/sessions/)
- [Sessions](/cortiq-public/sessions/)
- [Glossary](/cortiq-public/glossary/)
