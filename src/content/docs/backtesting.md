---
title: Backtesting
description: Create a single-instrument historical replay, trade manually or run autonomous AI decisions, and inspect saved results and reviews.
status: current
sidebar:
  order: 60
---

Backtesting lets you practise manual trading or evaluate autonomous decisions over a historical period. This guide covers setup, artifact coverage, replay controls, recovery, and reading the saved results.

:::caution
Starting a backtest requires an active Cortiq license. Autonomous replay makes real AI requests and uses your provider's billing or subscription allowance. Copilot and requested reviews also use AI.
:::

## What this is

A backtest is a standalone replay for one MT5 account, one instrument, and one historical period. You don't need to create a trading session first. MT5 supplies historical data and broker information; replay orders stay inside Cortiq's simulator.

Choose `Manual` when you want to reveal candles and place simulated trades yourself. Choose `Autonomous` when you want Cortiq to run AI assessments and execution decisions. Both modes allow you to start without a playbook.

Autonomous replay requires an available AI model. Choose **Instructions** to supply one data access policy and optional packages for the replay. Choose **Playbooks** to replay one or more pinned versions with their saved policies, packages, and windows.

## How it fits into Cortiq

Use backtesting to inspect decisions and execution before starting a [session](/cortiq-public/sessions/). Autonomous replay uses the live continuous-assessment workflow with historical inputs and simulated execution. It still depends on the selected model, policy, playbooks, and available evidence.

Use [Research](/cortiq-public/research/) to measure recurring market behaviour across occurrences. A backtest shows what happened in a particular replay; a profitable result alone doesn't establish a repeatable edge.

## Before you begin

- Activate your [license](/cortiq-public/licensing-and-support/).
- Configure the MT5 account that supplies the instrument, historical candles, and broker specifications. Replay needs access to that account's available history.
- For Autonomous replay, save a `Backtest` provider, connection, and model in [AI Providers](/cortiq-public/ai-providers/). Backtests support API and subscription connections.
- For Autonomous replay, prepare a saved [data access policy](/cortiq-public/playbooks-and-data/) and any packages required by your selected playbooks.

## How to use it

### 1. Create the replay

1. Open `Preparation` → `Backtests`.
2. Select `New Backtest`.
3. Choose `Manual` or `Autonomous`.
4. Select the `MT5 Account` and one `Instrument`.
5. To add playbooks, select **Add playbook** and search by name. Use the arrow controls to arrange their priority.

To replay historical rules, open the Playbook, select its saved version, then select **Backtest this version**. Setup shows that saved version and keeps it when you save or reopen the draft. A newer Playbook save cannot change the requested rules. A missing or mismatched version blocks launch instead of switching to latest.

In Autonomous setup, Cortiq shows missing or invalid **Required settings** for the selected playbook version before you can start. Follow the playbook link, complete the settings in the editor, and save. Return to your draft and select **Use updated version**. The AI setup check is optional.

Choosing an instrument creates a saved draft. Later setup changes save automatically, and the Backtests list lets you reopen the draft. Starting successfully replaces the draft with the run; a rejected start preserves it. Run acknowledgements must be selected again when needed.

### 2. Choose the autonomous inputs

In **Playbooks**, expand a selected version to inspect its inputs. Each playbook wakes in its own window and receives its own assessment. To change its data policy or package bindings, save an updated version and select it in the draft. In **Instructions**, choose a run-level policy and the relevant packages. Saved older drafts retain their original settings.

Manual replay doesn't require a data access policy, AI model, or artifact coverage.

### 3. Set the period and fill required coverage

Enter `Start` and `End` under `Backtest period` in your computer's local time. In Playbooks mode, expand each playbook's coverage to see its packages and the eligible windows in its own time zone. Optional gaps leave the playbook eligible. If required gaps remain and another interval is covered, setup asks you to acknowledge the partial run.

