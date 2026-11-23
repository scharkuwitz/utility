---
title: Terminal multiplexers and the Herdr model
source: https://herdr.dev/tui/docs/concepts/
fetched: 2026-11-23
summary: What a terminal multiplexer is, and how Herdr's server, sessions, workspaces, tabs, panes and agents fit together.
group: Basics
---

**Herdr** is a terminal workspace manager for AI coding agents. It "keeps real terminal processes running and adds structure around them":[^what] a background server owns your shells and agents, and the window you look at is only a view onto it. You use it to run Claude Code, Codex and other agents side by side in one window, see at a glance which one needs you, and close the window without stopping any of them.

:::infobox
Kind: Terminal workspace manager (a terminal multiplexer built for coding agents)
Version described: 0.9.5 stable[^version]
Containers: session > workspace > tab > pane
Agent states: `blocked`, `working`, `done`, `idle`, `unknown`
Primary input: Mouse; keyboard is optional[^mouse]
Start or reattach: `herdr`
Stop everything: `herdr server stop`
Next: [First session on Windows](windows-quickstart.md)
:::

## What a terminal multiplexer is

:::background Multiplexers and the terms around them
In a plain terminal, the window *is* the program's home: close the Windows Terminal tab and the shell inside it, and everything that shell started, exits. A **terminal multiplexer** breaks that link. It runs your shells under a long-lived background process (the *server*), draws several of them in one window as **panes**, and lets you **detach** (close the view) and later **reattach** to find everything still running. tmux and GNU screen are the classic examples on Linux and macOS. They are driven by a *prefix key*: you press a chord such as `ctrl+b`, then a letter that names a command.

**PTY / ConPTY**: a pseudo-terminal, the operating-system feature that lets one program host another program's console, feed it keystrokes and read what it draws. ConPTY is the Windows version. **Foreground process**: the program currently reading the keyboard in a terminal, for example `claude` rather than the PowerShell that launched it.
:::

## The problem it solves

Running two or three coding agents at once without a multiplexer means two or three terminal windows. You switch between them to check which one finished, which one is waiting for an approval, and which one is still working. Herdr tracks which panes contain agents, rolls their state up the hierarchy, and "lets you jump straight to the pane that needs attention instead of polling every terminal by hand."[^polling]

The second problem is fragility. An agent session that took an hour to build up context dies when its window closes. In Herdr, closing the window detaches: "The Herdr server and every agent keep running."[^keep]

## How it works

### Server and client

```sequence Closing the window only removes a client; the server and its panes keep running
participant You
participant Client
participant Server
participant Pane
You -> Client: run `herdr`
Client -> Server: start or attach
Server -> Pane: spawn shell (via ConPTY on Windows)
Pane --> Client: screen output, through the server
You -> Client: close the window
note Server, Pane: still running
You -> Client: run `herdr` again
Client -> Server: reattach, same panes
```

Herdr "runs as a background server plus one or more attached clients."[^server-client] The split of duties is strict: "The server owns panes and process state. The client is the terminal UI attached to that server."[^owns] Every rule about persistence follows from this. Anything that only affects the client (closing the window, losing an SSH connection) leaves your agents alone; stopping the server stops them.

You never start the server yourself. `herdr` "launches or attaches to your default background session. You do not manage sockets."[^launch]

Several clients can attach at once, for example two terminal windows. Each can show a different workspace and tab. When two clients show the same tab, "the last one to focus, select, or interact with it controls that tab's pane sizes."[^sizes]

### The containers

```nest One server holds sessions; you mostly work at the workspace and pane levels
Herdr server : background process
  Session : `default`, or a named one
    Workspace : one per repo or task
      Tab : a layout, e.g. `agents`
        Pane : a real terminal
        Pane : running `claude`
      Tab : e.g. `tests`
        Pane : a real terminal
```

