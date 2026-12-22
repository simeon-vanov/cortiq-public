---
title: Playbooks & data access policies
description: Understand how playbook rules, data access policies, and verified inputs work together in Cortiq sessions and backtests.
status: current
sidebar:
  order: 30
---

Playbooks define the rules Cortiq applies to a trading decision. Data access policies define the market inputs it can use. This page explains how those choices fit together and what compatibility checks establish.

## What this is

A **playbook** describes setup, entry, invalidation, risk, and management rules. Its saved default execution policy supplies the data scope for those rules.

A **data access policy** defines allowed timeframes, candle-history limits, exact indicator selections, and additional context such as calendar, account, risk, and trade-history inputs. You manage reusable policies under `Tools` → `Data Access Policies`.

Older documentation calls these objects data packages. The current application uses `Data Access Policies`; the links to the older documentation pages remain available.

The distinction matters when you investigate a decision. A rule can be clear while its required data is missing. A policy can permit the right data while the current source fails to deliver it. Cortiq checks configuration and actual inputs separately.

## How it fits into Cortiq

| Item | Its role | Where you work on it |
| --- | --- | --- |
| Playbook | Defines the trading rules and required supporting outputs. | `Preparation` → `My Playbooks` |
| Execution policy | Defines access to the inputs used for assessment, entry, and management. | The playbook's `Execution policy` card, or `Tools` → `Data Access Policies` |
| Indicator selection | Identifies the calculation, version, timeframe, parameters, outputs, and record count. | The policy's `Indicators` section |
| Preparation package | Defines how a preparation report is generated, with its own policy and recipe. | The `Preparation` page |
| Session or backtest | Applies the selected playbooks and actual effective policy to current or replay evidence. | [Sessions](/cortiq-public/sessions/) or [Backtesting](/cortiq-public/backtesting/) |

A saved policy can serve several playbooks and sessions. New session and backtest setup can inherit the selected playbooks' shared saved default. Conflicting defaults require an explicit selection; backtests label deliberate overrides. Existing runs retain their selected playbook versions.

## How to use it

### Draft a playbook with Copilot

In a standard Copilot chat, describe the strategy and ask Copilot to create a playbook draft. Copilot saves the rules and any proposed execution policy as an editable draft while you stay on your current page.

Copilot uses built-in guidance when you create, edit, or review a playbook. It helps you spell out what confirms a setup, what triggers entry, and what would make Cortiq wait or pass. For a saved playbook, you can ask, “Walk through an entry, a wait, and a pass. Which rule decides each one?”

Open the draft under **My Playbooks** to review any open decisions. Use **Validate** to check policy coverage and **Save draft** to save the playbook as inactive.

### Update a saved playbook with Copilot

In a standard Copilot chat, name the saved playbook and ask Copilot to apply the specific changes. Review and approve the proposed update, then check the saved version Copilot reports. If you have unsaved edits open, the editor keeps them visible and tells you when a newer version is available.

On the current playbook’s detail page, use **Active** to change its availability. The switch saves immediately and keeps the existing version.

### Author the rules and execution policy together

1. Open or create a playbook in **My Playbooks**.
2. Write the strategy rules and identify the required inputs.
3. In **Execution policy**, select a saved policy or define the candle windows and indicator selections for this draft. Set exactly one timeframe to **Primary** and the remaining timeframes to **Secondary**.
4. Under **Inputs**, select the Preparation, Sentiment, and Instrument Profile packages the rules use. Mark required inputs as **Required**.
5. Under **Schedule**, set the entry window in hours and minutes, the active days, and the time zone. Leave the hours empty for an all-day window. Use the optional first and last active dates to limit which days the playbook can open on.
6. Select **Validate** and review the findings. **Save Playbook** pins the policy, package links, and schedule in the new version.

On a saved version, select **Generate Artifacts** to generate all its enabled linked packages in one request. Open the package to change its generation skills, recipe, or data policy. Each package reports its own outcome.

### Prepare research for a setup

In a new or edited playbook, open **Setups and research**. Leave it empty for discretionary decisions. To describe a recurring opportunity, enter a name and what would make it recognizable, then choose **Add setup**. You can define up to eight setups.

Set one preferred symbol. Under **Apply to**, choose the entire playbook or a named setup. Cortiq suggests current Learnings using shared wording and the primary timeframe. Read the finding and its scope before choosing a role and selecting **Attach**. You can save up to 24 links.

