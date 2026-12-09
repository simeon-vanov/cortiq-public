---
status: current
title: Preparation packages
description: Review a preparation recipe's inputs, generate a report, and inspect its saved analysis, history, effective time, and expiry.
sidebar:
  order: 50
---

A preparation package defines reusable market analysis. Generate a report from that recipe, then use the valid report as context for a session or historical replay.

## What this is

The **package** is the recipe: instrument, analysis instructions, linked skills, data policy, and expiry settings. A **report run** is one saved result with its own effective time, inputs, analysis, and deadline.

Keeping the recipe separate from its results lets you inspect what was known at a particular time. Editing today's recipe does not make an old report fresh.

## How it fits into Cortiq

Preparation can describe higher-timeframe structure, regimes, directional context, or key levels. [Sentiment](/cortiq-public/trading-cycle/entities/sentiment-reports/) supplies current external research; an [instrument profile](/cortiq-public/trading-cycle/entities/instrument-profiles/) holds slower-changing context.

A session's execution policy and a package's generation policy have different jobs. The package policy supplies the inputs needed to produce the report. Execution checks the resulting report's instrument, type, effective time, and expiry when the playbook requires it. The package's raw research lookbacks do not automatically become per-decision requirements.

## Before you begin

- Connect the source MT5 account and configure the generation provider.
- Define the actual analysis recipe and its linked skills.
- Select a data policy that supplies those instructions' required candles and exact indicators.

If the recipe asks for an unspecified indicator period or an unclear freshness window, clarify it before generation.

## Generate prepared context

1. Open **Preparation** → **Preparation** and select or create your package.
2. Review the recipe, custom instructions, linked skills, data policy, and expiry.
3. Use the input-review control to check the recipe against its policy.
4. Save the reviewed recipe. Material edits require matching input review again.
5. Select **Generate report**.
6. Open the saved run and check its analysis, effective time, deadline, and recorded input limitations.

Generation checks the actual delivered closed candles and indicators before asking the model to analyse them. A compatible configuration alone does not prove that the source returned the required data.

A completed input review can show **Inputs incomplete**. You can save the recipe and generate a report with the inputs that are available. The saved report lists missing inputs so you can see which parts of the analysis are limited.

To prepare while the market is closed, select **Generate report**. Cortiq uses the latest verified closed candles it can retrieve. Check the last candle timestamp for the date of the market evidence. The report is available as soon as it is saved. When MT5 confirms a scheduled reopening, the configured validity window starts at reopening. An explicit expiry override takes priority.

### Schedule daily reports

1. Open a Preparation package and select **Edit recipe**.
2. Set **Refresh mode** to **Daily schedule**.
3. Select **Add run time** for each time you want a report. Set a timezone for each row, such as **07:50 Europe/London** and **08:20 America/New_York**.
4. Review the inputs and select **Save Package**. Check **Next run** in **Recipe settings**. It uses your Cortiq display timezone.

Each time follows its own timezone through daylight-saving changes. Keep Cortiq and MT5 running at the scheduled time. Cortiq can start the run within five minutes of that time. A slot that passes outside that window is shown as missed.

Scheduled runs use the same recipe, evidence checks, and expiry as **Generate report**. When the market is closed, Cortiq uses the latest verified closed candles it can retrieve. A saved report lists missing inputs. Check **Activity** if generation fails. Successful reports appear in report history with **Daily schedule** as their source.

To set the schedule with Copilot, open the package and ask it to set the local time and timezone for each run. For example, “Schedule this preparation daily at 07:50 Europe/London and 08:20 America/New_York.” Copilot can also open **Edit recipe** for you or change **Review reports after they expire**.

### Prepare for the New York cash session

If your playbook requires same-session preparation, set **Market session** to **New York cash session** in the package recipe. Review the inputs, save the recipe, and generate new reports. Each report identifies the cash session it covers and the earlier cutoff for its source data. An older report with time left before expiry still needs to match the session being replayed.

For a historical replay, open the coverage grid and use **Generate all missing** if the existing briefs cover a different session. Check the report for any unresolved settings or unavailable source data before using it as setup evidence.

### Compare with reference symbols