| Container | What it is | Use it for |
|---|---|---|
| Session | "a persistent Herdr server namespace"[^session] | Fully separate setups. Rarely needed. |
| Workspace | "the top-level project container"[^workspace] | One per repo, task or investigation |
| Tab | "a layout inside a workspace"[^tab] | Views such as `agents`, `logs`, `server`, `review` |
| Pane | "a real terminal"[^pane] | One shell, server, test watcher or agent each |

Start with one workspace per project and ignore named sessions. The docs say: "Use workspaces first. Use named sessions when you need completely separate panes, sockets, and persisted runtime state."[^ws-first]

A pane is not an emulation of a terminal; it is one. Herdr "renders the terminal output, sends input back to the process, and preserves the pane across client detach."[^pane-detail] Whatever works in PowerShell in Windows Terminal works in a pane.

### Agents and their state

An **agent** is not a separate kind of object. It is "a process Herdr recognizes inside a pane."[^agent] When you type `claude` or `codex` in a pane, Herdr notices the process and starts reporting its state:

| State | Meaning |
|---|---|
| `blocked` | "The agent needs input, approval, or a decision."[^blocked] |
| `working` | The agent is running. |
| `done` | "The agent finished and you have not looked at it yet."[^done] |
| `idle` | Finished or waiting, and already seen. |
| `unknown` | Herdr cannot classify the state confidently. |

The state rolls upward: "A blocked agent makes its pane, tab, and workspace look blocked."[^rollup] That is why one workspace per project pays off: the sidebar tells you which project needs a decision without opening it. [Agent state and integrations](agents.md) explains how Herdr decides the state.

### Where your typing goes

Herdr has three input modes. The one that matters for mouse use is **terminal mode**, which "sends keys to the focused pane."[^modes] You choose the focused pane by clicking it. The other two modes (prefix and navigate) belong to the keyboard layer, which this bundle skips.

## Herdr compared with what you have now

:::background Plain terminals, tmux and Herdr
| | Windows Terminal tabs | tmux | Herdr |
|---|---|---|---|
| Processes survive closing the window | No | Yes | Yes |
| Runs natively on Windows | Yes | No (WSL or MSYS2) | Yes |
| Mouse-first | Yes | No, keyboard-first | Yes |
| Knows a pane holds a coding agent | No | No | Yes |
| Scriptable panes | No | Yes | Yes, with JSON output |

Use plain tabs for one short task. Use Herdr when agents run for a long time, when you run more than one, or when one agent should drive another.
:::

## Everyday commands

These are typed in PowerShell, inside or outside a pane. Everything else in this bundle's Basics group is done with the mouse.

:::recipes
- Start Herdr in the current folder, or reattach to the running session:
  `herdr`

- End the session and stop every pane in it:
  `herdr server stop`

- List named sessions:
  `herdr session list`

- Attach to a separate named session:
  `herdr session attach {{session_name}}`
:::

## Pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| Agents are still using CPU after you closed every window | Closing a window only detaches the client. | Run `herdr server stop` to end the session and stop its panes.[^stop] |
| A second project's agent states are mixed with the first | Both run in one workspace, so rollups merge. | Give each active project its own workspace. |
| Clicking tabs and dragging borders stopped working | `ui.mouse_capture = false` was set. "Disabling capture also disables Herdr's mouse controls."[^capture] | Remove the setting, or set it to `true` (the default). |
| Herdr shows `tmux` as the pane process, not the agent | A shell profile auto-starts tmux inside the pane. Agent detection does not look inside it.[^tmux] | Skip auto-attach when `HERDR_ENV` is `1`; see [Agents](agents.md#pitfalls). |

## Not covered

- **Keyboard control**: the prefix key, navigate mode and copy mode. See [Keyboard](https://herdr.dev/tui/docs/keyboard/).
- **Session state and restore**: what survives a server restart, history replay and live handoff. See [Session state](https://herdr.dev/tui/docs/session-state/).
- **Remote work**: `herdr --remote`, SSH and saved machines. See [How to work with Herdr](https://herdr.dev/tui/docs/how-to-work/) and [Connecting machines](https://herdr.dev/tui/docs/connecting-machines/).

## Check yourself

:::recall
You close the Windows Terminal window running Herdr. What happens to the Claude Code session inside it, and why?
: It keeps running. Closing the window removes a client; the server owns panes and process state, and it is still running.[^owns]
Which command actually stops your agents?
: `herdr server stop`, which ends the session and stops its panes.[^stop]
You work on two repos at once. Workspaces or named sessions?
: Workspaces, one per repo. Named sessions are for completely separate panes, sockets and runtime state.[^ws-first]
Is an agent a different object from a pane?
: No. An agent is a process Herdr recognizes inside a pane; the pane exists with or without it.[^agent]
What does it mean when a workspace in the sidebar looks blocked?
: Some agent inside it is waiting for input, approval or a decision; blocked state rolls up from pane to tab to workspace.[^rollup]
:::

[^what]: "Herdr is a terminal workspace manager. It keeps real terminal processes running and adds structure around them." https://herdr.dev/tui/docs/concepts/
[^version]: "Current stable release: 0.9.5." https://herdr.dev/llms.txt
[^mouse]: "Everything below is also reachable by mouse; keyboard bindings are an optional layer." https://herdr.dev/tui/docs/concepts/#mouse-ui
[^polling]: "lets you jump straight to the pane that needs attention instead of polling every terminal by hand." https://herdr.dev/tui/docs/agents/
[^keep]: "The Herdr server and every agent keep running." https://herdr.dev/tui/docs/quick-start/#detach-and-come-back
[^server-client]: "By default, Herdr runs as a background server plus one or more attached clients." https://herdr.dev/tui/docs/concepts/#client-and-server
[^owns]: "The server owns panes and process state. The client is the terminal UI attached to that server." https://herdr.dev/tui/docs/concepts/#client-and-server
[^launch]: "Herdr launches or attaches to your default background session. You do not manage sockets." https://herdr.dev/tui/docs/quick-start/
[^sizes]: "when clients view the same tab, the last one to focus, select, or interact with it controls that tab's pane sizes." https://herdr.dev/tui/docs/concepts/#client-and-server
[^session]: "A session is a persistent Herdr server namespace." https://herdr.dev/tui/docs/concepts/#session
[^workspace]: "A workspace is the top-level project container. Use one workspace per repo, task, or investigation." https://herdr.dev/tui/docs/concepts/#workspace
[^tab]: "A tab is a layout inside a workspace. Use tabs to separate views like agents, logs, server, or review." https://herdr.dev/tui/docs/concepts/#tab
[^pane]: "A pane is a real terminal." https://herdr.dev/tui/docs/concepts/#pane
[^ws-first]: "Use workspaces first. Use named sessions when you need completely separate panes, sockets, and persisted runtime state." https://herdr.dev/tui/docs/concepts/#session
[^pane-detail]: "Herdr renders the terminal output, sends input back to the process, and preserves the pane across client detach." https://herdr.dev/tui/docs/concepts/#pane
[^agent]: "An agent is a process Herdr recognizes inside a pane." https://herdr.dev/tui/docs/concepts/#agent
[^blocked]: "The agent needs input, approval, or a decision." https://herdr.dev/tui/docs/concepts/#agent
[^done]: "The agent finished and you have not looked at it yet." https://herdr.dev/tui/docs/concepts/#agent
[^rollup]: "A blocked agent makes its pane, tab, and workspace look blocked." https://herdr.dev/tui/docs/agents/#state-rollups
[^modes]: "Terminal mode sends keys to the focused pane." https://herdr.dev/tui/docs/concepts/#modes
[^stop]: "If you want to end the session and stop its panes, stop the server" https://herdr.dev/tui/docs/concepts/#client-and-server
[^capture]: "Disabling capture also disables Herdr's mouse controls, including clicking tabs and dragging split borders." https://herdr.dev/tui/docs/quick-start/#use-the-mouse
[^tmux]: "Agent detection does not inspect tmux sessions launched inside a Herdr pane." https://herdr.dev/tui/docs/agents/#detection-manifests
