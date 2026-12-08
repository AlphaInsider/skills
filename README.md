<p align="center">
  <a href="https://alphainsider.com">
    <img src="https://api.alphainsider.com/img/logo.svg" alt="AlphaInsider" width="320">
  </a>
</p>

# AlphaInsider Skills

Give your AI assistant the instructions to work with [AlphaInsider](https://alphainsider.com),
research trading ideas, build strategies, and connect a brokerage account to the strategies you follow.

A skill is a reusable set of instructions, references, and optional scripts that
your assistant follows. These skills work within your assistant's tools and
permissions, from answering API questions to creating a strategy project you can
revisit in later conversations.

[Choose a skill](#skills) · [Install](#install) · [Try it](#use-the-skills) · [How it works](#how-it-works)

## Skills

| Skill | What it helps you do |
| --- | --- |
| [**AlphaInsider**](skills/alphainsider) (`alphainsider`) | Start with one entry point for API work, strategy creation, backtesting, automation, and broker connections. |
| [**Strategy Creator**](skills/alphainsider-strategy-creator) (`alphainsider-strategy-creator`) | Turn an idea into a defined strategy, evaluate it with backtests, and implement and schedule it for AlphaInsider forward testing using simulated funds. Resume or update the project later. |
| [**Broker Connector**](skills/alphainsider-broker-connector) (`alphainsider-broker-connector`) | Connect your existing brokerage account to AlphaInsider strategies. Your assistant researches the broker, sets up access, and keeps the account rebalanced across your allocations on a schedule. |
| [**AlphaInsider API**](https://api.alphainsider.com/skill.md) (`alphainsider-api`) | Work with the REST and WebSocket APIs, including authentication, market data, strategies, orders, positions, and bots. Follow current documentation for requests and trading calculations. |

**Start with `alphainsider` if you want access to everything.** It loads specialists
as needed without requiring separate installation. You can also install a
specialist directly. Strategy Creator and Broker Connector read the hosted API skill
when needed.

This repository publishes AlphaInsider, Strategy Creator, and Broker Connector. The API skill is
[hosted separately](https://api.alphainsider.com/skill.md) and maintained with the
API documentation.

## Install

Use an assistant that can load skills and read online documentation. Installation
for future conversations requires a supported skill manager or skills directory;
availability depends on your application and account.

<a id="coding-assistants-and-terminal-installation"></a>

### Ask your agent to install

Copy one prompt into your assistant. When prompted, choose installation for this
project or globally across projects. A local installation applies to that
assistant environment; a separate web account needs its own installation.

**AlphaInsider — all-in-one:**

```text
Install the latest alphainsider skill from https://github.com/AlphaInsider/skills for use in future conversations. Confirm where it was installed and whether it is ready to use.
```

**Strategy Creator:**

```text
Install the latest alphainsider-strategy-creator skill from https://github.com/AlphaInsider/skills for use in future conversations. Confirm where it was installed and whether it is ready to use.
```

**Broker Connector:**

```text
Install the latest alphainsider-broker-connector skill from https://github.com/AlphaInsider/skills for use in future conversations. Confirm where it was installed and whether it is ready to use.
```

**AlphaInsider API:**

```text
Install the latest alphainsider-api skill from https://api.alphainsider.com/skill.md for use in future conversations. Confirm where it was installed and whether it is ready to use.
```

> [!WARNING]
> If the prompt does not complete installation, use [Download and Install](#download-and-install).
> Reading a link or attaching a ZIP to an ordinary chat does not install a reusable skill.

### Download and Install

If your assistant supports skill uploads:

1. Download the [AlphaInsider ZIP](https://github.com/AlphaInsider/skills/releases/latest/download/alphainsider.zip),
   [Strategy Creator ZIP](https://github.com/AlphaInsider/skills/releases/latest/download/alphainsider-strategy-creator.zip),
   or [Broker Connector ZIP](https://github.com/AlphaInsider/skills/releases/latest/download/alphainsider-broker-connector.zip).
   Install each one you want to invoke directly.
2. Upload each ZIP through your application's skill manager, then finish
   installation and enable it. Use the downloaded file as is.
3. Start a new conversation and ask the assistant to confirm it can load the
   skill and its supporting files.

For a specific version, choose its skill ZIP under **Assets** in
[GitHub releases](https://github.com/AlphaInsider/skills/releases).
See the [installation guide](https://api.alphainsider.com/resources/agent-skill)
for web-client instructions.

<details>
<summary>Manual packaging and the hosted API skill</summary>

If a release has no skill ZIPs, or you need an unreleased branch, download the
repository's source ZIP, extract it, and open `skills/`. Compress the individual
skill folder with its `SKILL.md` and references:

```text
alphainsider-strategy-creator.zip
└── alphainsider-strategy-creator/
    ├── SKILL.md
    └── references/
```

Keep `.env`, API keys, and generated projects out of the archive. Upload one skill
folder per ZIP.

For the API skill, save the [hosted file](https://api.alphainsider.com/skill.md)
as `alphainsider-api/SKILL.md`, then compress and upload that folder. Its linked
documentation still requires web access. Use this hosted source for API skill
updates as well.

</details>

If installation is unavailable, an assistant with web access can follow the
[raw skill links](AGENTS.md#published-skills) for the current conversation. Ask it
to confirm which files it loaded and report any missing references or scripts.
You will need to load the skill again in future conversations.

<a id="use-and-update"></a>

## Use the skills

Name the skill and describe what you want to do. With the all-in-one skill:

```text
Use the alphainsider skill to help me turn this idea into an automated AlphaInsider paper-trading strategy: [describe your idea].
```

With the API skill installed directly:

```text
Use the alphainsider-api skill to explain how to retrieve my strategy's positions and display their dollar values correctly.
```

With the Strategy Creator skill installed directly:

```text
Using the alphainsider-strategy-creator skill, help me define and backtest this paper-trading idea: [describe your idea].
```

With the Broker Connector skill installed directly:

```text
Use the alphainsider-broker-connector skill to set up a connection for my [broker] account.
```

In Grok Bot, open the [AlphaInsider Strategy Creator template](https://x.ai/bot/B0YZtZvucLBawisJIWT9H) or [AlphaInsider Broker Connector template](https://x.ai/bot/X9XYUn6dar3vB3B_NKWZb)
and select **Add to Grok Bot**. Open your copy and tell it which broker you use.
The [Grok Bot guide](https://api.alphainsider.com/resources/grok-bot) walks through setup.

You can ask to revise an idea, run another backtest, pause automation, or change
an existing strategy. To resume later, give the assistant your project location
and ask it to continue from `plan.md`.

## How it works

The all-in-one skill matches your request to a specialist and asks you to choose
if the request fits more than one. For Strategy Creator or Broker Connector, it
uses an installed copy or loads the published files for the conversation. For API work, it reads
the live hosted skill. Routing does not install additional skills.

The API skill guides the assistant through the current documentation for your
task. Strategy Creator takes you through a longer workflow:

1. **Check the environment.** Verify code execution, persistent file access, and
   scheduling capabilities before starting project work. Files must remain
   readable and writable in later chats and scheduled runs. If required access
   is unavailable or unverified, setup stops until it is resolved.
2. **Define the strategy.** Describe your idea and answer questions about trading
   rules, data, timing, and constraints. The assistant checks feasibility and
   records your decisions in `plan.md`.
3. **Evaluate it.** Choose a backtest, revise the idea, or skip testing after
   reviewing limitations. Results include assumptions, reports, and useful
   charts. Backtests and local checks submit no orders.
4. **Implement and schedule.** The assistant builds the program and operating
   instructions. It verifies API access and helps you select a new or compatible
   existing AlphaInsider strategy.
   You choose the schedule, notifications, and whether to enable automatic recovery.
   Agreed setup activates the schedule for its next run unless you have paused it
   or setup is blocked.
5. **Run and maintain.** Each scheduled run follows the saved plan, executes the
   program, and records its outcome. Errors block new orders and pause
   automation. If enabled, automatic recovery can repair implementation issues
   within your agreed decisions and permissions, verify the fix without orders,
   and resume. Issues that need your input stay paused for your attention.

You choose whether to continue, revise, or save and stop after strategy definition
and backtesting. Trading decisions can use fixed code, scheduled AI judgment, or both.

Your project keeps the plan, code, backtest results, run history, and operating
instructions outside the installed skill. Credentials use the runtime's supported
secure entry and persistent storage, and are reused in future chats and scheduled
runs without extra project copies. The plan records only where each credential
lives and how the runtime accesses it. Use a protected project `.env` only when
no suitable supported storage and access method is available. Keep secrets out
of version control and reports.
You can define, save, and backtest a strategy with public or supplied data
without an AlphaInsider account or API key. The assistant asks for a key when
you choose a step that needs your account, such as setting up forward testing,
and only if working access is missing. It gives you the steps to create the key
in your own browser and enter it securely.

> [!IMPORTANT]
> Installing a skill does not provide hosting, persistent storage, or a scheduler.
> Strategy Creator uses your application's native AI scheduling unless unsupported
> or you request an external scheduler. Local execution requires the host and
> necessary application to remain running.

Broker Connector follows a similar setup interview for one brokerage account:

1. **Check the environment.** The same access check, plus a local SQLite file
   (`connection.db`) that must persist between scheduled runs.
2. **Research the broker.** The assistant finds the broker's access options,
   account rules, instruments, order handling, and costs. You choose how it
   connects, and credentials go to secure storage. It then lists the accounts it
   can reach (main, sub-accounts, and paper) and you pick one; a sub-account is
   recommended.
3. **Choose allocations.** Pick stock or crypto strategies with active subscriptions,
   including paid stock strategies, that match the account's asset type. Choose
   percentages or dollar amounts. The connection manages the whole account: weights follow
   each strategy's performance, deposits and withdrawals spread across
   allocations (right away if you choose, otherwise at the next rebalance), and
   holdings outside the targets are closed.
4. **Review the dry run.** The assistant shows the orders it would send to the broker,
   including holdings it would close. You decide whether to go live and whether to
   allow an optional test trade.
5. **Run and maintain.** Each scheduled run checks your strategies for new trades
   and rebalances when they trade. Settings live in `plan.md`; `connection.md`
   shows status. Automatic recovery and notifications work as in Strategy Creator.

To resume later, give the assistant your project location and ask it to continue
from `plan.md`.

## Update installed skills

Ask your assistant to update the installed copy while preserving its scope:

```text
Update my installed alphainsider skill to the latest version from https://github.com/AlphaInsider/skills. Preserve its current installation scope and report what changed.
```

```text
Update my installed alphainsider-strategy-creator skill to the latest version from https://github.com/AlphaInsider/skills. Preserve its current installation scope and report what changed.
```

```text
Update my installed alphainsider-broker-connector skill to the latest version from https://github.com/AlphaInsider/skills. Preserve its current installation scope and report what changed.
```

```text
Update my installed alphainsider-api skill from https://api.alphainsider.com/skill.md. Preserve its current installation scope and report what changed.
```

For uploaded skills, download a fresh ZIP and replace the installed copy through
your application's update or import flow. Enable it and start a fresh conversation.
Uploaded copies do not update automatically from GitHub. AlphaInsider, Strategy
Creator, and Broker Connector also check for newer stable releases on first interactive use and offer
to update existing installations; unattended runs skip that check.
