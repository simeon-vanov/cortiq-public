---
title: Research
description: Investigate one market with managed data files, measured research questions, saved results, and explicitly reviewed Learnings.
status: current
sidebar:
  order: 10
---

Use research to investigate how one market behaves, inspect the historical evidence, and decide what to save as a Learning. This guide takes you from a prepared dataset to reviewed findings.

## What this is

Research turns a question into observable setup rules, finds comparable historical occurrences, and measures what happens afterward. Cortiq keeps your original intent alongside the questions derived from it. Measurements and AI explanations are saved separately, so an explanation failure doesn't erase completed measurements.

A study describes the selected instrument, files, dates, and setup. It doesn't place trades. Mixed responses, a narrow sample, or no consistent response are useful findings when their scope and limitations are clear.

## How it fits into Cortiq

Start from the market's [Instrument Hub](/cortiq-public/instrument-hub/). Its `Data` tab holds reusable research datasets; its `Knowledge` tab starts research and holds saved Observations and Learnings. The research-run count opens `All research` for that instrument. Select a run to reopen its results.

Research establishes what happened around a defined condition. [Backtesting](/cortiq-public/backtesting/) evaluates a playbook through historical trading decisions. A saved Learning supplies evidence for further work; it doesn't validate a trading strategy or authorize a session.

## Before you begin

- Configure Copilot for drafting and measurement checks, then the `Research & Knowledge` route in [AI Providers](/cortiq-public/ai-providers/).
- Connect an [MT5 account](/cortiq-public/mt5-integration/) with history for the instrument and period you need to build a dataset.
- Verify your license before building files or launching research.
- For a new occurrence search, prepare at least one built managed data file for the instrument, with the columns and dates your question needs. Saved-evidence follow-ups use the earlier study's retained results.

## Prepare a managed data file

A managed file is a reusable dataset definition and its built Parquet data. Reuse a suitable built file across studies; rebuild it when its definition, script, or required coverage changes.

1. Open the instrument's `Data` tab and select `Create your first file`, or edit an existing file.
2. Set its name, timeframe, MT5 account, and history period.
3. Choose candle columns and any Cortiq indicators. For custom columns, describe the calculation, source columns, when the value becomes available, and required earlier history.
4. Select `Generate script with AI`, or use the default template for base and indicator columns. Custom calculations need a script that implements them. Save the file.
5. Select `Build parquet`. Inspect the build message, preview rows, and coverage before starting research. Use the data viewer when the first rows aren't enough to check a column.

Cortiq computes selected indicator columns locally. The build script consumes those values; it must not recalculate the indicators. Build checks also test whether a custom value depends on later candles. A column name or plausible preview alone doesn't establish that it was available at setup time.

Saving changes marks the file `NeedsBuild`. A failed rebuild preserves the previous valid build, but it doesn't make the edited definition ready. Rebuild successfully before using the changed file. To correct empty or incorrect columns, open `Edit` and use `Fix script with AI` with a concrete description of the problem.

## Start research

### Choose the starting point

On the instrument's `Knowledge` tab, choose the action that matches your goal:

| Action | Use it when |
| --- | --- |
| `Research a topic` | You have a behavior, condition, or market period to investigate. |
| `Gather observations` | You want to find factual occurrences in the selected history, with an optional research focus. |
| `Research similar observations` | You want to build a study from one saved Observation. |
| `Gather evidence` | You want more comparable evidence for a saved Learning. |

An Observation or Learning supplies context. It doesn't count as a completed study or remove the need for measured evidence.

### Set the scope

Choosing a research action creates a saved draft. Work through **Intent**, **Scope**, **Questions**, and **Approve & start**. The draft saves automatically; opening it or discussing it never starts research.

1. In **Intent**, describe the behavior and decision you want to investigate. For example: “Study H1 closes above the previous day's high. Compare movement over four and twelve bars, including differences by breakout size.”
2. In **Scope**, choose the evidence basis. **New occurrence search** finds cases in selected files and dates. A follow-up also offers **Saved measurements** to analyse retained results, or **Same saved occurrences** to add supported measurements over those cases.
3. For a new search, select built data files and a **Primary data file**. Topic research retains each file's timeframe; it doesn't merge rows into one timeframe. Review **From (local date)** and **To (local date)** against the files' coverage.
4. Set **Number of distinct questions** and review any market-session comparison. The target is 1–20 distinct questions, with five as the default unless your preference differs. Multiple response horizons for one setup don't count as separate questions. Session comparisons use the saved named time zones and their daylight-saving rules.

