---
status: current
title: Sessions
description: Create a single-instrument session, choose Manual or Autonomous, and understand model selection, data checks, and session states.
sidebar:
  order: 40
---

A session is the workspace for trading one instrument on one MT5 account. Choose who makes decisions, select any strategy and supporting context, then start and monitor the session.

## What this is

Every session has one concrete symbol. To work on another instrument, create another session. Each session keeps its own trades, recorded runs, decisions, and reviews. Editable chart drawings are shared by their saved account and instrument context.

Cortiq offers two session types: `Autonomous` and `Manual`. New sessions default to `Autonomous`. The type is fixed after creation, and cloning preserves it.

`Virtual Mode` is a separate execution choice. It simulates orders against the current market feed. A non-virtual session sends orders to MT5. Both require a valid license to start.

## How it fits into Cortiq

| Choice | What runs |
| --- | --- |
| Autonomous with continuous assessment | AI assessments update the market view and evaluate opportunities within the session's authority and risk limits. |
| Autonomous with playbook rules | Cortiq checks closed candles locally. Open **Rule activity** to see which conditions matched. |
| Manual | You trade from the chart, with Copilot available when requested. No general autonomous session cycle runs. |
| Manual with External MCP client | An outside client uses Cortiq's data and permissioned trade tools. Cortiq does not run a decision cycle for that client. |

External MCP is a connection choice for a Manual session, rather than a third session type. See [MCP and agent integration](/cortiq-public/mcp-and-agent-integration/).

Manual sessions can also host explicitly enabled automated trade ideas. Each idea has its own approved mandate and lifecycle; enabling one does not turn the session into an Autonomous session. See [Trade ideas](/cortiq-public/trading-cycle/entities/trade-ideas/).

## How to use it

### Create a session

Before starting, configure an MT5 account and activate your license. For an Autonomous session, also configure an available AI provider and model under `Setup` → `AI Providers`.

1. Open `Library` → `Sessions` and select `New Session`.
2. Enter a name, choose the MT5 account, and select one instrument.
3. Choose `Autonomous` or `Manual`.
4. For Autonomous, choose how decisions are made. **Local playbook rules** and **Catalyst Governor** use a playbook. With **AI Continuous Assessment**, choose **Instructions** or **Playbooks**. In Instructions, write what Cortiq should assess and select its data access policy and optional packages. In Playbooks, select one or more saved versions and review their inputs and windows.
5. For AI Continuous Assessment or Catalyst Governor, choose an available `AI Model`. Local playbook rules run without an AI provider. For Manual, enable `External MCP client` only when an outside client will control the session.
6. Turn on `Virtual Mode` if you want simulated orders. It is off by default.
7. Review trade approval when available, concurrent-trade limits and risk settings, then create the session.
8. Select `Start` and confirm that the status becomes `Running`.

Manual sessions can use saved playbooks and a data access policy as reference context.

### Follow autonomous trade ideas

New autonomous sessions and replays follow trade ideas automatically.

Cortiq assesses the instrument on your behalf. Your session instructions and any pinned playbooks define how you want to trade. You can specify an entry, confirmation rule, order type, or target, or leave those choices to the AI. For a delegated choice, the AI uses the available market evidence and your stated objective.

Once a setup is established, the session can create an idea for its remaining entry conditions. An idea follows its own trigger, invalidation, and expiry. Each idea uses the session's execution permissions and risk controls. Model calls for separate ideas can overlap in live sessions when provider capacity is available.

The session agent chooses how each idea follows the setup.

- **Mechanical.** The agent saves the exact condition and order terms.
  Cortiq can submit when the condition and execution checks pass.
- **Instruction-led.** The agent saves what evidence the idea should use.
  The idea can set later watches and derive the entry, stop and target
  when the evidence is ready. Cortiq validates the order before submission.

When a setup has several possible outcomes, the AI can save up to three alternative market entries together. For example, a short on rejection and a long after a breakout and retest can compete for one entry. Once Cortiq accepts one entry for submission, the others end. A later broker rejection does not activate a backup trade.

Each alternative can wait for up to two conditions in order, then a fresh Bid inside a price zone. A Bid threshold includes a touch. A candle must close strictly beyond a closing threshold. After a Bid touch, a confirming candle must open at or after the touch. In a backtest, a wick through the zone between sampled quotes can go unfilled.

Cortiq uses the primary timeframe’s ATR at planning time to buffer the chosen stop level. It can narrow the zone to leave room for the requested reward after spread. It checks the current quote again before submitting. An early touch of the objective or expiry ends the alternative. The AI can make a cancellation by candle close apply from the start or only after confirmation.

