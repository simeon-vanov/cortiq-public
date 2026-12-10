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
4. Select **Validate** and review the findings. **Save Playbook** saves the rules and policy together.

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

### Step through a Playbook replay on the chart

Use **Start replay** to follow a decision through subsequent triggers, simulated fills, and exits. Use **Evaluate candle** to inspect a single historical close.

1. In **Evaluate on chart**, select a closed candle as the starting point. Check the historical feed, instrument, trading model, and any required packages.
2. Set **Replay end** to a historical time after the selected close and choose **Start replay**. Cortiq captures the current Playbook rules, including unsaved edits, and pauses after the first AI decision.
3. Choose **Evaluate next trigger** to continue. Cortiq processes the same one-minute candles and trigger rules as an autonomous backtest. The chart follows the replay as it advances through simulated fills, stops, targets, and exits until the next AI decision or the replay end.
4. Choose a decision under **AI cycles** to see its trigger, time, and outcome. Expand **AI cycle dialogue** when available to inspect the model's inputs and response. Review **Simulated position events** to see what happened between decisions.

Each decision uses the simulated orders and positions carried forward from earlier steps and the market data available at its trigger time. Changing the chart timeframe changes the display while the replay continues to use one-minute candles. Choose **Stop replay** to end the scenario and change its inputs for a new run.

If the replay reaches the end of its available history before the next trigger, review the final status and the cycles that completed. If the feed cannot supply the required candles, check the selected feed and date range before starting again.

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