If your playbook requires preparation for the same New York cash session, select a [package set to New York cash session](/cortiq-public/trading-cycle/entities/preparation-packages/#prepare-for-the-new-york-cash-session). The coverage grid checks the report's target session as well as its validity interval.

The grid uses the selected account's recorded historical trading dates. Dates without recorded bars are excluded, while weekends remain when that market traded. A history-read failure leaves coverage unready; Cortiq doesn't treat it as a market closure.

1. Inspect each missing cell's reason and expected coverage window.
2. Select a missing cell to queue that package and window, or select **Generate all missing** to check every playbook. A shared package and cutoff use one generation job.
3. Review the covered windows and any required gaps before starting. The saved run retains the admitted coverage and output selections for resume.

Select the same Preparation package you use for current reports. When a historical report has input warnings, open the report to see which evidence was unavailable at its cutoff. The report can still cover the required interval when it meets the playbook's preparation and validity checks. [Preparation packages](/cortiq-public/trading-cycle/entities/preparation-packages/#use-preparation-in-execution-and-backtests)

Generation runs sequentially in the background, with a limit of 90 package/date cells per attempt. You can append other missing cells while it runs. Progress and completed dates survive navigation; after an app restart, an interrupted attempt needs an explicit retry. Completed work is retained, so retrying targets the remaining gaps.

:::note
Historical sentiment generation is currently unavailable. A missing required sentiment report leaves that playbook's historical window uncovered. Historical generation uses supported package recipes and evidence available at the cutoff.
:::

### 4. Set capital, risk, and AI guidance

Set `Starting capital` and choose whether to `Apply risk management rules`.

When risk enforcement is on, expand `Risk management settings` to edit the supported limits for this backtest. The initial values come from your global and selected-account settings. Each layer keeps its own limits and UTC trading-day boundary; zero disables an individual limit. Changing the selected account reloads its defaults.

These edits belong to the draft and run. They don't change your account settings. Launch captures the risk configuration, so later changes to live defaults don't alter the run or its recovered replay.

`Use Learnings` starts off. Enable it to let Copilot and autonomous replay search your current Learning library for relevant findings. The choice is saved with the run and retained when you resume it.

:::caution
Current Learnings can include knowledge learned from data after the replay period. This introduces hindsight into general knowledge. Individual observations, example candles, and known outcomes remain limited to the current replay time. The library isn't frozen, so changes to your Learnings can affect later runs.
:::

Leave `Use Learnings` off when you want to evaluate decisions without your saved library. Copilot can still answer questions about using the app from the bundled official documentation.

For Autonomous replay:

1. Select the model and set `AI cycle cap`. To hold more than one trade on the instrument, turn on **Allow multiple concurrent trades** and set **Max concurrent trades** from 2 to 50.
2. Select `Select skills` to attach enabled guidance for `Entry`, `Management`, or `Both`, then select `Apply skills`. Attachments are explicit; the actor does not search the global skill library.
3. Add optional `Instructions` for strategy notes or special guidance. Cortiq retains these for assessments, later decisions, and resumed replay.
4. Read the run summary and acknowledge the real-cost, candle-approximation, latency, SL-first, and historical-indicator warnings.

The default is one trade. A pending order and an open position each use one slot across all playbooks. A fill keeps the same slot. A partial close also keeps it. Cancelling an order or closing a position in full frees the slot. The limit still applies when risk management is off. Risk rules and your playbook can restrict entries further. Resuming a run keeps its saved limit.

Broker-cost warnings explain estimated results. They don't require a separate cost acknowledgement.

Select `Start Backtest`. The detail page opens with the replay chart and saved run state. Start remains disabled while required model, coverage, or setup checks are incomplete.

### 5. Control manual replay

A new Manual run waits for your input before advancing. Select a timeframe in the chart toolbar, then use:

- `Next candle` to reveal the next available completed candle on that timeframe.
- `Previous candle` to restore an earlier retained replay state while auto replay is stopped. Rewind stops at the latest trade opening or the earliest retained checkpoint.
- `Auto replay` to repeat advances using `Delay` and `Candles/tick`.
- `Stop auto replay` to stop automatic advances while keeping manual stepping available.

Use the order ticket for simulated market, limit, and stop orders. Risk sizing uses simulated equity: starting capital plus realised replay P/L. Manage open positions from `Trade` with close, partial-close, and SL/TP actions.

The page-header `Pause` stops the whole run and disables stepping and trading. `Resume` enables those controls without advancing time. Leaving the detail page pauses Manual replay, and normal app close saves its checkpoint. Reopen the run and resume to continue.

Chart drawings and the selected timeframe are saved with the run. Manual replay Copilot uses the revealed replay context and simulated book; its tools don't place live orders.

When a saved plan calls for an exact retest, Copilot checks a completed
candle that opens and closes on the stated side and trades through the
level. A close through that level and a later retest can be tracked as
separate conditions.

Copilot can carry earlier analysis forward as you step through the same replay. After a rewind, the transcript still shows the original replies. New answers use analysis from the retained replay path. Use [candle selection](/cortiq-public/cortiq-copilot/#analyse-candles-in-manual-replay) to inspect an earlier close while keeping the cursor in place.

### 6. Monitor autonomous replay and recover interruptions

After you start or resume an autonomous backtest, **Preparing replay** appears above the chart while Cortiq checks historical data and sets up the replay.

When an interrupted replay can resume from a saved checkpoint, open positions and pending orders continue from that checkpoint. Check the final order history after the replay finishes. Closing a position at the actual end of the run is separate from reaching a stop or target.

Session VWAP uses the closed one-minute candles MT5 returns within the configured session. The last minute of a session counts toward that session, even when it closes at midnight. Replay can continue across gaps when those candles are enough to calculate a value. The assessment shows the last candle used and flags intervals with unobserved minutes.

Autonomous replay advances through historical M1 candles and runs assessments when its accepted local watches or scheduling conditions require them. The chart stays visible as replay advances. During an AI cycle, replay time holds and the current candle shows **AI thinking…**. The saved decision marker appears when Cortiq records the decision, and replay continues. A turn can take several minutes.

Market understanding persists independently of individual opportunities. An entry assessment can start before the AI produces a global plan or replanning response.

The AI receives available broker stop and freeze distances captured at the start of the run. These are the broker rules used for simulation. Historical costs can still be unknown. When enough prior candles have spread data, the AI also receives their median spread for comparison with the replay quote.

Entry requires usable captured broker distances and tick size. Cortiq applies those rules together with structural protection and the strategy's reward/risk limits. If the captured broker rules are unavailable, the simulator withholds the entry and records why.

Navigating away leaves an autonomous run working in the background. `Pause` lets the current AI call finish before parking replay; `Resume` continues from the committed boundary. `Cancel Run` ends the replay and keeps its recorded partial results.

Cortiq supports up to five active background backtests. Pause doesn't free an active run's slot; finish or cancel a run before starting a sixth.

After an app restart, interrupted runs with valid saved checkpoints return as `Paused`. Resume them explicitly. An interrupted provider request isn't continued mid-call. If a failed autonomous run has a valid checkpoint before the end of its period, the page offers `Resume from checkpoint`. Completed and cancelled runs don't resume; a Manual run without a valid checkpoint cannot recover.

Provider rate limits and some bounded recovery conditions also pause autonomous replay with a reason. Inspect that reason before choosing `Resume` or `Retry and resume`. Open simulated positions remain in the saved recovery state; Cortiq doesn't infer when your provider's allowance resets.

The default Autonomous replay assessment can weigh the case for a different action using the historical evidence available at the replay cutoff. When reviewing a decision, check what would have changed the action at that moment. The later outcome belongs to the replay results.

For a fixed stop and objective, the assessment can use the qualifying range of entry prices at the captured spread. Check that range when a plan calls for another close or a pullback. The approved entry conditions and simulated execution checks still apply.

An AI Trade Idea can ask for a review as price approaches a level. The review may happen before the planned entry price is available. It gives the AI time to check the setup and leaves the order conditions unchanged.

When candle data is available, the AI can compare levels the last candle crossed and closed back through, the entry prices that leave room for 1R or 1.5R, and how often recent pullbacks reached a given distance during a candle or at its close. A candle can touch a level without closing there. Those counts describe recent price movement and cannot tell you whether an order would have filled.

### Start a replay from an MCP client

Use `start_backtest` with the MT5 account ID, symbol and UTC start and end times. Set `acknowledgeWarnings` to true only after accepting the replay approximations and any AI costs. For example, add these fields to run a saved playbook with Learnings and a 200-cycle cap.

```json
{
  "sourceMode": "Playbooks",
  "playbookIds": [10],
  "playbookVersionIds": { "10": 61 },
  "useLearnings": true,
  "maxAiCycles": 200
}
```

Replace the example IDs with your own. Use the saved version ID, which can differ from its display number. Playbooks mode uses each saved version's policy and packages. Omit the separate policy ID. For partial coverage, supply the reviewed fingerprint with `acceptPartialPlaybookCoverage` and `playbookCoverageFingerprint`.

For an instructions-based replay, use `sourceMode` of `Instructions`, supply `instructions` and `dataAccessPolicyId`, and select any packages and skills. To pick a model, provide `aiProviderOverride`, `integrationTypeOverride` and `selectedModelOverride` together. For a replay you control in Cortiq, set `sessionType` to `Manual` and omit the source mode.

Set `maxConcurrentTrades` to an integer from 1 to 50 for autonomous runs. Check the saved value with `get_backtest`. Manual runs use their existing order controls.

By default, autonomous runs pause after 200 cycles. Choose 1 to 1,000. Learnings are off by default because current knowledge can include later information. Set `startingCapital` and `applyRiskManagement` to change the defaults of 10,000 and enabled. To reuse a saved risk setup, copy `riskConfigurationJson` from `get_backtest`. Omit it to load account defaults. Use a new idempotency key whenever you change settings.

### Resume a backtest from MCP

Keep Cortiq running. Call `get_backtest` with the saved run ID and check why it stopped. Resolve any provider or policy issue first. Use `resume_backtest` with the same `backtestId` and set `acknowledgeWarnings` to true only after accepting the replay approximations and any further AI costs.

A paused standalone run or a failed autonomous run with a usable checkpoint before the end can continue. The run keeps its history and cycle count. If it reached its AI cycle cap, include a higher `maxAiCycles` total, up to 1,000. For example, 300 after 200 cycles allows 100 more. Otherwise omit the cap.

Check `get_backtest` again to see progress, especially if confirmation was interrupted. Completed and cancelled runs cannot resume. Use the owning Task for a Task backtest.

## Verify the result

Open the run from Backtests and check its status, period, warnings, and recorded coverage before interpreting P/L. `Completed` means replay reached its stopping condition; check whether the AI-cycle cap shortened it.

| View | What to inspect |
| --- | --- |
| `Overview` | Live replay metrics while the run is active. Recorded performance, analysis metrics, and evidence coverage after the run ends. |
| `Trade` | Open and pending simulated positions. Manual actions require an active Manual run. |
| `History` | Closed trades, execution prices, net result, and cost evidence. |
| `Trade Ideas` | Ideas recorded by Autonomous replay, with their thesis, lifecycle, and linked decisions through the current replay time. |
| `Observations` | Saved observations and historical cycle-memory material; raw text alone isn't verified proof. |
| `Warnings` | Replay approximations, missing evidence, and run limits. |
| `AI Cycles` | Autonomous decisions, execution outcomes, and reasons an intended trade didn't open. |
| `Settings` | Autonomous run settings, selected packages, model, and saved instructions. |

Open **AI Cycles** to see each decision, its reason, and the recorded next check. Expand a group of repeated waits to inspect its individual decisions. Select a chart marker to open its full decision record. Use **Previous** and **Next** to browse the run's recorded decisions.

When a decision updates the market assessment, the saved assessment is also the one used by the next cycle. Check the decision's candle evidence for the setup stage and its reason for waiting or passing.

### Request a review

Pause or finish the replay, then select **Review** in the backtest header. Cortiq scrolls to the Review pane and starts the first review through the saved replay position. If a review already exists, the header shows its progress or assessment. Select **Review again** to start a new one.

To inspect the covered period before starting, open the lower **Review** tab. Select **Review this backtest** to start when you're ready. Manual and Autonomous backtests use the same flow.

Follow the dedicated Copilot chat and inspect the assessment and its coverage in the Review pane. See [Session review](/cortiq-public/session-review/) for the complete workflow.

## Understand the limits

Replay results depend on the historical data and broker evidence available to Cortiq.

- **Execution uses historical candle spreads across each bar.** Manual and autonomous replay build executable Bid and Ask prices from each closed M1 candle and the run-start symbol point unit (`Ask = Bid + candle spread`). Buys open at the ask and close at the bid; sells use the opposite sides. Pending order activation and protective stops or targets apply that candle spread consistently throughout the bar intrabar without requiring MT5 tick history. Older history recorded before a broker changed instrument digits uses the current symbol point unit.
- **Execution is simulated.** A candle range touching a stop or target triggers the simulated exit at the planned level. Intra-minute tick order, actual slippage, and fill liquidity aren't reconstructed. Speed-1 archives apply the candle's historical spread across each bar, refine ambiguous paths with available finer bars, and retain conservative stop-first ordering when the sequence remains unknown. Missing, zero-encoded, or Last-only spreads without Bid/Ask evidence stay unavailable in strict mode. Earlier saved results stay unchanged.
- **Costs can be estimates.** Spread is included in execution prices. Commission, swap, and separate broker fees appear as explicit charges when calculable. Missing charges are omitted with a reason and an estimated-net label; they aren't proof of zero cost. Open `Trade costs` to inspect the evidence.
- **Broker rules are captured at run start.** Current specifications and commission rules don't reproduce every historical broker schedule.
- **Historical account state isn't reconstructed.** Starting capital and replay trades determine simulated equity and risk results, rather than the account's actual past balance or margin.
- **Historical inputs have limits.** News depends on available historical sources, and indicators need historical-range support. Review the run's input and warning details.
- **No-lookahead applies to supplied replay evidence.** Chart, candle, artifact, and Manual Copilot reads are bounded by the revealed cursor. This doesn't remove a model's pre-existing knowledge or turn an approximate replay into proof of future performance.

### Record a verified broker holiday closure for a Task replay

Use the broker's dated notice to verify when trading closed and reopened for the exact instrument. Record the interval in `replay-broker-closures.json` under the Cortiq desktop data directory (`%LOCALAPPDATA%\Cortiq.BlazorApp\Cortiq.BlazorApp\Data`). The file is a UTF-8 JSON array. Each entry contains these fields.

| Field | Value |
| --- | --- |
| `mt5AccountId` | The Cortiq ID of the MT5 connection approved for the Task |
| `brokerServer` | The server name reported by that terminal |
| `symbol` | The exact broker symbol approved for the replay |
| `fromUtc` and `toUtc` | UTC timestamps on minute boundaries, with the end excluded |
| `sourceUrl` | The official broker notice URL, using HTTPS |

Save file changes before restarting Cortiq. Task replay uses an interval only when the account, server, and symbol match. The coverage check reports accepted dated closures. Any missing minutes during open hours still need investigation.

## What to read next

1. [Playbooks & data](/cortiq-public/playbooks-and-data/) — prepare the playbooks and policy for an autonomous replay.
2. [Research](/cortiq-public/research/) — investigate whether a market observation repeats across occurrences.
3. [Session review](/cortiq-public/session-review/) — interpret saved evidence and evaluate suggested improvements.

## Screenshots

Screenshots use sample data. Connection states and amounts are illustrative.

![Standalone Backtest setup with execution mode and replay period](/cortiq-public/images/screenshots/backtesting__new.png)

*Choose replay inputs and authority before starting. No replay was started for this capture.*

![Saved backtest result with chart and evidence tabs](/cortiq-public/images/screenshots/backtesting__detail.png)

*The chart and results belong to a saved simulated run.*

![Manual replay chart and simulated position ledger](/cortiq-public/images/screenshots/backtesting__manual-replay.png)

*Inspect the recorded positions and levels before drawing conclusions from a result.*

## Related

- [Sessions](/cortiq-public/sessions/)
- [Risk management](/cortiq-public/risk-management/)
- [AI providers](/cortiq-public/ai-providers/)
- [Glossary](/cortiq-public/glossary/)