In **Reference symbols**, add the broker symbols and timeframes your recipe should consult. For a GOLD report, you might add `[SP500]` on H1 and `GERMANY40` on D1, then ask the recipe to explain how equity markets inform the gold outlook. Cortiq reads closed reference candles from the same MT5 account at the report's evidence cutoff. The report stays focused on GOLD and can identify incomplete reference data.

For a current report, add a public source URL to the custom instructions or a linked skill when you want the report to consult that page. For example, include a published yield table and ask for the observation date alongside any quoted yield. Historical reports only use evidence available at their cutoff.

### Read historical levels in a preparation report

With a linked data policy, `Historical levels` defaults to `Standard`. The first model prompt includes a compact map of trading-session highs and lows and the current and previous day, week, month, and year ranges. Cortiq uses the report’s instrument and effective time, including when you generate a report for a past date.

When the report needs more detail, the model can request one lookup on the linked Data Access Policy's timeframes. It can check whether highs cluster near last week's high, or see how price behaved on the last visit to a band separated by a confirmed swing. A swing comparison can include relative volume or policy indicator values where Cortiq has the matching data. Check the dates and timeframes searched. If a data gap obscures the separation between visits, Cortiq can report the older observed touch with separation unknown.

Choose `Off` in the linked policy to generate the report from its configured inputs alone. A knowledge-only recipe without a linked policy continues to use its existing sources. See the [historical levels setting](/cortiq-public/trading-cycle/entities/data-packages/#historical-levels).

## Read saved reports

Use the selected-run briefing and history to inspect the intended report. Read the report's effective time and expiry alongside its content, particularly when viewing historical runs.

In **Conditional scenarios**, check the evidence for each reading and the market event that would favor it. When the evidence leaves the question open, the briefing keeps both supported readings conditional and lists the missing evidence.

Expiry recipe edits describe future reports. Read any explicit override preview before changing the validity of existing results. Extending an expiry cannot supply missing source evidence.

### Review how earlier preparations held up

Under **Outcome review**, enable **Review reports after they expire** to have Cortiq compare a report’s outlook with what the market did next.

For older reports, open **Review past preparations**, set the date range, and select **Preview reviews**. Check the count before requesting the reviews. Older reports can have limited saved evidence.

## Use preparation in execution and backtests

Attach the package through the session or playbook configuration that needs it. Required report coverage blocks execution when a usable report is missing; optional context can be absent. Report validity uses the actual effective-to-expiry interval, not merely the existence of a report on that calendar date.

Select your existing Preparation package in Backtest setup. In the coverage grid, select a missing date or **Generate all missing**. Select **Limited inputs** on a covered date to open its warnings. The same warnings are saved with the report.

Enable **Economic News** in the package's data policy to include the MT5 release schedule in historical preparation. The warnings distinguish a disabled setting from an unverified calendar response.

When the package's data policy enables **Economic News**, Cortiq reads past and scheduled releases from the MT5 calendar. Historical preparation uses the schedule for timing and keeps reported outcome figures out of the replay analysis. Live account information, trade history, and risk metrics are unavailable as historical preparation inputs.

Historical sentiment is a separate artifact and depends on a saved report that was available during the replay period.

## Verify the result

Confirm that a new saved run exists and that its instrument, analysis type, effective time, and expiry match your intended use. If required inputs are missing, repair the recipe or source and generate again; an old report still visible on the page is not proof that the latest attempt succeeded.

## Common questions

### Why do I need to review inputs before generation?

The review checks whether the recipe and selected policy agree. Runtime collection then checks whether the actual required data arrived. These checks answer different questions.

### Does attaching a preparation skill make all its raw inputs mandatory during trading?

No. Recipe inputs belong to report generation. Execution requirements come from the trading rules and their report dependencies.

## What to read next

1. [Playbooks and data access policies](/cortiq-public/playbooks-and-data/) — align rules and allowed execution inputs.
2. [Backtesting](/cortiq-public/backtesting/) — fill historical report coverage.
3. [Supporting context](/cortiq-public/trading-cycle/supporting-context/) — compare the supporting layers.

## Related

- [Sentiment reports](/cortiq-public/trading-cycle/entities/sentiment-reports/)
- [Instrument profiles](/cortiq-public/trading-cycle/entities/instrument-profiles/)
- [Sessions](/cortiq-public/sessions/)
