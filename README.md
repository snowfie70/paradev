<div align="center">

<img width="100%" alt="The Paradev desktop app with a sidebar of agent sessions grouped by project, and Claude Code finishing one task while other agents work." src="apps/marketing/public/images/readme/banner.gif" />

### Paradev, cloud-free

A self-hosted fork of [Paradev](https://github.com/ParadevAI/Paradev) that runs only on your own machine.<br />
No Paradev Cloud, no hosted account, no paid plans.

[![License](https://img.shields.io/badge/license-MIT-blue?style=flat)](LICENSE.md)
[![Upstream](https://img.shields.io/badge/upstream-ParadevAI%2FParadev-555?style=flat&logo=github)](https://github.com/ParadevAI/Paradev)

</div>

> [!IMPORTANT]
> This is an **unofficial community fork**. It is not made, supported, or endorsed by the Paradev
> team. For the official app, its downloads, its cloud, and its support, go to
> [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev). Do not report problems with this fork
> to them.

## What this fork is

[Paradev](https://github.com/ParadevAI/Paradev) is an open-source (MIT) desktop workspace for
running Claude Code, Codex, and other coding agents in parallel. The official app signs in to
Paradev's hosted service, and some features run on Paradev's cloud and need a paid plan.

This fork keeps the same app and removes the dependency on that cloud. You build it from source
and run the whole stack yourself: the desktop app, the API, and the database, on your own computer.
There is no account to create with Paradev and nothing to pay for.

| | Official Paradev | This fork |
|:--|:--|:--|
| Desktop app, local workspaces, CLI | Free plan | Yes |
| Account and API | Hosted by Paradev | Local API and Postgres in Docker |
| Install | Signed release downloads | Build from source |
| Cloud workspaces | Team and Ultra plans | No |
| Remote access, automations, Slack and Linear | Pro plan | No |
| iOS and Android apps | Pro plan | No |
| Billing, plans, usage limits | Yes | No |
| Updates | Auto-update | Merge from upstream |

## What you get

- **Parallel workspaces.** Each agent gets its own Git worktree, branch, and terminal, so agents do
  not edit each other's files.
- **Any CLI agent.** Claude Code, Codex, OpenCode, Gemini CLI, Cursor Agent, Amp, and more, on the
  plans and API keys you already have. Paradev does not proxy model calls.
- **Terminal or chat.** Run an agent in a terminal, or as a chat for Claude Code, Codex, OpenCode,
  and Pi.
- **Agent status.** See which agents work, which are done, and which wait for you.
- **Review in the app.** Read the diff, send line comments to an agent, open the pull request, and
  merge. Pull request features use your own [`gh`](https://cli.github.com/) login.
- **In-app browser.** Preview each workspace's dev server and point an agent at an element.
- **CLI and MCP.** The `paradev` CLI and MCP server drive the app, so agents can start and watch
  other agents.

## Status

Early work in progress. What is done:

- A fresh local stack sets up from zero: Postgres 18 in Docker, and migrations that go over a direct
  Postgres connection.

What is not done yet: the cloud code is still in the source tree, and the app can still show cloud
options. Until it is removed, choose **Local** when you create a workspace and ignore plan and
billing screens.

## Get started

### Prerequisites

| Tool | Install |
|:-----|:--------|
| [Bun](https://bun.sh/) 1.4.3+ (pinned in `.bun-version`) | `curl -fsSL https://bun.sh/install \| bash` |
| [Docker](https://docs.docker.com/get-docker/) | Docker Desktop or OrbStack |
| `jq` | `brew install jq` |
| Git 2.20+ | `brew install git` |
| [`gh`](https://cli.github.com/) (optional, for pull requests) | `brew install gh` |
| At least one coding agent | for example `npm i -g @anthropic-ai/claude-code` |

macOS is the main platform. Linux and Windows are not tested.

### Run it

```bash
git clone https://github.com/snowfie70/paradev.git
cd paradev
./.paradev/setup.local.sh
bun run dev
```

`setup.local.sh` copies `.env.local.example` to `.env`, starts Postgres, Redis, and their HTTP
proxies with Docker, installs dependencies, runs the migrations, and makes a local admin account.
You do not need Neon, Stripe, or any other third-party account.

When the desktop app opens, click **Sign in as dev**, or sign in with:

- Email: `admin@local.test`
- Password: `supersetdev`

To stop and remove the local database:

```bash
./.paradev/teardown.local.sh
```

### Build the desktop app

```bash
bun run build
open apps/desktop/release
```

More detail: [DEVELOPMENT.md](DEVELOPMENT.md). That guide comes from upstream, so ignore its parts
about Neon, Stripe, and cloud setup.

## Supported agents

Amp Code, Antigravity CLI, Claude Code, OpenAI Codex CLI, Cursor Agent, Droid, fx, Gemini CLI,
GitHub Copilot, Grok, Hermes, Muse Code, Devin, Kimi Code, Kiro, Mastra Code, Mistral Vibe,
Oh My Pi, OpenCode, Pi, and Polygraph are built in. You can add any other CLI agent.

## Stay up to date with upstream

This fork follows `ParadevAI/Paradev` `main`. To pull in new upstream work:

```bash
git remote add upstream https://github.com/ParadevAI/Paradev.git   # once
git fetch upstream
git merge upstream/main
```

## Contributing

Issues and pull requests about the cloud-free build go to
[this fork](https://github.com/snowfie70/paradev/issues). Changes that are not specific to this fork
are better sent to [upstream](https://github.com/ParadevAI/Paradev), so that everyone gets them.

## License and credit

MIT, the same as upstream. See [LICENSE.md](LICENSE.md).

Paradev is made by the Paradev team and its contributors. This fork only changes how it is built and
where it runs. "Paradev" is their name; this fork uses it only to say where the code comes from.
