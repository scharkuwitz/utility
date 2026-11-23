---
title: Agent state and integrations
source: https://herdr.dev/tui/docs/agents/
fetched: 2026-11-23
summary: How Herdr decides whether Claude Code or Codex is working, blocked or done, what the integrations add, and how to debug a wrong state.
group: Agents
---

Herdr decides an agent's state by **reading its screen**. For Claude Code and Codex, it finds the agent's process in the pane, looks at the live bottom of the pane, and matches it against rules in a *detection manifest* to decide `idle`, `working` or `blocked`. The optional **integrations** for these two agents do not change that; they report which agent session is running, so Herdr can resume it after a server restart. Knowing this tells you how far to trust a state, and why a new kind of prompt can briefly show as `idle`.

:::infobox
Detects: Claude Code, Codex and about 20 other agents
State source for Claude Code, Codex: screen manifest detection[^cc-screen]
Integration adds: session resume after a server restart[^resume]
Install: `herdr integration install claude`, `herdr integration install codex`
Check installs: `herdr integration status`
Debug a state: `herdr agent explain <target>`
Related: [The Herdr model](basics.md), [Claude Code and Codex together](cc-codex.md)
:::

## How status works

```flow How Herdr arrives at an agent's state
Process found in pane : e.g. `claude`, `codex`
-> integration reports state?
Use the reports | Read the live bottom of the pane
-> match manifest rules
`idle`, `working` or `blocked` | No rule matched: fall back to `idle`
```

For agents Herdr supports, it "finds the agent's process in each pane and reads the live bottom of the pane, not the part you scrolled to."[^live] A manifest's rules map what is on screen to a state. Some agents (Pi, OpenCode, Kimi and a few others) also report their own state through an integration; "While they report, Herdr uses them instead of reading the screen."[^reports] Claude Code and Codex are not in that group: for both, state "comes from Herdr's screen manifest detection."[^cc-screen]

