---
status: current
title: Installation & activation
description: Get a Cortiq license, run the Windows installer, and activate your key.
sidebar:
  order: 60
---

This page takes you from buying a license to a running, activated Cortiq install. By the end you'll have the desktop app open and ready for [First 30 minutes in Cortiq](/cortiq-public/first-30-minutes/).

## What this is

Cortiq offers a **€20 monthly subscription** and a **€199 lifetime license**. One key activates up to **two machines**. Cortiq emails your key after it confirms your payment or trial signup through Stripe. See [Licensing & support](/cortiq-public/licensing-and-support/) for trial, cancellation, and refund details.

The app is distributed as a Windows installer — `Cortiq-win-Setup.exe` — through GitHub Releases. The installer is signed by **Decode The Trade Ltd**. Windows SmartScreen may still show a protection screen while a new release builds reputation; verify the publisher before continuing. Activation happens inside the app: you install once and paste your key once.

## How it fits into Cortiq

| Step | Where | Outcome |
| --- | --- | --- |
| 1. Get a license | [Cortiq pricing](https://cortiq.trade/pricing) | A `CRTQ-XXXX-XXXX-XXXX-XXXX` key emailed to you. |
| 2. Download the installer | [GitHub Releases](https://github.com/simeon-vanov/cortiq-public/releases/latest) | `Cortiq-win-Setup.exe` on disk. |
| 3. Run the installer | `Cortiq-win-Setup.exe` (click past SmartScreen) | Cortiq appears in the Start menu. |
| 4. Activate | `Setup` → `License` inside the app | License state is active. |

After activation, the rest of first-day setup happens in `Setup` → `MT5 Accounts`, `Setup` → `AI Providers`, and `Library` → `Sessions`.

## How to use it

### 1. Get a license

Choose a license at [Cortiq pricing](https://cortiq.trade/pricing), then complete Stripe Checkout. Check your email for the `CRTQ-XXXX-XXXX-XXXX-XXXX` key. You can activate the same key on a desktop and a laptop.

### 2. Download the installer

The current public build lives in GitHub Releases:

- Latest release page: https://github.com/simeon-vanov/cortiq-public/releases/latest
- Direct download: https://github.com/simeon-vanov/cortiq-public/releases/latest/download/Cortiq-win-Setup.exe

Download `Cortiq-win-Setup.exe` to the Windows machine that will run Cortiq. Install it on the same machine as your MetaTrader 5 terminal if you intend to trade live.

### 3. Run the installer

Double-click `Cortiq-win-Setup.exe`. Confirm that Windows shows **Decode The Trade Ltd** as the verified publisher. SmartScreen may still show a protection screen while a new release builds reputation; if the publisher matches, choose **More info → Run anyway** to continue. The installer is per-user and needs no admin rights; it installs in a couple of clicks and adds a Start-menu shortcut.

Check the [release page](https://github.com/simeon-vanov/cortiq-public/releases/latest) for the version, release notes, and download assets. Verify the installer's publisher before running it.

Cortiq now appears in the Start menu.

### 4. Open Cortiq and activate

Launch the app. If prompted to choose whether to share product analytics, select **Continue without sharing**, or check **Share product analytics from this desktop** and select **Share and continue** if you want to opt in. Complete that choice before continuing to the workspace.

Open `Setup` → `License` and paste the key from your Cortiq activation email. Cortiq verifies the key and records the activation on this machine. The optional email field supports activation on two machines.

When the License page shows the activation as active, you're done. Cortiq stores the state locally.

### 5. Move on to first-day setup

The next pages to read:

- [MetaTrader 5 integration](/cortiq-public/mt5-integration/) — connect Cortiq to your MT5 terminal.
- [AI providers](/cortiq-public/ai-providers/) — configure at least one provider.
- [First 30 minutes in Cortiq](/cortiq-public/first-30-minutes/) — guided walkthrough to a virtual session.

## How license enforcement works

Cortiq checks your license locally and re-verifies it against the backend periodically. The re-verification is **fail-open with a 14-day grace window**: if the backend is briefly unreachable, an otherwise-valid license keeps working as long as it was successfully verified within the last 14 days. After 14 days with no successful re-verify, sessions are blocked until verification succeeds again.

A valid license is required to **start any MT5-bound session** — including virtual and broker-demo sessions. Starting backtests, research runs, and managed data-file builds also requires a valid license. When the license is effectively invalid, Cortiq shows a non-dismissible red banner.

:::note
Prop-firm evaluation accounts run on the broker's demo server. They still need a valid license to start a session. Backtests also require a valid license.
:::

## How updates work

Cortiq checks the public release feed and downloads available updates in the background. A staged update waits for you to select `Update to <version>` in the top bar. Applying it restarts Cortiq and requires a safe window with no active session or open trade. Downloading an update does not apply it automatically.

## If Cortiq cannot open a pre-release database

The startup message shows the database path. To keep the history from that install, close Cortiq and disconnect any MCP clients that use the database. Keep a backup of the database together with any matching `-wal` and `-shm` files. Use the pre-release build that last opened the database to recover your history from a copy.

To start fresh, keep that backup and move the original database and its matching files out of the data folder before reopening Cortiq. The app creates an empty database. You can then activate your license and set up your connections.

## Reference

| Field | Where | Notes |
| --- | --- | --- |
| Price | [Cortiq pricing](https://cortiq.trade/pricing) | €20 per month or €199 for lifetime access. |
| Machines per key | `Setup` → `License` | One key activates up to two machines. |
| Key format | `CRTQ-XXXX-XXXX-XXXX-XXXX` | Four groups; activated on first launch. |
| License page | `Setup` → `License` | Shows current state and the activation form. |
| Installer | `releases/latest/download/Cortiq-win-Setup.exe` | Velopack installer; always the current build. |
| Enforcement | — | Fail-open re-verify, 14-day grace; sessions, backtests, research starts, and data-file builds are licensed. |

## Common questions

**How many machines can I run on one key?**

Up to two. Activate the second machine the same way — paste the key in `Setup` → `License`.

**Activation fails — what's wrong?**

Check, in order:

- The key was copied exactly as issued (no leading or trailing whitespace).
- The machine has internet access for license verification.
- The release you installed is current.
- You haven't already activated two machines on this key.

If none of those resolve it, continue to [Licensing & support](/cortiq-public/licensing-and-support/).

**Can I get a refund?**

Yes. Email `support@cortiq.trade` within 14 days of purchase, or use the [online withdrawal form](https://cortiq.trade/legal/withdrawal/). See [Licensing & support](/cortiq-public/licensing-and-support/).

**Does Cortiq need to be installed alongside MT5?**

Yes, on the same Windows machine, if you intend to trade live. The MT5 bridge uses local ZeroMQ and assumes both processes share the same OS.

## What to read next

1. [First 30 minutes in Cortiq](/cortiq-public/first-30-minutes/) — your next stop after activation.
2. [MetaTrader 5 integration](/cortiq-public/mt5-integration/) — wire in MT5 before any trading.
3. [AI providers](/cortiq-public/ai-providers/) — configure at least one provider.

## Screenshots

Screenshots use sample data. Connection states and amounts are illustrative.

![License activation page with a sample active license](/cortiq-public/images/screenshots/installation-and-activation__activation-dialog.png)

*Example activation record. Keep your own license key private.*

## Related

- [Getting started](/cortiq-public/getting-started/)
- [Licensing & support](/cortiq-public/licensing-and-support/)
- [FAQ](/cortiq-public/faq/)