Launch checks the instrument, build, readable data, and coverage of each required file. Resolve missing required coverage and review any disjoint-coverage warning; Cortiq doesn't invent missing candles. Saved-evidence follow-ups use the retained source evidence rather than running a new occurrence search.

### Use weekly context

Choose either workflow for a study of H1 candles against the prior broker week's high and low.

1. **Build one file with weekly context.** Enable **Previous broker week range** on the H1 file and build it. Select that file for the study. Cortiq adds the previous completed MT5 weekly levels to the H1 rows.
2. **Select separate files.** Use built H1 and W1 files from the same instrument and MT5 account. In **Scope**, select both files and set H1 as primary. Include enough W1 history to cover each previous week and the next weekly open that confirms its completion. In the question, specify that W1 supplies the prior levels while H1 supplies the setups and forward measurements.

Both workflows use available H1 candles during shortened trading weeks. A setup that requires a missing weekly range stays unavailable. Ask Copilot to prepare the study using either approach. Copilot can reuse existing files that cover the required columns and dates.

### Check the reference and lookback

For a study using prior-day levels, check whether the question means the previous UTC calendar date or the last completed UTC date with candles. The second rule can cross verified market closures, including stock weekends and holidays. A shortened date can qualify when the data verifies the session boundaries. An unexplained gap or incomplete trading date leaves the reference unavailable.

For a setup that forms before a later trigger, check where each lookback ends. For example, a retest can use trend measurements from before formation and record an interrupted search as unavailable when the question calls for that outcome.

Ordinary setup measurements use the candles the broker provided. A gap does not by itself invalidate the setup. If your question requires every slot or the very next scheduled candle, choose an exact measurement. Its missing slots matter to that measurement. For a named-session study, check where coverage starts. A gap before the session opening only affects a calculation that uses the earlier candles.

### Review questions and approve the study

1. Open **Questions** and select **Discuss/change in Copilot**. Ask for the changes you need. Copilot saves the ordered questions to this draft; wait for **Draft saved** and inspect the updated wording.
2. Expand **How it will be answered** for each question. Check its population, windows, measurements, and treatment of missing data.
3. Select **Complete preparation in Copilot**. Cortiq checks the measurements Copilot defines against the selected files or saved evidence. A method repair can receive an independent review before research starts.

   If preparation was interrupted before questions appeared in the draft, select **Complete preparation in Copilot** again. Copilot can recheck the saved preparation and tell you which inputs it still needs.

   If a selected file needs a missing column or earlier bars, Copilot can identify the affected file and the history needed for that question. In a research chat it asks whether to fix the selected file or prepare a separate file, unless you've already chosen. Extra bars provide reference history before the scoring period.

   When a build started by Copilot finishes, the result appears in the same chat. Once the chat is free, Copilot can use the verified preview to refresh the originating draft and check the same questions again. A failed build also returns to the chat for an explanation. Starting the study still requires its usual approval.

4. Resolve failed checks. Changing a question or its scope requires another check. **Draft saved** and **Measurements checked** describe different states.

   If a check needs clearer comparison groups, ask Copilot to identify which group contains the setup and which group provides the baseline. Review the revised question before checking again.

5. Select **Review study**. Inspect the exact questions, evidence basis, primary input, session clocks, and any enabled comparison policy. For a clock-window measurement, check its time zone, opening-price reference and closing cutoff.
6. Select **Approve and start research** yourself. Confirm that the result page shows the queued, running, or completed saved-evidence study.

For a new occurrence search, Cortiq checks that each question can record the groups requested for its comparison. For example, a study comparing oscillator stretch with ordinary pullbacks might also keep an `Unknown` group for incomplete history. If a question definition leaves out a required group, Cortiq identifies the gap during preparation so the AI can correct the question and check it again before launch.

If the AI names a column missing from a selected file, Cortiq sends the file and column back for correction during preparation. If the repair repeats the same gap, Cortiq shows which input is still needed.

A re-run can also correct a saved question when a rebuilt file loses a column. Cortiq holds the other questions and the saved measurement settings in place while checking the correction. Review and approve the updated draft before starting.

If Cortiq checks and rejects a correction in a standalone goal-driven draft, a new check can try to repair another requirement. The rejected requirement still shows as unresolved. An unconfirmed correction stays pending.

In the results, check which groups had measured examples at the same horizon. A stretch-versus-ordinary comparison needs both stretch and ordinary examples. An `Unknown` label records incomplete history and can have zero examples. Cortiq records absent groups and shows when the sample supports only part of the requested comparison. Overall price measurements can remain available even if a group breakdown could not be verified. A completed scan that verified zero eligible setups is a valid result.

