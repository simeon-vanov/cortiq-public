---
status: current
title: Session review
description: Choose saved session or backtest evidence, review it in Copilot, and inspect coverage before publishing an assessment.
sidebar:
  order: 100
---

Review a fixed selection of saved session or backtest activity in a dedicated Copilot chat. Check the evidence and coverage, then save a draft or publish your assessment.

## What this is

A review keeps its selected evidence and cutoff. New activity doesn't silently enlarge it. You can revisit the conversation, ask follow-up questions, and retain earlier reviews when you choose another scope.

When you start a review, Cortiq prepares the saved evidence locally and then sends the first request to the Review model. Opening a saved review shows its progress or assessment.

## How it fits into Cortiq

The assessment explains recorded decisions and outcomes. Supported Observations connect to the instrument's Knowledge; suggested improvements remain proposals for you to investigate.

A published review doesn't edit a playbook, change trading rules, create a Learning or validated strategy, or inject lessons into later sessions.

## Before you begin

- Save session activity or backtest progress to review.
- Configure and authenticate **Setup** → **AI Providers** → **Review**. Review uses that configuration and the model's verified **Max** reasoning effort.
- Check your provider's billing or subscription allowance before starting or sending a follow-up message.
- For a backtest, pause or finish the run. Both Manual and Autonomous runs support review while paused. Keep replay at the captured position.

A Manual backtest can be reviewed using its saved trades.

## How to use it

### Review a backtest

Select **Review** in the backtest header. Cortiq scrolls to the Review pane and starts the first review through the saved replay position. If a review already exists, the header opens that review. Select **Review again** when you want a new one.

To inspect the covered period first, open the lower **Review** tab. Select **Review this backtest** when you're ready to start.

A rejected assessment with duplicate response fields can still appear in a backtest review. Open its decision details to see the recorded rejection. When the run passes on a setup, check which decisions the review examined and whether the reason came from a playbook rule, model judgment, or an order restriction.

### Check how research affected decisions

Review can compare the Learnings supplied at a decision with the findings the AI cited and the reasons or mismatches it recorded. A supplied finding alone cannot establish that the AI used it or that it improved the result. Older decisions may have no use record.

Check unanswered required considerations and repeated gaps. If a finding was missing, check its version and availability before starting another study. Use a proposed question in a research draft and verify the evidence before linking it to a playbook. Market Learnings still require research and confirmation.

### Track recurring decision mistakes

Open **Decision Learnings** in a published session or backtest review. The reviewer can match a reasoning issue to an existing check, record a new candidate, or point out a valid exception. When a complete review publishes, Cortiq saves the cited situations and updates the evidence automatically. A loss alone doesn't establish a mistake.

If Cortiq rejects a finding, the reviewer can correct the field Cortiq identifies and save again using the same evidence. For example, a setup key needs its playbook version. A rejected finding doesn't change your Decision Learnings.

- **Candidate** means a check still needs evidence. **Supported** means the reviewer identified the same problem at two or more distinct market times. Replaying a timestamp doesn't increase that count.
- **Testing** means an evaluation is in progress. **Validated** requires improvement on at least three separate UTC days outside the discovery examples, with no regression in the current comparisons. **Inconclusive** means the evidence is mixed, insufficient or needs comparison. **Rejected** means harm occurred on at least three separate days without an improvement.
- A validated warning stays inactive until you approve it. Cortiq can supply up to two matching warnings when Learnings are enabled. A warning cannot authorize an order. Evidence of harm or conflicting guidance can pause it automatically.
- If the model handles the issue unaided across three separate evaluation days, Cortiq can suggest retirement. A quiet period, missing input or correct answer with help cannot establish recovery. Review can flag the mistake again later.

Open a check to inspect its evidence or save another decision from the review. Choose **Evaluate situations** to test a warning with and without guidance. Each pair uses fresh responses and a separate AI assessment that sees the decision context and the criterion. It sees neither the original answer nor the later result. The grade measures decision quality against that criterion. It cannot establish profitability.

Check the model and requested turns before starting. Provider charges and retries may apply. You can cancel and inspect saved responses. A partial comparison cannot validate a check. Earlier records with missing inputs may be available only for inspection.

If the original decision included charts, both answers and the grading model receive the same charts. When the saved numerical windows are shorter than the images, Cortiq checks the original historical feed against the saved candle hashes. If a chart can't be verified, the batch stops before sending any AI requests. Reconnect the original account or choose a different situation.

### Compare exits and pending entries

For new autonomous backtests, ask Review how the original stop and target compared with a wider stop or a move to breakeven. When the data allows, Cortiq checks stops widened by 0.25, 0.5 and 1 ATR and moves to breakeven after price travels one or two times the initial risk. Each comparison uses the same initial price risk by adjusting the hypothetical size.

For a pending order, Review can also check an immediate entry at the placement quote and whether price reached the target before the order filled. A target touch prompts reassessment under your saved rules. It does not automatically cancel an order.

These estimates use up to four hours of one-minute candles from the decision, including candles after an actual exit. A missing quote, a gap or two levels touched in an unknown order can leave the outcome uncertain. The estimates exclude lot rounding, fees, swap, slippage and effects on other trades. Run a separate backtest to evaluate a different rule.

### Choose a session review scope

1. Open the session's **Review** tab.
2. Under **Change scope**, choose the latest run, all runs, recent completed trades, or a date range. For recent trades, set a count from 1 to 100. For a date range, enter **From** and **To**.
3. Select **Review this run** or **Review again** to review the selected evidence.

An active session can be reviewed through its saved cutoff. In-flight cycles are excluded. Selecting a new scope creates another review and preserves the previous one.

Dates use your configured Cortiq timezone. If a local time doesn't exist or occurs twice during a clock change, choose another time. The review doesn't guess which occurrence you intended.

