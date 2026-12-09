---
status: current
title: Instrument profiles
description: Save or generate instrument profiles in a package and inspect current analysis, run history, and freshness before reuse.
sidebar:
  order: 60
---

Instrument profiles describe an instrument's recurring behavior. Find saved profiles, generation settings, and run history in the instrument's profile package.

## What this is

Instrument profiles store persistent knowledge about how a market typically behaves. Charts show what's happening *now*; instrument profiles explain what's *normal or unusual* for that symbol over time.

A profile can include volatility character, range behavior, session tendencies, recurring structural habits, and longer-lived notes that help interpret the instrument correctly.

A profile package holds the generation settings and run history for one instrument. Each successful generation or Copilot save adds a version to that history. Sessions select the package and read its latest valid profile.

Use a single package to keep the versions of one profile together. Create another package for a different focus, such as a specific session window or playbook setup.

## How it fits into Cortiq

Instrument profiles are reusable support layers attached to sessions. Review them when their evidence or market assumptions change; a recent save does not make old research current. Keep current external news in sentiment reports and prepared technical analysis in preparation reports.

For the broader support-layer model, see [Supporting context](/cortiq-public/trading-cycle/supporting-context/).

## How to use it

Use an instrument profile when recurring behavior provides relevant context. It helps the AI judge:

- Whether price behavior is stretched or typical.
- Whether a move is unusually aggressive for this market.
- How much session behavior matters for this symbol.

### Generate and inspect a profile

1. Open `Preparation` → `Instrument Profiles` and select or create the package for your symbol.
2. To study a specific situation, enter a **Focus**. For example, enter “Measure the range and follow-through in the first hour after London opens. Compare it with the preceding hour.” Select a playbook version if its setup should guide the profile. Leave both fields empty for a general profile.
3. Review the lookback, optional data access policy, Skills, and validity settings. Confirm the generation provider in **Setup** → **AI Providers**, then save the recipe.
4. Select `Generate` on the package detail page.
5. Review the focus, candle coverage, and cited Learnings. For timed packages, expand the new run under **Instances** to see the evidence and validity for that version.

The current profile and each saved version show their analysis and available measurements in dedicated sections. If generation fails, the last valid profile stays available.

Cortiq measures the requested candle windows and looks up relevant saved Learnings for the instrument. A partial sample can still produce a profile. Its evidence details show coverage gaps, unavailable measurements, and related findings whose original scope differs from your focus.

### Read a Learning claim

Open **Behavior and events** to see a Learning's finding and follow the source link. When closing measurements are available, each horizon shows the number of measured closes, the median percentage change, the range containing the middle half of closing returns, and the counts of up, down, and unchanged closes. The observation count refers to the Learning's sample. The number of measured closes depends on the horizon.

The year arrows show whether the median closing change was above, below, or equal to zero at each horizon. A dash means the year's median is unavailable for that horizon. Open **Full statement** to read the original saved wording.

### Find a profile saved by Copilot

1. Ask Copilot to save the profile for your instrument. Cortiq creates a package on the first save or uses the existing package when the instrument has one. If the instrument has multiple packages, name the package to use.
2. Open `Preparation` → `Instrument Profiles` and select the package. If the list is already open, select `Refresh`.
3. Check the current analysis for the newly saved profile. Packages with timed validity also show dated versions under **Instances**.

### Check validity before reuse

Packages with timed validity use each version's effective time and deadline. A saved version without a deadline inherits the package duration. View dated versions under **Instances**. To set a fixed deadline for the package, use **Package validity override**. Clearing it restores the package duration.

To set one deadline across the package’s runs, choose the date and local time under **Package validity override**, then select **Save override**. To restore the usual duration, select the button labeled with the package’s validity hours. After either change, recheck freshness and the date of the underlying evidence.

### Reuse a saved profile in backtests and live sessions

1. Open **Preparation** → **Instrument Profiles** and select the package.
2. Select **Edit**, enable **No expiry**, and save the package.
3. In the backtest, select the same package and check the profile row in **Artifact Coverage**.

**No expiry** uses the latest saved profile for all dates, including before it was saved. Use this mode for content that applies throughout the periods you replay. Saving or generating a new usable profile replaces the current profile for new backtests and live sessions. The package retains previous versions and completed replays retain the profile they used.

For dated generation, the run's evidence cutoff limits the candle sample. Cortiq withholds the current Learning library when it generates a backdated focused profile because that library can include later research.

### Verify the result

Confirm that generation added a run for the correct instrument with the expected effective date, freshness state, and output names. Review the latest valid analysis separately. A package alone, or an older profile still visible, doesn't prove the latest generation succeeded.

## Reference

### Important distinction

Keep recurring behavior in the profile. Use sentiment for changing external news and preparation for current technical structure. A short-lived directional call needs those more timely layers.

### Compare to other support layers

| Layer | Typical content horizon, not saved validity | Best for |
| --- | --- | --- |
| Instrument profile | Weeks to months | Persistent symbol behavior. |
| Preparation package | Hours to days | Slower-moving prepared analysis. |
| Sentiment report | Hours to a few days | News, macro, positioning. |

## What to read next

1. [Supporting context](/cortiq-public/trading-cycle/supporting-context/) — how the support layers fit together.
2. [Sentiment reports](/cortiq-public/trading-cycle/entities/sentiment-reports/) — for shorter-lived external context.
3. [Preparation packages](/cortiq-public/trading-cycle/entities/preparation-packages/) — for cached analysis.

## Screenshots

Screenshots use sample data. Connection states and amounts are illustrative.

![Instrument Profiles package list with the Create package entry point](/cortiq-public/images/screenshots/profiles__packages.png)

*The demo starts with no profile packages. Create a recipe before generating a saved output.*

## Related

- [Sessions](/cortiq-public/trading-cycle/entities/sessions/)
- [Trading cycle: overview](/cortiq-public/trading-cycle/overview/)
- [Glossary](/cortiq-public/glossary/)