For a standalone study, choose **Approve and start research** after checking the measurements. **Suggest next research** prepares a recommendation. Choose **Prepare research file** to reuse a suitable file or build one in the background. Cortiq checks the saved preview and posts the outcome to the same Copilot chat. Review the reported coverage and columns before starting a study separately.

You can also use a standalone MCP client with the desktop running. Read `get_research_guidance` for the same research instructions Copilot uses when planning questions and measurements. Check the managed data preview and use `research_a_topic` to save a new draft, or `get_research_draft` to review an existing one.

With `CORTIQ_MCP_ALLOW_RESEARCH_STARTS=1` on that connection, you can ask the configured Research AI to review the saved questions through `prepare_research_questions`. This can use paid model capacity. Read the draft again to see the questions and measurements. If you need to interrupt preparation, use `stop_research_question_check` with the current draft ID, revision and operation ID.

Preparation leaves the study unstarted. After you review and approve the plan, use `start_research_draft` with its exact saved revision. Follow the returned run ID with `get_knowledge_run_status` and inspect the evidence with `read_topic_research`.

Use `get_research_summary` for the overall answer and its limitations. A partial summary covers only the listed questions. Check each answer and its measurements with `get_research_candidate_evidence`. If a goal-driven study has a failed question eligible for correction, use `open_research_correction` on an opted-in connection with the run and candidate IDs. It opens a linked draft and preserves the original study. Review the replacement method before starting it.

For a study assigned to a Task, Cortiq follows the Task's approved limits. With automatic approval, Cortiq can queue a checked study as **Exploratory** when it has a usable method and coverage of the original request is still unverified. Review the saved method and the coverage notice before using these results. An exploratory result requires verified evidence before it can support a Learning. With **Ask before each research run**, open the checked draft from the Task's **Needs you** section and choose **Approve for Task**.

### Save a draft for later

Select **Save for later** and reopen the draft from **Research drafts** on the instrument page. **Active** and **Archived** separate drafts in use from those you've put aside. **Archive** retains an idle draft's questions and conversation; **Restore draft** makes it editable again. Busy or approved studies cannot be archived.

If another view has changed the draft, select **Review conflicting edits**, compare the saved and local versions, then choose **Reload saved plan** or **Save my edits**. Failed reads keep your local edits. An approved study retains its exact plan; use a follow-up or rerun for further changes.

If Cortiq cannot verify the comparison or requirements in an older approved plan, select **Prepare corrected re-run**. Cortiq opens a new draft with the original questions. Check the measurements and approve the new plan before starting.

### Build on an earlier study

From a saved result, open a follow-up draft. **Build on an earlier question** selects the question to explore, or **Original research intent** keeps the broader focus. The source study remains linked context.

Choose the evidence basis deliberately. Re-reading saved measurements does not find new cases. Adding measurements to the same occurrences remains exploratory. A new occurrence search uses the selected files and period, but overlapping earlier history still isn't independent validation.

## Follow progress and recover interrupted work

The question plan separates the target, planned questions, answered questions, unavailable questions, failures, and pending work. A measured question isn't counted as answered until its AI answer passes validation. Each question has a separate AI context, and successful saved answers survive a failure in another question. A final synthesis combines the available answers.

While a standalone study is checking a new detector, Cortiq can give the AI the failed check, try a different script and verify it again. It continues while the repair produces new work to check. Each script still runs under the same evidence and execution checks. A Task can also prepare a replacement file or revise failed measurements within its existing mandate. Completed questions stay available while the affected questions recover.

When a Task uses all three detector rewrites for a question, the checked rejection and its evidence stay visible. The same run skips another rehearsal or scan of the rejected detector. A checked linked draft can continue the question within the Task's remaining limits.

The AI writes a detector for each question. It reads the saved bars in time order and marks when the setup becomes recognizable. It also labels the event with the groups needed for comparison, such as a stretched or ordinary pullback. Cortiq then calculates the later price changes from the saved bars. You can inspect the detector under **Method & audit**.

Cortiq reviews large evidence in batches under the same saved question. A clock-window response uses the opening price and the completed slots in the selected named window. A missing slot leaves the window's result unavailable. A missing history dependency can leave an individual setup field in its declared `Unknown` group while other supported measurements remain available.

