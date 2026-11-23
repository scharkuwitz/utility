---
title: Herdr for Claude Code and Codex on Windows
source: https://herdr.dev/tui/docs/
fetched: 2026-11-23
order: basics, windows-quickstart, agents, cc-codex
---

These pages condense about 10,000 words of the **Herdr** 0.9.5 documentation into about 40 minutes of reading. Herdr is a terminal workspace manager: it keeps Claude Code, Codex and your shells running in a background server, shows them side by side in one window, and tells you which agent is working, waiting for you, or done. It also lets one agent start, prompt and read another, which is how Claude Code and Codex can check each other's work.

The pages are written for a developer on Windows who uses Claude Code and Codex but has never used a terminal multiplexer such as tmux. Everything inside Herdr is done with the mouse; keyboard bindings are left out. Automation uses the `herdr` command line, which agents call for you.

:::background What to know first
You need Windows Terminal (or another modern Windows terminal), PowerShell, and Claude Code and Codex installed and signed in, so that `claude` and `codex` start from a prompt. A Git repository to practise on helps. The first page explains the multiplexer ideas from scratch; no tmux knowledge is assumed.
:::

## How the pieces fit

```nest What runs where once Herdr is set up for one project
Herdr server : survives closing the window
  Workspace : one per repository
    Tab `agents`
      Pane : Claude Code, the builder
      Pane : Codex, the reviewer
    Tab `tests`
      Pane : test runner
```

## Reading paths

- **New to all of it (40 minutes)**: all pages in order.
- **Get two agents running today (15 minutes)**: [First session on Windows](windows-quickstart.md), then skim the state table in [Agent state and integrations](agents.md#states-rollups-and-done).
- **Make the agents collaborate (20 minutes)**: [Claude Code and Codex working together](cc-codex.md). Read [why `blocked` is strict](agents.md#blocked-is-strict-on-purpose) before automating anything.

:::pages
:::

## Sources

Condensed from herdr.dev on 2026-11-23: the documentation home, Quick start, Concepts, Windows support, Agents, Integrations, Agent automation and Agent skill file pages, plus the `llms.txt` index for the version number. Not read: Keyboard, Configuration, Session state, Socket API, CLI reference, Plugins and Troubleshooting. No command on these pages was run for this summary; the PowerShell versions of the Bash examples were written for it and are untested.