- **Context** describes the market background.
- **Support** and **Caution** highlight evidence for and against the idea.
- **Execution** highlights entry or management research.
- **Required consideration** asks the AI to explain its use or a mismatch. Review can flag an unanswered request. This role cannot permit or block an order.

Save the playbook to pin the conclusion. If a finding changes, review the new conclusion before removing the old links and attaching it again. Removing a setup removes its links from the draft. Earlier versions keep their references.

**Attached first, then library matches** allows Cortiq to look for other relevant evidence. **Attached only** limits automatic selection and prevents additional AI library lookups for the decision. When multiple playbooks share a decision, the stricter mode applies. Cortiq prioritizes required considerations and supplies up to three initial findings within the packet size limit. A missing finding is unknown evidence. Select **Create research draft** to prepare a question you can edit before starting a study.

Enable Learnings when starting a backtest to use either mode. A replay can include general research completed after its market dates. For comparisons, keep the same playbook version, library, model and replay settings. The AI can still make different decisions.

### Evaluate saved situations

Open **Evaluate saved situations** from the chart evaluation page. Select a Decision Learning and one or more review situations. Choose a model and repeats, then check the requested AI turns before starting. This uses saved context and sends no orders.

You can also compare two models or, for a single compatible situation, change the text of the Playbook while keeping the original constraints. These exploratory comparisons do not validate a warning. See [Track recurring decision mistakes](/cortiq-public/session-review/#track-recurring-decision-mistakes).

### Build and rerun personal decision benchmarks

Save specific historical decision cutoffs into a personal benchmark when you want to see how a Playbook or Learning edit changes decisions on the exact same situations.

1. Select **Add to benchmark** from **Evaluate on chart**, a **Backtest** cycle, **Speed-1** mechanical results, or a **Review** decision, or use **Import batch** inside a benchmark to preview and import a validated local JSON set. Saving spends no model capacity and sends no orders.
2. Open the benchmark from the Instrument Hub **Benchmarks** tab, the sidebar **Benchmarks** page, or the linked benchmarks card on a Playbook, Learning, or Research detail page.
3. Select **Run baseline** to evaluate every saved cutoff independently and pin the first complete run as your reference.
4. Edit and save a new Playbook version, or review and save a Learning. Cortiq flags linked benchmarks with specific badges such as **Entry rule changed**, **Research ready to review**, **Research may have changed**, or **Pinned finding changed**.
5. Select **Run again** to rerun every saved case with frozen launch-time Playbook and Learning snapshots.

The comparison opens on **Changed** decisions first so you see what moved beside the frozen pre-decision chart. Behavior changes (action, direction, levels, management, trader agreement, and expected behavior) stay separate from fixed-trade historical payoff and cost of filtering (losses avoided, gains missed, and net R change). Stored historical outcomes stay hidden from the model and stay collapsed in the report until you select **Reveal outcome**. Incomplete runs withhold full-set totals and cannot be promoted to reference until resumed or retried.

You can also inspect, create, capture, import, compare, and launch Decision Benchmarks from Cortiq Copilot or external MCP clients (for example `list_decision_benchmarks`, `compare_decision_benchmark_runs`, `import_decision_benchmark_cases`, and `start_decision_benchmark_run`). Read tools keep protected outcomes hidden unless `includeProtectedOutcomes` is explicitly enabled, and benchmark runs execute through the running desktop app so the single active-run slot and progress banner stay synchronized.

### Evaluate a Playbook on a historical candle

1. Select **Evaluate on chart** from a saved Playbook or from **New Playbook** or **Edit Playbook**. The workspace requires a Data Access Policy with one **Primary** timeframe. After setup loads, the chart opens on that timeframe and uses the first preferred symbol if the selected feed supports it.
2. Pan left to load earlier candles, or use the chart toolbar to change the view. Select a closed candle and choose **Evaluate candle** beside **Trading model**. The button shows a spinner and stays disabled while the evaluation runs. The right price axis marks the selected close, and the chart dims the area after your selection. The assessment uses the Playbook's policy and data available through the selected close, with an empty simulated account.
3. Read the result in Copilot. The chart draws the proposed entry, stop, target, or waiting conditions when the assessment supplies them. Expand **Evidence** to see and highlight the details. Expand **Inputs sent** to inspect what reached the trading model.
4. Ask Copilot to change a Playbook rule in the working copy. Evaluate the same candle again and ask Copilot to compare the two runs.

Ask Copilot to check a candle price or a time range on the selected feed. Give the date and time zone. Copilot can read additional completed candles through the selected close and distinguish them from the inputs used in the original evaluation. Select a later candle to ask about later data.

To audit what the trading model saw, ask Copilot to review the inputs sent for an evaluation in the open workspace. It can read the captured system prompt, market and strategy data, and assessment schema for each round. It reports redacted text and omitted images when relevant.

When you select a newer candle, the previous evaluation's cited price levels stay on the chart with their evaluation time until you evaluate the new candle.

Use the back arrow to return to the Playbook. Edits from the workspace opened in **New Playbook** or **Edit Playbook** appear in that form. For a saved current version, choose **Save revision** to keep your evaluation edits as a new version. Historical versions support trying edits in the workspace.

Each finished evaluation leaves a summary in the Playbook's Copilot chat. Reopen the chat to compare decisions across candles. If the evaluator kept waiting after a price level was crossed, ask which condition changed and where it came from.

### Move to the next trigger on the chart

1. Select a historical candle and choose **Evaluate candle**. Cortiq evaluates the draft at that close, including any unsaved edits.
2. Choose **Move to trigger**. The chart advances using the same one-minute candles and host rules as an autonomous backtest. The candle on the displayed timeframe forms as those minutes are processed. Simulated orders, fills, stops, targets and exits carry forward.
3. Check the trigger reason, the local and UTC times, and the chart when it stops. Choose **Evaluate trigger** when you're ready for the model to assess that moment.
4. Choose a decision under **AI cycles** to revisit it. Open **AI cycle dialogue** to see the recorded inputs and response. Review **Simulated position events** for fills, stops, targets and other changes between decisions.

If the available history ends first, Cortiq shows that no further trigger was reached and keeps the cycles you already evaluated. You can select a different closed candle to begin another scenario.

For a watch that requires a close above or below a level, the chart shows the first price that qualifies at the feed's tick size. The original level stays in **Chart evidence**. For example, a reference at 3736.45 can require an M15 close of 3737.35 or higher after the volatility buffer. A forming candle can cross both prices without confirming the watch.

Before moving to the trigger, check what the model plans to do if the setup confirms and when it would pass. Cortiq asks the model to prepare permitted entries early and explain what waiting could cost. Your Playbook's required confirmations still apply.

In **AI cycle dialogue**, look for `costOfWaiting` in the inputs. When levels and space allow, it compares the room to a nearby chart level now and at the first qualifying close. It holds the spread constant and compares executable entry and exit prices. A buy opens at Ask and closes at Bid. A sell opens at Bid and closes at Ask. These prices already include the spread. A pullback can leave more room. A later close farther along the move can leave less. The example level is only a possible obstacle. The actual close, fill price and trade costs can differ.

The historical **Daily Volume Profile** combines closed M1 data across the broker day at your selected bin width. At the maximum setting of 256 bins, Cortiq can process a wide day in batches. Smaller custom limits still apply to the entire day. Missing minutes can leave a replay snapshot incomplete.

### Step through a saved Playbook with MCP

Keep the desktop running with the historical feed connected. A standalone MCP client can use `playbook_evaluation` for one separate simulation without opening the chart workspace. The saved rules and any open chart evaluation stay unchanged.

1. Use `prepare` with a new evaluation ID, the Playbook ID and current version number, account ID, symbol, and the starting close and end time in UTC. Use completed minutes. Keep the ID to check progress.
2. Use `start` with the returned step token. The desktop uses the saved data policy and the configured trading model.
3. Poll `status` while the state is `Running`. When it becomes `Ready`, use `move` with the latest token. The cursor advances without a model call. The previous decision keeps its original time.
4. At `TriggerReady`, use `evaluate` with the new token to assess that trigger. If a response is interrupted, check `status` before retrying.
5. Use `stop` to end the simulation. The desktop also stops it after 30 minutes without a request. After a desktop restart, prepare a new simulation.

Each `start` and `evaluate` requires your approval for real AI usage. The replay approximates price movement from one-minute candles and may omit unavailable broker charges. All orders are simulated.

### Try a rule change during replay

Ask Copilot to change the working copy. For example, “Remove the second confirmation from the entry rule. Leave the stop and target rules unchanged.” Editing alone leaves the replay paused.

- Choose **Reassess here** to test the revised rules at the current chart time. You can also ask Copilot to reassess here.
- Once the chart has advanced, choose **Restart from first candle** to test the revised rules from your original selection. Step through the new triggers to see how the sequence changes.

Both choices end the previous simulation, start with an empty simulated account and use trading model capacity for one assessment. The saved Playbook stays unchanged until you save a revision.

Expand **Earlier draft at this close** to compare decisions when a previous draft was evaluated at the same time on this feed and instrument. Earlier positions, orders or settings may also have influenced the outcome. Selecting an earlier **AI cycle** only changes what you inspect. The chart time stays in place.

### Read compatibility and runtime status separately

**Validate** checks the rules against the selected policy. Opening a playbook reads a matching saved result. A fresh AI compatibility review can use provider allowance.

The card groups missing configuration, clarification questions, and validation failures. Expand `View full policy configuration` to inspect exact candle counts and indicator settings. A failed or incomplete AI review doesn't prove compatibility and doesn't mean the strategy itself is wrong.

Start and Resume check the actual effective policy against the selected playbook versions. Confirmed missing required inputs and invalid configuration block launch. Clarifications and incomplete reviews remain visible warnings. During execution, Cortiq checks the delivered data again at the current live or replay time.

`Inputs available` describes checked inputs. `Waiting for signal` additionally requires evidence that an entry condition remains unmet. Neither status promises that a trade will occur or be profitable.

### Use Cortiq indicators

Cortiq calculates built-in indicators from MT5 OHLCV candles. It doesn't import arbitrary custom indicator buffers from your MT5 terminal.

Select an exact catalogue version and configure its timeframe, parameters, outputs, record count, `Required` or `Optional` status, and whether provisional values are allowed. Saved selections don't automatically switch to a newer version.

Open `Tools` → `Indicators` to inspect an indicator's explanation, calculation requirements, outputs, and trading guidance. Prompt-presentation settings belong to that exact version and affect every policy referencing it. They change how values reach the AI, rather than the underlying calculation or chart series.

### Keep preparation generation separate

A preparation package has its own recipe and data policy. Its generation review checks the analysis prompts, custom instructions, and linked skills against those generation inputs.

Execution consumes the resulting report when the playbook requires it. Cortiq checks the report's instrument, analysis type, effective time, certified inputs, and expiry. It doesn't automatically copy every raw input used to create the report into the execution policy.

For example, using an H4 preparation bias doesn't alone require H4 execution candles. A trading rule that directly evaluates H4 candles does require those candles in the execution policy. See [Supporting context](/cortiq-public/trading-cycle/supporting-context/) for report selection and validity.

## Understand missing inputs

A policy setting grants access; it doesn't prove successful delivery. Required candles need complete closed history at the decision cutoff. Required indicators need the exact calculation and usable output. Required reports need valid coverage and expiry. Calendar, account, history, and risk inputs also need verified delivery when the rules require them.

Missing entry inputs block new-entry decisions. Management has its own input requirements; available entry data doesn't automatically permit AI management. Protective exposure controls remain available. A blocked replay pauses with a reason and saved checkpoint rather than advancing past the missing evidence.

Inspect `Input checks and data requests` in the decision or session evidence for the required input, what arrived, and the next action. Correct the policy when access is insufficient; correct the source or report coverage when delivery is missing.

## What to read next

1. [Playbook design guide](/cortiq-public/trading-cycle/playbook-design/) — write rules that identify their required evidence.
2. [Data access policy design guide](/cortiq-public/trading-cycle/data-package-design/) — choose and validate the input scope.
3. [Data access policies](/cortiq-public/trading-cycle/entities/data-packages/) — look up policy fields and status meanings.

## Screenshots

Screenshots use sample data. Connection states and amounts are illustrative.

![Playbook editor with identity and strategy sections](/cortiq-public/images/screenshots/playbooks-and-data__playbook-editor.png)

*The sections organize authored rules; they are not four sequential runtime calls.*

![Data Access Policies list with saved reusable policies](/cortiq-public/images/screenshots/playbooks-and-data__policy-list.png)

*Select and review the policy appropriate to the workflow inputs.*

## Related

- [Backtesting](/cortiq-public/backtesting/)
- [Sessions](/cortiq-public/sessions/)
- [Supporting context](/cortiq-public/trading-cycle/supporting-context/)
- [Glossary](/cortiq-public/glossary/)