When a reviewer flags a setup, Cortiq checks its cited code or saved example against that question’s saved rules. When several questions each measure one group, their results together answer the study’s comparison. A confirmed code error goes back to the AI with the complete script and the failing example. If a question omits a group it was assigned, the repair needs a checked revision to that question. If the problem is in the input, the repair targets the affected file.

If the detector review needs a checked example and the question offers **Open correction draft**, you can check built-in rules for that question using the original frozen data. Approve the replacement before it runs. The other answers stay with the original study. Questions that still require a detector need checked examples before another scan.

For Topic and Gather research, use the action that matches the work you want to preserve:

| Action | Effect |
| --- | --- |
| `Pause` | Stops at a safe stage boundary. A current provider response can finish and save first. |
| `Continue` | Resumes the same saved study with its original intent, question target, period, frozen inputs, and completed stages. An unfinished provider response can need another call. |
| `Re-run` | Opens a new saved draft with the original questions prefilled. Review its scope, check measurements, and approve it before starting. |
| `Retry explanation` | Starts a background retry using the saved measurements. The Research header shows the retry status. |
| `Fix & continue` | Continues a repair using the saved failure. |
| `Retry failed checks` | Checks the affected questions again using the study’s saved rules and frozen data. Keeps the measurements already saved. |

After reopening Cortiq, interrupted Topic and Gather runs wait in `Paused` for `Continue`. Startup doesn't automatically restart AI calls. Closing the app stops local execution; continuing later uses the retained checkpoints.

For a Topic study assigned to a Task, Cortiq automatically retries a failed explanation once when saved measurements are available. If an explanation still fails, the Task shows `Analysis incomplete`. Open the linked study to review the saved measurements and any validated answers.

If Cortiq reports that the bundled Python sandbox is missing, use a desktop build that includes it. Then open the saved study and choose **Continue**. For an active Task with the same approved plan and no newer retry, Cortiq records the outcome on the existing Task without spending a retry slot.

## Read the saved results

Completed Topic studies open on `Results`; other execution states open on `Research questions`. Your original intent remains visible across the five views:

| View | What to inspect |
| --- | --- |
| `Results` | Saved findings, measured setup counts and reasons outcomes were unavailable, plus any interpretation and stop and target verdict. |
| `Research questions` | One question at a time: its setup-selection rules, saved closing-change and travel tables, reach table, stop and target explorer, horizon choices, and comparison with other questions. |
| `Saved Knowledge` | Copilot Learning drafts and links to Learnings explicitly saved from this study. |
| `Research map` | Re-run ancestry, cited earlier studies, later follow-ups, and associated Learning drafts or saved Learnings. |
| `Method & audit` | Frozen scope, prompts, coverage, retained setup-finder scripts, and technical diagnostics. |

Read each result at its stated bar window. The results show how many setups were measured and give the saved reasons for unavailable outcomes. An additional window measured on the same setups appears as an exploratory result. If a question could not run, the failure explains what blocked it. Expand **Technical details** for the saved error.

When a linked study uses a different date range or session setup, open it from **Research map** to read its own results. The goal summary carries an answer forward only when Cortiq can confirm that the study belongs to the same goal and covers the same scope. If the saved date range or the evidence linking the study to the goal is missing, that answer stays unavailable. Other verified answers remain visible.

In **Results**, open **Input label counts** to see how often each saved label appears in the frozen file during the study period. The table counts observed bars by file and column, including excluded setups that never reached the measured results. Blank cells have their own count. A label absent from a fully counted column has zero observed rows. The date bounds show which bars were available, and later price-response windows have their own counts.

For a question with a checked edge coverage rule, open **Method & audit** and select **Day-level audit**. Each edge has its own counts and date rows. The audit shows the first verified interaction where one occurred. A **No touch** result requires a verified level and complete coverage through the search cutoff. **Unknown** identifies missing bars, incomplete coverage, or an unavailable reference. Price responses are measured separately from these day counts.

The day audit also supports older M5 questions about a prior UTC date’s high or a frozen Asia low. For those Asia range questions, it shows the cutoff and reference bars in UTC and London time alongside the opening cohort.

### Understand the numbers

Read the setup, horizon, units, and available count before interpreting a chart.

- **Closing change** measures the final close in the chosen horizon relative to the setup close. The middle half describes the distribution of those endpoint changes.
- **Upward and downward travel** measure the highest high and lowest low during the following bars. They describe movement within the window, rather than its final close.
- **Setup ATR** scales movement by volatility at the setup. Missing or invalid normalization remains unavailable; it isn't inferred from later candles.
- **Reach counts** show how often movement reaches a stated distance, including windows that reach both sides. They don't establish which side came first.
- **Observed-bar horizons** count available market bars across validated recurring closures. They aren't always the same as elapsed clock time.