Screen reading is why Herdr needs nothing from you to start: run `claude` in a pane and the sidebar shows its state. It is also why the state is a good guess rather than a guarantee, which matters most when a script acts on it ([Claude Code and Codex together](cc-codex.md#states-as-an-automation-contract)).

### Blocked is strict on purpose

Herdr marks `blocked` only when the live screen "matches known visible approval, question, or permission UI."[^strict] When no rule matches for a known agent, it falls back to `idle`. The consequence is stated plainly in the docs: "Unusual new agent prompts may initially show as `idle` instead of `blocked` until Herdr learns that screen shape."[^unusual]

The reason for strictness is that a false `blocked` would interrupt you constantly. The cost is the opposite error, and that is the one to guard against: "idle status is not authorization to approve an action."[^notauth] Look at an unexpected prompt before you, or a script, type into it.

### Manifests update themselves

Manifests ship inside Herdr, and Herdr also fetches rule updates from herdr.dev and applies them "without requiring a Herdr restart."[^remote] When Claude Code or Codex changes its interface, detection usually catches up without a Herdr upgrade.

```stack Which detection manifest Herdr uses for an agent
^ wins
* Local override : `agent-detection/<agent>.toml` in the platform config directory
Newer of the two : cached remote manifest or bundled manifest
```

"Local overrides always win."[^override] Without one, Herdr uses whichever of the cached remote and the bundled manifest is newer and compatible.

## States, rollups and "done"

| State | Meaning | Sidebar effect |
|---|---|---|
| `blocked` | Recognized approval or question UI | Pane, tab and workspace look blocked |
| `working` | Running | Workspace looks active |
| `done` | Finished, not yet viewed | Stays visible until you view it |
| `idle` | Finished or waiting, already viewed | None |
| `unknown` | Present but not classifiable | None |

"Done" is per viewer. "Each client tracks which completions it has displayed,"[^perclient] so viewing a result in one window does not clear the badge in another. Scripts see the server's view instead, where "both `idle` and `done` mean ready for input."[^ready]

This is the intended workflow: "start several agents, let them work in parallel, and use the sidebar to see which project needs a decision, which one is still running, and which one is ready to review."[^workflow]

## Integrations for Claude Code and Codex

"Every integration tells Herdr which session the agent is in, so Herdr can resume it after a server restart."[^resume] Without the integration, a server restart brings back the pane but not the conversation inside it. Install both:

```powershell
herdr integration install claude
herdr integration install codex
herdr integration status
```

You can also install from Herdr's settings: "use the integrations tab to install recommended integrations for agents found on your `PATH`."[^settings] Both integrations are supported on Windows.[^wininteg]

| | Claude Code | Codex |
|---|---|---|
| Config directory | `~/.claude`, or `CLAUDE_CONFIG_DIR` | `~/.codex`, or `CODEX_HOME` |
| Must exist before install | Yes[^ccdir] | Yes[^cxdir] |
| Install writes | `hooks/herdr-agent-state.sh`, hook entries in `settings.json` | `herdr-agent-state.sh`, entries in `hooks.json`, `[features] hooks = true` in `config.toml` |
| Uninstall removes | Hook entries and script | Hook entries and script; `config.toml` left unchanged |
| Reports | Session identity on session start | Session identity |
| State from | Screen detection | Screen detection |

Run each agent once before installing, so its config directory exists. After upgrading Herdr, reinstall the Claude integration: "Reinstall the Claude integration after upgrading to migrate the previous wildcard matcher."[^reinstall] To turn resume off, set `[session] resume_agents_on_restore = false`.

:::note Your own hooks next to Herdr's
If you add your own Claude Code hook that reports to Herdr, use `herdr pane report-metadata`, not `report-agent`. Metadata changes presentation "without taking over the integration's `idle`, `working`, `blocked`, or session restore authority."[^metadata]
:::

## Naming and finding agents

Give agents names you can click and type: `herdr agent rename w1:p1 reviewer`. Targets accept "a unique live agent name or the pane ID that currently hosts the agent."[^targets] `w1:p1` is a pane ID; it is qualified by its workspace, so it changes if the pane moves to another workspace.[^moved] Names matter more in [automation](cc-codex.md), where they replace pane IDs.

:::recipes
- List the agents Herdr knows about:
  `herdr agent list`

- Show why an agent has the state it has:
  `herdr agent explain {{agent_name_or_pane_id}}`

- See what Herdr sees in a pane:
  `herdr pane read {{pane_id}} --source recent --lines 50`

- Name an agent for display and scripting:
  `herdr agent rename {{pane_id}} {{name}}`

- Fetch detection rule updates now and reload them:
  `herdr server update-agent-manifests`

- Remove an integration:
  `herdr integration uninstall {{claude_or_codex}}`
:::

`herdr agent explain` shows the final state, the manifest source and version, the matched rule, and "the idle fallback reason when no rule matched."[^explain] Use it before assuming detection is broken.

## Pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| An agent waiting for approval shows `idle` | Its prompt is a screen shape the manifest does not know yet; Herdr falls back to `idle`.[^unusual] | Look at the pane. Run `herdr agent explain`; `herdr server update-agent-manifests` may bring a fix. |
| Integration install fails | The agent's config directory does not exist yet. | Run `claude` or `codex` once, then install. |
| After a server restart the pane is back but the conversation is not | No integration, or an outdated one. | `herdr integration status`; reinstall. |
| Herdr shows `tmux` instead of the agent | A shell profile auto-attaches tmux inside the pane. | Exclude Herdr panes: add `${HERDR_ENV:-} != 1` to the auto-attach condition.[^tmuxfix] |
| State looks wrong after you edited a local override | The server caches manifests in memory. | `herdr server reload-agent-manifests`, or restart Herdr. |
| A Windows integration install reports a backup | Herdr updates existing Windows config files in place, backup first.[^backup] | Close the agent, inspect the config file, then remove or restore the backup as the docs describe. |

## Not covered

- **The other agents** and their integration files (Pi, OpenCode, Copilot CLI and more). See [Integrations](https://herdr.dev/tui/docs/integrations/).
- **Agents behind VMs or sandbox wrappers** (`HERDR_AGENT`), Linux and macOS only. See [Agents § VMs and sandbox wrappers](https://herdr.dev/tui/docs/agents/#vms-and-sandbox-wrappers).
- **Custom status labels and sidebar rows** (`report-metadata` tokens, terminal titles). See [Agents § Custom status labels](https://herdr.dev/tui/docs/agents/#custom-status-labels).
- **Attaching a terminal to one agent** (`herdr agent attach`), a keyboard-driven view. The Windows page lists direct terminal attach as unsupported. See [Agents § Attach directly](https://herdr.dev/tui/docs/agents/#attach-directly-to-an-agent).
- **Making your own agent report to Herdr**. See [Add Herdr support to your agent](https://herdr.dev/tui/docs/add-herdr-support/).

## Check yourself

:::recall
Where does Claude Code's `working`/`blocked` state come from: the integration or the screen?
: The screen. The Claude Code and Codex integrations report session identity only; state comes from screen manifest detection.[^cc-screen]
What do you lose by not installing the Claude Code integration?
: Session resume: after a server restart, Herdr cannot bring the same Claude Code conversation back.[^resume]
Why can an agent that is waiting for your approval show `idle`?
: Herdr marks `blocked` only for known approval UI; an unrecognized prompt falls back to `idle`.[^unusual]
You looked at a finished agent in one window. Is it still `done` in your second window?
: Yes. Each client tracks completions it has displayed on its own.[^perclient]
You edited a local detection override and nothing changed. Why?
: The running server holds manifests in memory; run `herdr server reload-agent-manifests` or restart.[^reload]
:::

[^cc-screen]: "Claude Code state comes from Herdr's screen manifest detection." https://herdr.dev/tui/docs/integrations/#claude-code
[^resume]: "Every integration tells Herdr which session the agent is in, so Herdr can resume it after a server restart." https://herdr.dev/tui/docs/integrations/#how-herdr-uses-integrations
[^live]: "finds the agent's process in each pane and reads the live bottom of the pane, not the part you scrolled to." https://herdr.dev/tui/docs/agents/#how-status-works
[^reports]: "While they report, Herdr uses them instead of reading the screen." https://herdr.dev/tui/docs/integrations/#how-herdr-uses-integrations
[^strict]: "Herdr only marks blocked when the live bottom-buffer snapshot matches known visible approval, question, or permission UI." https://herdr.dev/tui/docs/agents/#blocked-state
[^unusual]: "Unusual new agent prompts may initially show as idle instead of blocked until Herdr learns that screen shape." https://herdr.dev/tui/docs/agents/#blocked-state
[^notauth]: "Inspect unexpected prompts before sending more input; idle status is not authorization to approve an action." https://herdr.dev/tui/docs/agents/#blocked-state
[^remote]: "applies valid per-agent rule updates automatically without requiring a Herdr restart." https://herdr.dev/tui/docs/agents/#detection-manifests
[^override]: "Local overrides always win." https://herdr.dev/tui/docs/agents/#detection-manifests
[^perclient]: "Each client tracks which completions it has displayed." https://herdr.dev/tui/docs/concepts/#agent
[^ready]: "both idle and done mean ready for input." https://herdr.dev/tui/docs/concepts/#agent
[^workflow]: "start several agents, let them work in parallel, and use the sidebar to see which project needs a decision, which one is still running, and which ... ready to review." https://herdr.dev/tui/docs/agents/#state-rollups
[^settings]: "use the integrations tab to install recommended integrations for agents found on your PATH" https://herdr.dev/tui/docs/integrations/#install-integrations
[^wininteg]: "Windows integration installation currently supports Pi, OMP, Claude Code, Codex" https://herdr.dev/tui/docs/windows-beta/#supported-on-windows
[^ccdir]: "Herdr uses ~/.claude by default, or CLAUDE_CONFIG_DIR when set. The Claude config directory must already exist." https://herdr.dev/tui/docs/integrations/#claude-code
[^cxdir]: "Herdr uses ~/.codex by default, or CODEX_HOME when set. The Codex config directory must already exist." https://herdr.dev/tui/docs/integrations/#codex
[^reinstall]: "Reinstall the Claude integration after upgrading to migrate the previous wildcard matcher." https://herdr.dev/tui/docs/integrations/#claude-code
[^metadata]: "Metadata changes presentation without taking over the integration's idle, working, blocked, or session restore authority." https://herdr.dev/tui/docs/integrations/#custom-status-labels
[^targets]: "Targets accept a unique live agent name or the pane ID that currently hosts the agent." https://herdr.dev/tui/docs/agents/#custom-agent-labels
[^moved]: "Moving a pane to another workspace changes its workspace-qualified pane ID." https://herdr.dev/tui/docs/agent-automation/#three-primitives
[^explain]: "the idle fallback reason when no rule matched." https://herdr.dev/tui/docs/agents/#detection-manifests
[^tmuxfix]: "Add the HERDR_ENV check to your existing condition before it runs tmux" https://herdr.dev/tui/docs/agents/#detection-manifests
[^backup]: "existing Windows files keep their permissions through a backup-first, in-place update." https://herdr.dev/tui/docs/integrations/#uninstall-integrations
[^reload]: "After editing a local override manually, restart Herdr or run herdr server reload-agent-manifests to apply the file to the running server." https://herdr.dev/tui/docs/agents/#detection-manifests