### Start and discuss the review

1. Follow the dedicated Copilot conversation. Ask about a decision, trade, report, or limitation in the selected evidence.
2. Inspect the saved evidence and coverage before accepting a conclusion. Copilot can read additional saved detail within the review's scope.

The review reads saved evidence. It doesn't collect new broker candles, advance replay, or start another report. Historical preparation, Sentiment reports, Learning inputs, and skill content appear when they were retained with the original activity. Missing historical content stays a stated gap.

**Done** means Cortiq has published the completed review locally. If all records have been assessed but the review still says **Draft · ready to finish**, select **Finish review**. This sends another request to the Review model in the same conversation. Your saved grades stay in place. Decision Learnings become available after publication.

### Reopen an existing review

1. Choose the selection under **Saved reviews**, then select **Open Copilot**.
2. Check the scope and saved progress before sending another message.
3. If the conversation was removed, select **Resume review** to attach a new conversation. Resume itself sends no request.

Select **Refresh status** to reload saved progress. While a turn is active, **Cancel review** stops that exact turn and retains its saved draft and results. **Review stopped** or **Review interrupted** doesn't start another request; open the chat before deciding what to send next.

Saved reviewed-item declarations survive loss of the provider's working context. Copilot can reread saved content when needed; previous review progress doesn't establish that every body is still in its current context.

Previously saved claims remain available. To add or change a finding, improvement, or Observation candidate, Copilot must have the cited evidence in its current review context again. An unchanged saved claim doesn't require rereading solely because the context was lost.

### Check coverage and published Observations

In a new backtest review, expand **Review trade** to compare placement and fill times, the stop distance in units of average true range (ATR), and clearance beyond the chart level. Clearance beyond the latest candle wick uses the last available primary candle at placement. The candle that originally established the setup can be older.

The wider-stop comparison keeps entry and target fixed and adds half an ATR to the risk distance. It shows the resulting reward-to-risk ratio. It cannot tell you whether the order would have won. Target checks use available closed candles and the placement spread. Gaps and price moves inside a candle can leave the result uncertain.

Cancelled orders appear as unfilled and stay outside the win rate. Under **Waits and failed decisions**, check **Operational failures** for rejected assessments and management actions. Each needs its own assessment and decision citation before publication. A failed check alone cannot establish that an entry was missed.

New backtest reviews send the reviewer a compact record of every decision in the selected period, including waits. The reviewer can request more candles and levels or the full original record for a particular decision. It can compare when a setup became eligible, which orders filled and how often the same direction or entry method appeared.

Review coverage separates graded orders and grouped periods from compact decisions and full records delivered to the reviewer. Delivery shows what evidence was available. It cannot tell you how closely the model examined each decision. Use **Review again** to include new diagnostics in a separate review.

Read the selected-item, delivered-evidence, reviewed-item, and gap information together. **Unread** counts selected items whose required evidence hasn't been fully delivered and confirmed. **Not reviewed** counts selected items without a saved reviewed declaration. Neither count means the evidence remains in Copilot's current context.

**Complete** requires the host's evidence and coverage checks; a model's claim of completeness isn't enough. A useful assessment can remain **Partial**.

The **artifacts**, **shared bodies**, and **usages** counts describe historical sources, distinct saved content, and where that content was used. They aren't counts of independent evidence or model requests. Expand **Draft** or inspect **Published review** to read saved work; backtest publications also offer **Saved backtest statistics**.

An unknown historical record identity and missing content are different limitations. Retain both disclosures when they apply. Neither an execution price alone nor an AI recollection proves a market Observation.

Open an admitted Observation to inspect its instrument and supporting proof. Repeated captures of the same event aren't independent evidence. Discuss proposed rule changes and save them through the relevant editor.

### Inspect a confirmation timing study

In a session or backtest review, open **Confirmation timing study** and enter the receipt from the original Research run. The review accepts studies for the same instrument through its saved cutoff. Use the paired outcomes to discuss the trade-off between earlier entries and additional confirmation.

## Verify the review

Reopen the review and confirm that its scope, cutoff, saved conversation, and draft or publication remain available. Inspect the saved coverage and limitations with the assessment.

Published reviews retain their own identity. An older backtest review remains distinguishable after a newer assessment becomes the run's current result.

The global **Reviews** page lists saved session and backtest selections. **Open review** returns to the exact selection; **View saved assessment** displays its published result. Older session review versions remain listed separately. Opening the page doesn't request a review.

## Continue an older review attempt

Older stage-based attempts retain their saved results and recovery controls. If **Retry review** reports that the previous request has no saved response, retrying can send another paid request. **Repair invalid response** explicitly requests a replacement for one saved invalid stage. Opening the result or restarting Cortiq doesn't resend it.

Historical reviews, notes, attention flags, and lessons remain readable. Historical lessons don't become new session instructions.

## What to read next

1. [Instrument Hub](/cortiq-public/instrument-hub/) — inspect admitted Observations and reviewed Learnings for the market.
2. [Research](/cortiq-public/research/) — measure comparable occurrences before generalizing from one run.
3. [Backtesting](/cortiq-public/backtesting/) — test a proposed execution change on historical data.

## Screenshots

Screenshots use sample data. Connection states and amounts are illustrative.

![Saved review list with symbol filter and version selector](/cortiq-public/images/screenshots/session-review__panel.png)

*This demo has no saved review versions yet. The page shows where saved versions appear.*

## Related

- [Journal and analytics](/cortiq-public/journal-and-analytics/)
- [AI providers](/cortiq-public/ai-providers/)
- [Cortiq Copilot](/cortiq-public/cortiq-copilot/)
- [Sessions](/cortiq-public/sessions/)