Newer price-path studies also retain movement before each first extreme and the limits imposed by candle-level ordering. Any displayed reward/risk potential describes historical paths. It isn't trade expectancy, an assumed entry, or proof that a target beats a stop.

Statistics use the complete eligible measured population. Browsable examples are a bounded selection, and missing outcome windows stay separate from measured responses. Counts across questions can overlap; adding them doesn't produce a count of independent trades. Review categorical groups and time-period variation alongside the pooled result.

For a question that asks how many events occurred, Cortiq can verify the count once it checks the full scan interval and each event's recognition time. A recognized event still counts if its later price response is unavailable. A scan with incomplete coverage leaves the exact count unavailable.

**Partially answered** means this study verified part of its goal. Open **Results** to see which requirements have evidence and which still need work. The study can keep a verified count even when every later price response is unavailable.

Distributions retain extreme values in labeled tails. A small number of examples or a concentrated central chart doesn't establish that unusual outcomes are absent. Older studies retain their saved measurements and show unavailable fields where newer evidence wasn't recorded.

### Read the stop and target verdict

A price-response question also gets a saved verdict on a narrow point: did any stop and target pair have positive expectancy after costs? Cortiq measures how far price travelled in both directions after every example, scores each stop and target pair on all of them, ranks the pairs on the earlier 60% of examples, and tests the best few on the later 40%.

| Verdict | What it means |
| --- | --- |
| `Alpha candidate` | A pair chosen on earlier data held up on later data after costs, against both zero and ordinary bars from the same period. It's a research finding that needs further validation. It isn't an entry rule. |
| `No alpha found` | There was enough data to test, and no pair held up. The page shows the largest edge the later data can't rule out. |
| `Inconclusive` | The sample can't settle it. Common reasons are too few independent groups of examples in the later data, an unknown cost, or no ordinary-bar comparison. |

Examples whose windows overlap count as one group, because they share the same price action. A pair needs at least 30 independent groups on each side of the split before it can be confirmed. A study with hundreds of examples can still be `Inconclusive` when most of them come from a few long overlapping episodes.

`Results` lists only the pairs carried to the later data, with their earlier-data and later-data results. Each question's `Explore stops and targets` section shows every pair, including the losing ones, a reach curve in ATR, and a heatmap.

When a question compares groups, such as first and repeat touches or trading sessions, each group with at least 60 examples is judged on its own examples. The more groups there are, the stronger the later-data evidence a pair needs. Smaller groups are listed but not scored.

The verdict assumes an entry at the setup close. When a single candle touches both the stop and the target, Cortiq counts the stop first. It doesn't model fills, slippage beyond the saved round-trip cost, or account risk. Studies saved before this measurement existed show `Not measured` until you choose `Measure exploratory stop/target grid` in the question.

### Separate execution from review

`Completed` means execution finished. A run can retain technical or explanation issues, and the Hub can show `Completed with issues`. Read each question's coverage and errors before treating the original request as answered.

A completed Topic study with measured findings has a separate review state. Choose one of the actions under `What's next`:

- `Draft a Learning with Copilot` to prepare a conclusion for explicit review and saving.
- `Start follow-up research` to prepare a saved draft that references this study.
- `Keep as research` to record that decision without publishing Knowledge. `Reopen review` makes it actionable again.

Opening Copilot or leaving an unstarted follow-up draft doesn't resolve the review. Saving a Learning, starting a referenced successor study, or choosing `Keep as research` does.

## Continue the investigation

Use `Discuss with AI` to inspect a saved finding with Copilot. Ask about its setup, missing outcomes, variation, or what the evidence supports testing next.

To add supported response windows to the same frozen population, use `Continue measuring saved setups` in `Research questions`, or ask Copilot for an analysis revision. Revisions remain saved alongside the original analysis. They're exploratory because the earlier outcomes have already been seen; they don't repeat discovery or create a Learning.

To change the question, files, or period, use `Start follow-up research`. The saved draft retains the source study as context. Choose saved measurements, the same saved occurrences, or a new occurrence search in **Scope**. For a new search, review the preselected files, primary file, and dates; unavailable files require explicit replacements. Check the questions and measurements, then approve the study in the draft. Referencing a study doesn't turn an overlapping test into independent validation.

