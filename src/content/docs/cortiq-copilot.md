---
title: Cortiq Copilot
description: Use the in-app assistant with page-bound context, saved conversations, research evidence, and explicit action approvals.
status: current
sidebar:
  order: 20
---

Copilot helps you inspect evidence, prepare changes, and work with Cortiq tools from a conversation inside the desktop app. Start from the relevant page so the chat has the right instrument, entity, or session context.

## What this is

Copilot is an assistant you direct. It reads Cortiq data, explains results, and uses the tools available in the current context. It can help prepare playbooks, data policies, preparation, profiles, sentiment, and research. Available actions vary by page and authority.

Conversations retain their originating context. Opening a different page doesn't silently turn a research chat into a trading chat or replace one instrument with another.

## How it fits into Cortiq

The dock works inside Cortiq without an external MCP client. Choose its provider, connection mode, model, and default thinking effort under `Settings` → `Copilot`. Provider credentials and connection setup live under `Setup` → `AI Providers`.

Copilot doesn't run an autonomous trading loop. [Sessions](/cortiq-public/sessions/) own trading lifecycles and execution authority. The standalone chart gives Copilot market-inspection and annotation tools without creating a session or allowing trades.

## Before you begin

- Configure and authenticate a connection in [AI Providers](/cortiq-public/ai-providers/).
- Select that provider and `API` or `Subscription` under `Settings` → `Copilot`, then save the model settings.
- Review [Agent permissions](/cortiq-public/agent-permissions/) for the local provider's `Auto` or `Review` mode.
- Open the instrument, saved entity, session, backtest, or chart you want to discuss.

## Use the dock

1. Select the Copilot toggle or press **Ctrl+K**.
2. Check the chat's context chip before sending your request.
3. Describe the task and the result you want. Attach a relevant [skill](/cortiq-public/skills/) explicitly if its instructions should apply.
4. Inspect the answer, evidence cards, and any proposed action. Approve or save the specific change when required.
5. Open the resulting entity or run to verify its saved state.

Use the composer model and thinking-effort selector to choose settings for subsequent turns. A change doesn't alter an active request. Attach skills from your library when you want Copilot to use them. Cortiq automatically supplies its built-in guidance when you [write or review a playbook](/cortiq-public/playbooks-and-data/#draft-a-playbook-with-copilot).

Dedicated Review conversations use the configured Review model and verified maximum effort. Their saved scope and evidence tools remain pinned. See [Session review](/cortiq-public/session-review/) to prepare, start, or reopen one.

### Look up information from a connection