When you delegate order choice, Cortiq prefers a broker limit or stop order for an entry at a prepared price. If entry depends on a condition Cortiq can detect locally, it can arm a market order in advance. Once the condition and execution checks pass, Cortiq can submit without waiting for another AI response. Your specified order type, entry timing, and any required review or approval take precedence.

Preparing an order reduces the time price can move during an AI decision. A pending order can expire unfilled, and the price available for a market order can change before it fills.

When an idea owns a pending order, Cortiq checks its saved cancellation conditions. If the chart objective trades before a fill, the owning idea can reassess the order. Reaching the objective only requires cancellation when the accepted rules say so.

For discretionary entries, Cortiq can compare protection beyond nearby chart levels, recent volatility and the room to an opposing level after the spread allowance. These comparisons leave your stop and reward requirements in force. They add no minimum ATR distance.

When a discretionary order needs another look, Cortiq can ask the model to reconsider the proposed bracket using the current quote and the first obstacle. A wider stop changes the reward-to-risk ratio and the size that would keep risk constant. If a pending entry qualifies for immediate execution under the existing rules, Review can show why the order type changed.

An idea can cite an earlier completed candle as setup evidence. Cortiq checks
the exact candle in the cited chart data. Any pending entry conditions still
have to be met.

An idea waiting for a pullback can stay active while the session reassesses a
material move outside its plan. Cortiq checks exact market conditions locally
and uses a fresh assessment when the evidence can change a decision. A resumed
session or replay keeps its saved scheduling rules.

The session agent can set the first watch for an instruction-led idea.
If it leaves the first watch open, the idea gets one initial assessment.
Later matching watches wake the idea that owns them. A close-based
placement window ends at the next close on that timeframe or the idea
expiry, whichever comes first. A submitted pending order follows its
own expiry and cancellation rules.

Open **Ideas** in the session and choose a trading day to see recorded ideas and what happened to them. Select an idea to review the playbook version, the setup evidence, the remaining conditions and any linked trade or decision. Earlier records can show the session's playbook sources when the exact selection was unavailable.

When an assessment saved its alternatives, **Entry routes considered** shows
the route selected, the reason and any next decision or expiry it recorded.
If price touched the objective first, the detail shows that observation and
whether earlier entry eligibility is unverified.

Open **Decision Details** for a discovery assessment to see the setups the AI considered and its recorded reasoning. **Discovery result** shows how many Trade Ideas the assessment created when that outcome is available. An assessment can create a watch for another market check and still end with zero Trade Ideas.

If Cortiq stays flat because it could not arm a proposed instruction-led
idea, check **Decision Details** for the reason and any follow-up review.
The session keeps monitoring its existing watches and reviewing fresh
market evidence for the next valid setup, even after the rejected idea expires.

Under **What it’s waiting for**, check each watch’s timeframe, direction and price threshold when the saved record includes them. Reward/risk targets written as guidance in session instructions inform the AI’s analysis. Cortiq applies the recorded host minimum at order validation, which defaults to 0.01R when no typed minimum applies.

### Choose a provider for Manual trade ideas

A new Manual session with in-app control takes its provider and connection from `Setup` → `AI Providers` → `Trading Cycle (session default)`. Cortiq saves that connection on the session. Automated trade ideas check it when you select `Enable idea`. Copilot uses the provider selected in its conversation.

To change the provider for an existing Manual session, open its `Settings`, select `Edit Settings`, and change `AI Configuration` → `AI Provider`. Select `Save Settings`.

### Choose a model for an Autonomous session

The `AI Model` picker selects a provider, connection, and exact model together. The Trading Cycle setting supplies the default for a new session.

Cortiq saves that full selection when you create the session. It remains fixed for assessments, execution decisions, and recovery. Changing global provider settings does not replace the model of an existing session, and a clone preserves its saved selection.

Older sessions without a saved model display `Legacy default (see AI Providers)`. They retain their legacy settings behavior. See [AI providers](/cortiq-public/ai-providers/).

### Resolve input checks before starting

A playbook's execution policy limits the market evidence the AI can retrieve. Cortiq checks the selected rules, policy, exact playbook version, indicator bindings, and required supporting reports together.

In Playbooks mode, expand a selected version to see its policy, Primary timeframe, packages, and next opening. To change one of those settings, save the playbook and select the updated version. Older saved sessions keep their original setup.

A missing required package blocks discovery and new entries for its playbook. Other ready playbooks can keep assessing. If every selected playbook is blocked, the session shows the required corrections. During operation, open the playbook summary or decision details to inspect the available inputs.

Preparation reports are generated under their own recipe and policy. Execution checks the resulting report's instrument, timing, certification, and expiry when the rules require it; it does not automatically recollect the preparation recipe's raw history.