A **Current** Topic Learning offers **Draft Playbook**. Save a numbered version, then use **Research this strategy** on that Playbook to compare execution candidates. Research uses the complete archived population and verified original evidence, with one original input and a current causal execution file. Selected changed rules become a new version before later untouched Validation. Its proof belongs to that exact saved version; explicit validation publication remains separate. See [Testing a saved version](/cortiq-public/instrument-hub/#test-the-selected-saved-version) for the current limits.

## Compare confirmation timing

Open the completed Topic Research run that produced your saved Learning. Ask Copilot to compare timing, such as entering at the original setup versus waiting for a qualifying close or retest. Use a current managed file that reproduces the original research population. The comparison uses the original exposed period and applies the same order terms, protection, targets, and costs across the timing variants.

Open **Confirmation timing study** and enter the saved study receipt. Compare the simulated fills, paired outcomes, avoided losses, and missed winners. **Unknown** includes setups for which a completed candle or an outcome is unavailable. Copilot can read the retained pairs by variant.

To keep a result, ask Copilot to attach the study and chosen variant to a Learning draft for the original candidate. Review the Primary evidence and the attached timing result, then use **Save Learning**.

## Save a Learning

Topic completion retains research evidence without automatically publishing Observations or a Learning. A Learning is a reviewed, plain-language conclusion backed by the saved measurements.

1. Select `Draft a Learning with Copilot` and discuss the practical takeaway.
2. Select `Review Learning draft` on the Copilot card to open it in the study's `Saved Knowledge` view. Inspect the wording, citations, measurements, scope, and limitations. Edit or reject it if the evidence doesn't support the claim.
3. Select `Save Learning` when the draft is eligible and represents the conclusion you want to retain. `Saving Learning…` appears while Cortiq checks the evidence and saves the Learning.
4. Select `Open saved Learning` to review the published conclusion and its evidence.

There is no fixed occurrence minimum for Learning review. Sample size, unavailable responses, overlapping evidence, and complete-population analysis determine how narrow the statement needs to be. Mixed directions or no consistent response can support a Learning; failed analysis or a proposed expectation cannot substitute for one.

Saving rechecks the draft and its primary evidence. Exploratory analysis revisions don't replace that primary publication evidence. A saved Learning still needs separate downstream qualification before it can support an executable trading policy.

## Verify the outcome

Reopen the run from the instrument's research log. Confirm that the saved questions, measurements, limitations, and review decision match the work you completed. A saved Learning appears under `Saved Knowledge` and opens with its evidence; an unsaved draft remains a proposal.

## Common questions

**Why does a built file need rebuilding before launch?**
An edited definition or script no longer matches the published build, required custom columns need current build checks, or the requested dates exceed its coverage. Follow the file-specific launch message, rebuild, and inspect the preview.

**Why are measurements visible but the explanation failed?**
Cortiq saves measurements and validated question answers as they finish. Open the saved study and select `Retry explanation` in the Research header. You can leave the page while Cortiq works. When you return, the header shows `Retrying explanation…` if the retry is still running. You can retry several studies at once. When a retry finishes, Cortiq sends a notification with its outcome and a link back to the study. If the study still has answers to recover, select `Retry explanation` again.

**Can research trade on my account?**
No. Research has a read-only tool surface. Generated data and setup-finder scripts run in a network-denied sandbox; the host supplies the historical data.

## What to read next

1. [Instrument Hub](/cortiq-public/instrument-hub/) — find your datasets, research history, and saved Knowledge for one market.
2. [Backtesting](/cortiq-public/backtesting/) — evaluate a playbook through historical execution.
3. [Playbooks & data](/cortiq-public/playbooks-and-data/) — understand the rules and data a trading session uses.

## Screenshots

Screenshots use sample data. Connection states and amounts are illustrative.

![Research draft wizard showing Intent, Scope, Questions, and approval steps](/cortiq-public/images/screenshots/research__draft.png)

*The Intent step starts a saved draft. Complete scope and measurement checks before human approval.*

![Instrument research history with saved drafts and recorded runs](/cortiq-public/images/screenshots/research__log.png)

*Saved drafts and executed runs remain distinct.*

![Instrument Data tab with managed historical files](/cortiq-public/images/screenshots/instrument-hub__data.png)

*Prepare the study input files here. No data build or provider generation was started for the capture.*

## Related

- [AI Providers](/cortiq-public/ai-providers/)
- [MT5 integration](/cortiq-public/mt5-integration/)
- [Session review](/cortiq-public/session-review/)
- [Glossary](/cortiq-public/glossary/)
