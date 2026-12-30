---
status: current
title: Licensing & support
description: Cortiq trial and license options, activation on two machines, refunds, and where to get help.
sidebar:
  order: 10
---

This page covers how the Cortiq license works and where to go when you need help. By the end you'll know what the license includes, how activation and re-verification behave, and which support routes are public versus private.

## What this is

Cortiq offers a **€20 monthly subscription** and a **€199 lifetime license** with all future Cortiq desktop updates. One key activates up to **two machines**, such as a desktop and a laptop. Broker fees and AI-provider usage are separate.

The license gates starting sessions, backtests, research runs, and managed data-file builds. Viewing and preparation remain accessible when the license is not valid. Live, virtual, and broker-demo sessions all require a valid license; backtesting is not a license-free exception.

Public support runs through the Cortiq GitHub repository. Account-specific or license-sensitive issues go through direct email — never post sensitive details in a public issue.

## How it fits into Cortiq

| Surface | Where | Use it for |
| --- | --- | --- |
| License activation | `Setup` → `License` (in the app) | Activate, check status, re-activate. |
| Purchase | [`cortiq.trade/#pricing`](https://cortiq.trade/#pricing) | Buy a key; it arrives by email. |
| Bug reports | GitHub Issues | Reproducible bugs and feature requests. |
| Usage questions | GitHub Discussions | How-to and workflow questions. |
| Installer | GitHub Releases | Current public Windows installer (`Cortiq-win-Setup.exe`). |
| Sensitive issues | `support@cortiq.trade` | Activation, account, payment, security. |

## How to use it

### Buy and activate

Choose a license at [Cortiq pricing](https://cortiq.trade/pricing). Stripe handles checkout. Cortiq emails your `CRTQ-XXXX-XXXX-XXXX-XXXX` key when it confirms your payment or trial signup.

Open `Setup` → `License` in the desktop app, paste the key, and confirm. The key activates on first launch and can be activated on a second machine — two activations total.

For the full first-install walkthrough, see [Installation & activation](/cortiq-public/installation-and-activation/).

### Start or cancel a 10-day trial

When **Start 10-day free trial** is available on [Cortiq pricing](https://cortiq.trade/pricing), select it and enter your email and payment details in Stripe. The Cortiq license costs **€0 at signup**. Checkout shows the first billing date and the **€20 monthly** price before you confirm.

Activate the key from the signup email. Cortiq sends a reminder before the first bill. To avoid the first charge, open **Manage billing** in either email and confirm cancellation in Stripe before the trial ends. Keep the same activation key if you continue. A confirmed payment extends its access.

### Understand the license gate

Cortiq checks the license saved on your computer and periodically verifies it online. The **License** page shows the current status. A session can still show the time of an earlier failed check.

If the service is unreachable or Cortiq cannot identify this computer, the last confirmed status stays in place. Paid licenses can work offline for up to 14 days after verification. Trials allow up to 24 hours. Neither window extends an expiry date or overrides a confirmed denial.

If a session stopped for a license check, open **License** and select **Recheck license**. If Cortiq cannot identify your computer, try again shortly. Once access is confirmed, check whether the session restarted and review any open positions. A successful license check alone does not confirm that a session is running.

:::caution
Activate a valid license before starting a session, backtest, research run, or data-file build. A historical simulation still uses a licensed start path even though it sends no broker order.
:::

When the license is effectively invalid, the app shows a **non-dismissible red banner** until you re-activate or connectivity restores a valid verification. The banner copy is static; it carries no operator or AI text.

### Get a refund

Cortiq offers a **14-day refund** on the lifetime purchase or the first monthly payment. To request it, email `support@cortiq.trade` within 14 days of that payment.

### Get help with setup

Email `support@cortiq.trade` if you have questions or get stuck. We can hop on a call to help. If we can't get setup working, we'll refund your purchase.

### Open a bug or feature request

Use [GitHub Issues](https://github.com/simeon-vanov/cortiq-public/issues/new/choose) for anything reproducible. A good bug report includes the Cortiq version, what you did, what you expected, and what actually happened. Include screenshots when the UI matters.

Do not post license keys, account identifiers, or payment details in public issues.

### Ask a usage question

Use [GitHub Discussions](https://github.com/simeon-vanov/cortiq-public/discussions) for how-to questions, workflow patterns, or open-ended product feedback. Discussions are also where the community shares playbook design and configuration tips.

### Contact support privately

Email `support@cortiq.trade` for:

- Activation issues that require account access.
- Refund requests within the 14-day window.
- Moving the license between machines.
- Security disclosures.
- Anything that involves personal or payment-sensitive data.

## Reference

### What the license includes

| Item | Detail |
| --- | --- |
| Price | €20 per month or €199 once. |
| Updates | Desktop updates during monthly access, or all future desktop updates with the lifetime license. |
| Machines | One key, up to two activations. |
| Refund | 14 days from the first payment, via Stripe. |
| Key shape | `CRTQ-XXXX-XXXX-XXXX-XXXX`. |
| Grace window | 14 days fail-open between successful re-verifications. |
| Licensed starts | Sessions, backtests, research runs, and managed data-file builds. |

### Public support channels

| Channel | URL | Use it for |
| --- | --- | --- |
| Issues | https://github.com/simeon-vanov/cortiq-public/issues/new/choose | Reproducible bugs and feature requests. |
| Discussions | https://github.com/simeon-vanov/cortiq-public/discussions | Questions, workflow ideas, community conversation. |
| Releases | https://github.com/simeon-vanov/cortiq-public/releases/latest | Current public installer and release notes. |
| Email | support@cortiq.trade | Activation, refund, or account-specific help. |

### What not to post in public issues

- License keys.
- Personal payment data.
- Security vulnerabilities.
- Sensitive account identifiers.

## Common questions

**Can I run Cortiq on two machines?**
Yes. One key activates up to two machines. Activate on each from `Setup` → `License`.

**My red banner won't go away.**
The license is effectively invalid — either not activated, or more than 14 days since the last successful backend verification. Re-activate from `Setup` → `License`. If activation succeeds and the banner persists, email support.

**Can I run a session if the licensing backend is down?**
Yes, while an otherwise-valid license is within the 14-day grace window since its last successful verification. Backtests also require a valid license.

**I want a refund.**
Email `support@cortiq.trade` within 14 days of purchase. The Stripe charge is refunded.

**Where do I find release notes?**
On the [Releases](https://github.com/simeon-vanov/cortiq-public/releases/latest) page. Each release has a notes section describing what changed.

## What to read next

1. [Installation & activation](/cortiq-public/installation-and-activation/) — first-install activation flow.
2. [Backtesting](/cortiq-public/backtesting/) — historical replay setup, costs, and simulation limits.
3. [FAQ](/cortiq-public/faq/) — fast answers to common evaluation, setup, and operational questions.

## Related

- [Documentation map](/cortiq-public/documentation-map/)
- [Glossary](/cortiq-public/glossary/)