### Understand trading windows

Entry days, windows, and automatic-close offsets follow each pinned playbook's time zone. Each playbook wakes at the start of its window and includes the resolved hours in the assessment. Use the playbook filter on the chart and Activity to inspect its decisions.

When a playbook's entry window closes, the session stays `Running`. New entries for that playbook wait for eligibility to return; existing exposure can still be managed. A session's `End Date` is a separate lifetime boundary that can complete the session.

On a live Autonomous session, **Market closed** means MT5 reports a closure for your instrument. If the broker schedule still shows open and quotes go quiet, Cortiq shows **Waiting for quotes**. The session stays `Running` and resumes assessment when a fresh quote arrives. If required data is still missing once quotes return, Cortiq shows the input issue again.

### Follow a rules session

Open the session and find **Rule activity**. In **Local rules** mode the
playbook makes the entry decision, so there is no AI assessment to open.
With **Catalyst Governor**, a qualifying signal can also receive a veto
or a smaller size. Both modes still apply execution and risk checks.

1. Check when the engine last polled the market and when each timeframe
   last closed. A market poll can return the same candle. If candles are
   unavailable or the status is out of date, the panel flags the gap.
2. Expand **Playbook conditions and execution settings** to see the setup,
   entry, filters, stop and target. An H1 setup can wait for an hourly
   close while M5 updates every five minutes. A passing context filter
   alone cannot create a signal.
3. Read **Recent rule checks** for the last 24 decisions saved by the
   engine. A missed condition and missing data have different outcomes.
   **Armed** means the setup matched. The next step is an entry check.
   When a time limit applies, the panel shows when the window ends.
   A later step can cancel a setup while it waits. For example, a new
   low can invalidate a previously captured range before entry.
4. **Recent signals** shows up to eight signals across runs, including
   the order outcome and a trade ticket when Cortiq can link the fill.
   On a next-close paper order, the signal waits for a later close on
   the specified timeframe. A missing quote, invalid price or risk limit
   can prevent a fill. A changed playbook version also blocks the order.
   A restart cancels the outstanding paper order.
5. For **Entry blocked by the position limit**, check open trades from
   earlier runs. A session set to one trade at a time needs a confirmed
   exit before another entry can qualify. A blocked signal is never
   queued to open later.

Open **Decision Log** to see all saved rule checks and recent signals
together. Compare the signal time with the fill time to see when a paper
trade actually opened.

Counts start again when the engine starts. Historical candles prepare
indicators and do not count as new decisions. Multiple timeframes closing
at the same instant count once. Earlier checks are available only if the
app saved them at the time.

Paper trades are simulations. They use market data from the linked
account and do not place orders with the broker. After a restart, Cortiq
can resume a simple stop-and-target position if the saved entry, size,
protection, signal and pinned playbook still match. A recent poll only
tells you when the engine last checked for updates.

If a position shows **Management suspended**, check the trade and its
protection. For example, two versions with identical rules may have
existed when an older trade opened. If Cortiq cannot confirm which
version opened it, the position still counts toward the trade limit.

For older paper fills, open the pinned playbook version and look under
**Execution**. [Playbook evidence](/cortiq-public/trading-cycle/entities/playbooks/)
explains how to distinguish a recorded version from a rule match.

### Understand continuous assessment

Sessions using continuous assessment retain market understanding separately from individual opportunities. An assessment updates that understanding, evaluates available opportunities, and sets meaningful local watches for changes that need attention. A global plan or an active opportunity is not required before the next assessment.

Your session instructions can specify how Cortiq evaluates a setup. For example, if you want it to compare two possible actions before deciding, describe that comparison in your instructions or a pinned playbook. Open **Decision Details** to see the action it chose and the evidence it cited.

While an autonomous session waits, it can watch for evidence that could change its next decision. Cortiq checks these conditions locally. For example, a reclaim watch can wait for price to sweep a level and for a candle to close back across it before asking the model to reassess. A price crossing alone can request review when it invalidates the current view or changes a position decision. A watch with a stated deadline stops monitoring at that time.

Live sessions, Autonomous backtests, and approved automated Trade Ideas share this assessment workflow. Their data cutoffs, execution authority, approvals, and risk checks remain specific to their context. A chart price alert only notifies you; it does not create an assessment watch or authorize a trade.

If two market questions expire close together, Cortiq can review them together or include them in an upcoming scheduled review. On primary timeframes of 15 minutes or less, Cortiq can wait up to one primary candle for that review while monitoring is available. Price triggers and position checks keep their own timing.

