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

Use a single package to keep the versions of one profile together. Create a separate package when the same instrument needs a different recipe, such as a different lookback or set of skills.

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
2. Review the description, linked skills, optional data access policy, and lookback. Confirm the generation provider in `Setup` → `AI Providers`.
3. Check the refresh mode and validity settings, then save the recipe.
4. Select `Generate` on the package detail page.
5. Inspect the new run's effective date, freshness badge, generator, trigger, and recorded token usage. Expand it to see output names and generation stamps.

The detailed analysis shows the latest valid profile. Expand a run in `Instances` to read that version's saved analysis, including expired and historical versions. If generation fails, the last valid profile stays available.

### Find a profile saved by Copilot

1. Ask Copilot to save the profile for your instrument. Cortiq creates a package on the first save or uses the existing package when the instrument has one. If the instrument has multiple packages, name the package to use.
2. Open `Preparation` → `Instrument Profiles` and select the package. If the list is already open, select `Refresh`.
3. Check the current analysis for the newly saved profile. Packages with timed validity also show dated versions under **Instances**.

### Check validity before reuse

Packages with timed validity use each version's effective time and deadline. View dated versions under **Instances**. To set a fixed deadline for the package, use **Package validity override**. Clearing it restores the package duration.

### Reuse a saved profile in backtests and live sessions

1. Open **Preparation** → **Instrument Profiles** and select the package.
2. Select **Edit**, enable **No expiry**, and save the package.
3. In the backtest, select the same package and check the profile row in **Artifact Coverage**.

**No expiry** uses the latest saved profile for all dates, including before it was saved. Use this mode for content that applies throughout the periods you replay. Saving or generating a new usable profile replaces the current profile for new backtests and live sessions. The package retains previous versions and completed replays retain the profile they used.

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