1. Open **Settings → General → Connections**. Choose **Add Open Market Journal** or **Add custom MCP server**.
2. For Open Market Journal, create a personal access token in [Open Market Journal MCP access](https://openmarketjournal.com/puzzles/profile/mcp). Paste it into the bearer token field. For a custom server, use its public HTTPS Streamable HTTP endpoint and the authentication supplied by the server.
3. Select **Test and discover** to review the available tools. Choose the lookups you want this connection to offer, then select **Save reviewed tools**.
4. Open an ordinary Copilot chat with a supported AI connection. Select **Connections** beside **Skills** and choose the tools for this chat.
5. Ask for the information you need. For example, ask Open Market Journal for Daily Context on a specific trading date. Read the endpoint and complete arguments on the approval card before selecting **Allow once**.

The connected server receives the approved arguments. Your selected AI provider receives the returned excerpt. Credentials are stored on this Windows device. A local subscription adapter can still send the excerpt to its underlying AI provider. Check **External sources** in the chat for retrieval dates, available citations, and lookup outcomes.

Custom servers can use no authentication, a bearer token, a named API key header, or OAuth with a registered public client and loopback callback. Use fixed URL parameters only for public values such as a region. Enter secrets in the credential or custom header fields. Open Market Journal uses its personal access token option in Cortiq.

Connections are attached to a specific chat. Skills and page context cannot attach them. Dedicated Review, preparation, replay, and automated workflows do not offer these lookups. A change to the AI connection may require permission to share existing chat history. You can start a fresh chat if you want to keep those excerpts with the original provider.

To pause a connection, select **Disable** in Settings. To clear its local credentials, select **Disconnect**. For a bearer token, you can also revoke the token on the service that issued it. Detaching or removing a connection does not remove citations already saved in a chat or recall data already sent.

### Keep the chat on the right context

When you navigate away from a started chat's context, Copilot names the current page and the chat's original context. The composer waits for your choice:

- `Start a new chat here` creates a fresh conversation for the visible page.
- `Keep current chat` keeps the original scope and shows a warning. The context chip links back to its origin.

An empty chat follows navigation automatically. A page action such as discussing a research result can start a fresh chat for that result. Wait for the active reply to finish, or stop it, before switching through a page action.

Knowledge detail and review pages for the same saved entry share its context. A different entry or research study has its own context. Keep the original chat when continuing that discussion; start a new one when the task belongs to another entity.

### Inspect progress and stop a response

Each turn has an activity disclosure with its phase, elapsed time, tool steps, safe result summaries, and outcomes. `Waiting for AI`, `Thinking`, and `Writing response` describe observed activity; they don't expose private reasoning.

Use `Stop` to cancel an active response. Completed tool results remain in the saved turn. Stopping doesn't undo changes that already completed, so inspect the resulting entity before retrying a mutation.

Saved conversations restore their messages and recorded activity. A provider reconnection restores bounded earlier context rather than guaranteeing every old detail is in the next request. Reopening a chat also doesn't recreate every inline chart or mounted-chart annotation; return to the source evidence when needed.

In `Library` → `Copilot chats`, Copilot can inspect your current filters, result counts and up to 50 visible chat headers. This page view contains no conversation messages and offers no actions to pin or delete chats.

### Attach files

Select the paperclip in the composer to attach up to 20 files to one message. Each file appears as a chip you can remove before sending.

| File | Limit | How the model receives it |
|---|---|---|
| PNG or JPEG image | 4 MB | As an image |
| Text, CSV, JSON, Markdown, log or code file | 30 MB | As text, marked as your data rather than instructions |

Text chips show an estimated token count. The model's context window is the real limit: an API connection stops a request that doesn't fit, and a subscription connection shows the provider's own error. MT5 journal logs saved as UTF-16 are read correctly. PDFs, Office documents and other binary files aren't supported.

Your saved message lists the attached file names. The file contents go with that message only, so attach a file again if a later chat needs it. Attachments aren't available with `/task`, `/debate` or in Review conversations.

### Dictate a message

Select the microphone, speak, then select it again to stop. Recording stops automatically after three minutes. Cortiq transcribes your speech in English on this computer and adds the text to the message box, so you can correct it before sending. Audio is never saved or uploaded.

Dictation uses the NVIDIA Parakeet Unified EN 0.6B speech model. The first time you select the microphone, Cortiq offers a one-time 663 MB download. You can also download or delete the model under `Settings` → `Copilot` → `Voice input`.

If Cortiq reports that the microphone is blocked, open Windows `Settings` → `Privacy & security` → `Microphone` and allow desktop apps to use it.

## Keep notes

`Knowledge` → `Notes` holds informal markdown notes: half-formed ideas, questions to check later, or a useful answer you want to keep. Notes are unverified. Cortiq never uses them as evidence and never shows them to Autonomous sessions or backtests.

1. Select `New note`, or select the note icon under any finished chat message to start a note from its text. A note saved from a chat keeps a link back to it.
2. Write in markdown. Add `#tags` to group notes, and type `[[` to link a note, chat or Learning. A link to a note that doesn't exist yet creates it when you open the link.
3. Select `Save` or press `Ctrl+S`. Use `Preview` to see links as chips and the notes that link to this one.

In a chat, you can ask Copilot to save something to your notes or to find and read a note, for example “save that to my notes” or “what did I note about London fakeouts?”. Copilot writes notes under its own name, links them to the chat, and can add to its own notes but never change yours. It treats note text as your unverified notes, not evidence. Notes aren't available to Copilot in Review conversations, Tasks, manual backtests or the standalone Chart.

A link to something that was deleted stays as crossed-out text. Deleting a note is permanent. If a note changed while you were editing it, for example because an external MCP client added to it, Cortiq keeps your text and asks you to reload before saving.

## Check application logs

1. Open the Dashboard, then open Copilot and start a new chat there. This gives Copilot access to the current desktop logs.
2. Describe what failed, when it happened, and your time zone. For example, send “Research stopped at about 14:30 today, Sofia time. Check the Cortiq application logs from 14:20 to 14:40 for warnings or errors. Cite the relevant timestamps and log references and tell me what they show.”
3. Check that the reply covers the time window you gave. If Copilot found matching entries, look for timestamps, log references, and which conclusions come directly from the evidence. If the search found no matches, ask what part of the logs it was able to check.

Copilot reads selected excerpts from local desktop logs. The excerpts it reads go to your configured AI provider. Use a Dashboard chat if you were troubleshooting from replay, standalone Chart, or a read-only Research conversation.

If you want to report the issue, ask Copilot to prepare a bug report from the relevant entries. Review the draft for private information, then submit it yourself using the linked public GitHub form.

## Work with research evidence

### Search your Learnings and app help

Ask Copilot to find Learnings relevant to a setup, compare findings, or browse your saved library. Search covers indexed Learnings across the library; a chart or session limits market knowledge to its instrument. Copilot can inspect the supporting sections and look for conflicting findings before applying a conclusion.

When a saved Research Learning is too large to read in full, Copilot can use a compact version. It keeps the finding, setup, case counts, closing results, price movement, limits and open questions together. Ask which group and time window match your chart. A search result alone doesn't mean the AI used the Learning.

To check the cost of waiting, ask Research to compare two candle closes **on the same cases**. For example, how much movement remained between the first and fourth closes? New studies measure each change relative to the original setup price before taking the median. Check how many cases had both closes, the spread of results, and what happened after a higher or lower first close. Two separate medians can't answer this question.

When reviewing a Learning draft, check which questions the finding covers and which remain open. Save the Learning to make it available to sessions. A draft stays with its study.

For app questions, ask how to complete a task, such as “How do I pause a backtest?” Copilot searches the bundled official documentation and links to the relevant public page. Documentation explains the app; it doesn't provide market evidence.

Indexing and semantic search run locally. Retrieved text is included in the request to your configured AI provider when Copilot uses it. An incomplete index or unavailable semantic search is reported, so an empty result doesn't prove your library contains no relevant finding.

In **Evaluate on chart**, **Use Learnings** starts on. Turn it off before starting a replay to assess the Playbook without library context. Standalone MCP evaluations can opt in with `selection.useLearnings`. Check the decision for which Learnings were supplied and which the AI cited.

In a backtest, Learning access follows the run's `Use Learnings` setting. Enabled runs and chart evaluations use current general knowledge, including later research, while individual examples and outcomes respect replay time. See [backtest setup](/cortiq-public/backtesting/) before interpreting those results.

### Inspect a research study

From an instrument or research page, Copilot can inspect the current instrument's managed data files, saved questions, measured results, and analysis revisions. Research context stays bound to that instrument.

Use these requests for different outcomes:

- **Choose a study:** select `Suggest next research`. The recommendation explains its question, rationale, evidence, limitations, and data needs.
- **Prepare data:** select `Prepare research file`, review the inserted composer request, and send it. File preparation includes checking the build and preview; it doesn't authorize starting a study.
- **Prepare the study:** open a saved Research draft from the instrument or follow-up action. Use `Discuss/change in Copilot` to save questions and `Check measurements in Copilot` to check their definitions. Review the saved study, then select `Approve and start research` yourself. Copilot cannot approve or start it.
- **Discuss a result:** ask what its saved measurements establish, where outcomes are unavailable, and what to test next.
- **Measure another window:** request a supported analysis revision on the frozen population. The revision remains exploratory and doesn't replace the original finding.
- **Draft a Learning:** request a practical conclusion, then inspect its wording and cited evidence under `Saved Knowledge`. Select `Save Learning` explicitly to publish it.

A recommendation, saved draft, measurement check, approved run, and saved Learning are separate outcomes. Opening a draft or completing a Copilot turn does not start research. See [Research](/cortiq-public/research/) for the full workflow and measurement limitations.

## Plan several studies as a Task

Open **Library → Tasks** to create or track a multi-step Task for one instrument. In an ordinary Copilot chat with an API or Subscription connection, use `/task` to request a proposal. For example, type `/task Plan three separate GOLD research runs` and include the question for each run and the date range.

The number beside **Tasks** counts Tasks in **Running** or **Waiting**. A badge with an exclamation mark counts Tasks that need your input.

If a proposal has invalid fields, Copilot receives the validation message and can correct the proposal in the same conversation.

Check that **Planned work** has one research step per study. Use **Edit** if you need to change the plan or limits. Choose **Start Task** to approve the displayed limits and queue the first step. Open the Task to see each step’s progress and respond to items under **Needs you**.

The **Journal** shows milestones, questions, results, and failures. Expand **Copilot turn details** to see routine start and completion events.

To change an unfinished Task's numeric limits, open **Budget and mandate → Edit limits**. For research, you can increase or decrease planned runs, retries, follow-ups, and questions per run. You can also change limits such as Copilot turns, attempts per step, and simultaneous long-running steps. The form shows the limits that apply to the Task's approved work.

Choose **Review limits**, check the proposed changes and plan coverage, then choose **Save limits**. Used runs and turns remain charged. If the Task is paused, choose **Resume** when you're ready. Copilot revisits unresolved research that has room for another attempt and checks the repair before queuing it. Completed studies and earlier attempts stay in the Task history.

For a stopped Task, choose **Budget and mandate → Edit limits and reopen**. Adjust the limits and select **Save and reopen** after reviewing the changes. The same Task returns to **Paused** with its study history and run charges. Select **Resume** when you're ready to continue.

After a Copilot turn makes no progress, Cortiq retries once if the Task stays **Running** and idle for two minutes with approved work pending. The **Journal** records the retry, which uses one Copilot turn from the Task’s budget. If the retry fails or also makes no progress, open **Needs you** to give Copilot direction.

Task Copilot can inspect and reuse suitable managed research data. If a shared file needs changes, the Task can create its own file for the planned study within the approved dates. When a retry needs a file build, it can first prepare the linked draft, then build or repair its own file and collect the required earlier bars. The Task journal shows the build result. Copilot checks the preview and rechecks the study with the repaired inputs.

In Copilot or a Task, ask for comparable active or completed Topic Research before starting a study. Copilot can compare saved dates, session definitions, and question rules, then give you the matching run and linked draft IDs. In a Task, these reads use its approved instrument and replay cutoff.

For new searches with custom market sessions, the Task can save the exact local hours and time zones on the editable study draft. Copilot uses those saved sessions when it checks the study.

When research questions fail, Task Copilot can read each affected question ID and its saved findings. New reviews also identify the code location or saved occurrence behind a finding when available. If the question needs a different definition, Copilot can prepare a linked revision and check it before launch. For a verified detector error or temporary provider failure, a linked retry can keep the same rules and data. The retry uses the Task's existing allowance and preserves the original study and its successful measurements. A valid measurement with no matching setups stays in the results.

To measure a different horizon on the same saved setups, include the completed research run or draft reference and the requested measures in a planned step. For example, ask for closing change and upward and downward travel after eight observed bars. With automatic research approval and reuse of the same saved setups in scope, the Task saves a separate exploratory result on the source study. The original setups, measurements, and outcome cutoff are preserved. The step links to the source run, and the Task journal identifies the saved result.

Task Copilot can find saved backtests, session runs, published Reviews, and Learnings for the Task's instrument. Replay Tasks use evidence that ends before their first approved window.

Before a replay, ask Task Copilot to check recorded M1 coverage for the approved account and dates. The report shows scheduled trading hours and missing minutes in UTC. MT5 supplies the current weekly schedule. Replay can use a verified historical closure that matches the account, server, and instrument.

A Task closes out after its steps and final Copilot turn settle. **Results** includes the saved outcomes, including failed and cancelled attempts.

## Inspect charts and saved trading data

On a mounted chart, ask Copilot to inspect the instrument and timeframe in its context, request historical candles for a named period, or annotate a level or zone. Chart annotations explain an idea; they don't place an order or establish a validated strategy.

The standalone chart remains an analytical workspace without trade execution even when Copilot draws on it. To discuss a particular session or historical backtest, open that source first and start a chat there. Tools and execution boundaries differ between those contexts.

For saved trading history, ask for a concrete period and comparison, such as “Compare my closed-trade results by day this week.” Copilot can use recorded trade analytics and inline charts where those tools are available. Check the included accounts, time range, and source before interpreting a total.

In a live chat, paste a public URL and ask Copilot to read it. For market data, ask for the source's observation date as well as the value. Historical replay uses evidence bounded by the replay time.

### Analyse candles in Manual replay

Select **Mark candles for Copilot** in the replay chart, then select a completed candle to add it to the composer. The draft shows the candle's UTC opening time and the chart's local time. Send the message when you're ready.

An earlier candle uses the evidence available by its close. Your replay stays where it is. Chart changes and simulated orders are unavailable during that inspection. Return to the current view for those actions and to continue the active plan.

Add several candles to inspect each at its own close. Start the message with `/compare-candles` to see how those readings changed through the latest selected close. If the replay view moved while you were drafting, clear the selection and add the candles from the current view.

### Request an independent debate

Start your message with `/debate` and a question, such as `/debate What supports entering now, and what supports waiting?` Copilot sends the same captured evidence to two separate analyses and uses a third model call to compare their conclusions. The result is advisory. If a stage fails, Copilot shows that the debate is incomplete.

## Review changes and approvals

Copilot actions don't all share one approval rule. Some validated operations run directly, some require an action card, and some produce an unsaved editor proposal or a feature-specific draft. Playbook management, trade actions, session controls, settings changes, observation deletion, and Learning maintenance include protected operations.

When a card asks for approval, review its actual scope before accepting. Denial, cancellation, or expiry denies that gated action. A saved capability grant doesn't approve a trade or publish Knowledge.

The local provider's `Auto` mode removes routine provider prompts for enabled local access; it isn't a web-only setting or a folder sandbox. `Review` exposes provider permission requests subject to existing grants and the request policy. Cortiq's risk, validation, and execution-authority checks apply in both modes. See [Agent permissions](/cortiq-public/agent-permissions/) for the distinct boundaries.

## Verify the outcome

Open the created or updated entity, saved research result, or execution record. Confirm that its values and status match your request. An assistant message saying “done,” a rendered proposal, or an accepted approval card doesn't replace that saved result.

If a turn fails, inspect its visible failure and completed activity before retrying. For a rejected or unavailable model, refresh the available models and verify the selected provider connection. For an unavailable research input, correct the selected file or dates rather than treating missing evidence as a finding.

## What to read next

1. [Agent permissions](/cortiq-public/agent-permissions/) — distinguish provider access, action approvals, and execution authority.
2. [Research](/cortiq-public/research/) — prepare inputs, inspect measured findings, and save a Learning.
3. [AI Providers](/cortiq-public/ai-providers/) — configure the connection used by Copilot.

## Screenshots

Screenshots use sample data. Connection states and amounts are illustrative.

![Copilot dock showing a saved chat and a page-context choice](/cortiq-public/images/screenshots/cortiq-copilot__dock.png)

*A saved demo chat opened from another page asks you to choose its context. No model turn was sent for the capture.*

## Related

- [Instrument Hub](/cortiq-public/instrument-hub/)
- [Skills](/cortiq-public/skills/)
- [Backtesting](/cortiq-public/backtesting/)
- [MCP and agent integration](/cortiq-public/mcp-and-agent-integration/)
- [Activity](/cortiq-public/system-messages/)