When an idea still needs a decision, Cortiq can wait for Bid or Ask to be inside a price range. Both edges count. If the quote jumps past the range, Cortiq waits for a return while the idea and watch remain valid. Reaching the range prompts a review. It doesn't place an order.

If your playbook permits a mechanical entry, specify which conditions complete the decision and what would cancel it. A confirming close can move the price beyond your entry range. Cortiq can show the AI when the same stop and target would then require another pullback.

For example, after a confirmed rejection, you can ask for a short on a return to a price range. Say whether to cancel on an observed Bid reaching a level above the range or wait for a completed candle to close above it. A one-minute replay can miss a brief move between observed quotes.

For extra room beyond a swing, specify a distance in price units or a multiple of the primary timeframe's ATR. The swing can still invalidate the setup before entry. Playbook Evaluation and order preparation use the same stop calculation.

### Monitor and stop a session

Open the session to read its live chart, trades, decisions, recorded runs, settings, alerts, and reviews. Use `Manual Order` to reveal the chart's order ticket. The [charting guide](/cortiq-public/charting/) explains drawings, indicators, and decision markers.

Stopping offers a choice about closing session-owned trades. Keeping trades open does not close them at the broker. Check remaining exposure after stopping, especially if you expected Cortiq to continue managing it.

From **Reviews**, choose a scope and prepare it locally. Select **Start review** when you're ready to send the first AI request. Completed saved evidence is reviewable while a session runs; stopping it doesn't request a review. Select **Open Copilot** to continue the saved conversation. See [Session review](/cortiq-public/session-review/).

## Reference

### Session states

| State | Meaning | What happens next |
| --- | --- | --- |
| `Created` | Saved, not yet started. | Select `Start`. |
| `Running` | The session is active. | The selected operating type controls its behavior. |
| `RiskPaused` | A risk condition paused the session. | Automatic resumption checks global counters and ordinary start checks; it does not recheck per-account breach counters. See [risk resumption](/cortiq-public/risk-management/#watch-for-riskpaused-sessions). |
| `Paused` | Explicitly paused. | Resume explicitly. |
| `Stopped` | Stopped by you or app shutdown. | Start a new run explicitly. |
| `Completed` | Its lifetime has ended. | It does not resume automatically. |
| `Failed` | A failure ended the active run. | Inspect the error; enabled auto-restart uses its separate backoff schedule. |
| `TimePaused` | A historical schedule state. | Current playbook windows do not write this state. |

Starting again preserves earlier recorded runs. An enabled automatic restart remains visible as `Failed` while waiting, with the attempt and remaining time on the detail page.

### Approval boundaries

For Autonomous sessions, `Trade approval` can inherit the global default, require approval before opening, or allow full auto. The opening policy leaves authorized management of an existing position in place. In a rules session, **None pending** means there is no order to review. A pending broker order shows an approval request.

If you switch sessions and see **Could not load this session**, select **Reload session**. Check the market and account again before responding to an order. Only requests still pending in the open session can be approved or rejected there.

For rule-based paper trades, **Virtual Mode** hides the approval setting and preserves your broker choice. Paper fills run automatically.

Manual order submission does not use that Autonomous pending-trade approval workflow. Copilot and external tools have separate permission and execution checks; Manual mode does not bypass them. See [Agent permissions](/cortiq-public/agent-permissions/).

## What to read next

1. [Discretionary trading](/cortiq-public/discretionary-trading/) — trade from a Manual session's chart.
2. [Playbooks & data policies](/cortiq-public/playbooks-and-data/) — configure rules and their evidence limits.
3. [Execution modes & notifications](/cortiq-public/execution-modes-and-notifications/) — virtual orders, broker execution, and alerts.
4. [Session review](/cortiq-public/session-review/) — assess saved decisions and outcomes.

## Screenshots

Screenshots use sample data. Connection states and amounts are illustrative.

![Trading Sessions list with Manual and Autonomous sessions](/cortiq-public/images/screenshots/sessions__list.png)

*Session type and state remain visible in the list.*

![Create-session form with session type, playbooks, symbol, and account fields](/cortiq-public/images/screenshots/sessions__create-form.png)

*AI provider setup is incomplete in this example, so the form shows a model-configuration warning. Complete provider setup before creating an Autonomous session.*

![Saved Autonomous session with chart and recorded trade statistics](/cortiq-public/images/screenshots/sessions__detail.png)

*Illustrative saved session. Simulated values are not customer trading results.*

## Related

- [AI providers](/cortiq-public/ai-providers/)
- [Risk management](/cortiq-public/risk-management/)
- [MCP and agent integration](/cortiq-public/mcp-and-agent-integration/)
- [Trading cycle: session architecture](/cortiq-public/trading-cycle/session-architecture/)
