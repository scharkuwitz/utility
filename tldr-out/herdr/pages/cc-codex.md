---
title: Claude Code and Codex working together
source: https://herdr.dev/tui/docs/agent-automation/
fetched: 2026-11-23
summary: Let one agent start, prompt, wait on and read another through the `herdr` CLI, and build a builder-reviewer loop with tests as the referee.
group: Agents
---

:::hatnote The docs' examples are Bash with `jq`. Each one is followed here by a PowerShell version written for this page; the PowerShell versions were not run.

Herdr turns panes and agents into things a script, or another agent, can create, prompt, wait on and read. "A script can control them, or one agent can create work for other agents, inspect their state, and collect their results."[^layer] In practice, Claude Code can split a pane, start Codex in it as `reviewer`, ask it to review the current diff, wait until it settles, read the answer and act on it, while you watch both in one window. This page covers the three primitives, what agent states promise to a script, the skill file that teaches Claude Code the commands, and a builder-reviewer loop with tests as the referee.

:::infobox
Primitives: layout, pane, agent[^primitives]
Address an agent by: unique name or pane ID (`w1:p2`)
Agent names: `[a-z][a-z0-9_-]{0,31}`[^names]
Inside a pane: `HERDR_ENV=1`, `HERDR_PANE_ID`
Output: JSON on stdout; errors as JSON on stderr
Exit status: `1` timeout or server error, `2` bad syntax[^exit]
Skill for agents: `npx skills add herdrdev/herdr --skill herdr -g`
Related: [Agent state and integrations](agents.md)
:::

## Why pair two agents

:::background Two models, one referee
A model reviewing its own work tends to repeat its own blind spots; a second model, trained differently, makes different mistakes and catches some of the first one's. Reviews are still opinions, so let a deterministic check (tests, type checker, linter) settle disagreements. Two agents editing the same working tree at the same time will overwrite each other's changes: either give one of them a read-only role such as reviewer, or give each its own `git worktree` (a second checkout of the same repository on another branch) in its own Herdr workspace.
:::

## The model: three primitives

| Primitive | Responsibility |
|---|---|
| Layout: `workspace`, `tab`, pane topology | "Create and organize terminal locations." |
| Pane | "Control a raw terminal: run commands, send input, read output, and wait for output." |
| Agent | "Control a recognized coding agent by name or pane and lifecycle state." |

The split mirrors [the Herdr model](basics.md): a pane exists with or without an agent in it. So `agent start` "requires an existing shell pane and never creates, splits, or moves layout."[^nolayout] You create the place first (split a pane), then start the agent in it. Use pane commands for shells, test runners and servers; use agent commands when you need to know whether the occupant is `working`, `blocked` or `done`.

Creation commands return JSON. "Capture IDs from the response instead of predicting them."[^capture] A `pane split` returns the new pane at `.result.pane.pane_id`.

An agent **name** such as `reviewer` is an alias for whatever agent currently runs in that pane. It "is cleared when that agent exits, is released, or is replaced."[^alias] IDs and names "are scoped to one server".[^scoped]

```sequence Claude Code asks Codex for a review through Herdr
participant Claude
participant Herdr
participant Codex
Claude -> Herdr: pane split --current --no-focus
Herdr --> Claude: JSON with new pane ID
Claude -> Herdr: agent start reviewer --kind codex
Herdr --> Claude: returns once Codex is ready
Claude -> Codex: agent prompt reviewer "..." --wait
Codex -> Codex: reviews the diff
Codex --> Claude: wait ends: idle, done or blocked
Claude -> Herdr: agent read reviewer
```

## States as an automation contract

A script cannot see the screen, so the agent state is what it acts on. The rules:

- **Ready means `idle` or `done`.** "`idle` and `done` both mean the agent is ready for input."[^readystate]
- **Waits end on `idle`, `done` or `blocked` by default.** Both `agent wait` and `agent prompt --wait` "default to `idle`, `done`, or `blocked`."[^defaults] A returned wait therefore does not mean the work finished; check which state it ended on. Repeat `--until` to accept only specific states.
- **`blocked` stops input.** If the agent is already blocked, `agent prompt` "returns `agent_blocked` without sending terminal input."[^agentblocked] Read the dialog, then answer it deliberately with `agent send-keys`.
- **`unknown` is not success.** It "does not prove successful completion."[^unknown]
- **A prompt that never starts is caught.** After a prompt, Herdr waits up to five seconds to see `working` or `blocked`; otherwise it "returns `agent_prompt_stalled`".[^stalled]
- **Waits have no default timeout.** They "can wait indefinitely."[^indef] Always pass `--timeout` in milliseconds.
- **A failed wait does not mean nothing was sent.** "Read the agent before retrying to avoid submitting the same prompt twice."[^retry]

Because `blocked` is detected only for known approval screens ([why](agents.md#blocked-is-strict-on-purpose)), a script should never answer a prompt on the strength of `idle` alone.

## By example

:::example Start Codex as a reviewer from a script
Split the current pane without moving focus, and capture the new pane's ID from the JSON. `--current` means the pane the command runs in.

```bash
split=$(herdr pane split --current --direction right --no-focus)
review_pane=$(printf '%s\n' "$split" | jq -r '.result.pane.pane_id')
```

The same in PowerShell. `Out-String` joins the output lines before parsing, which Windows PowerShell 5.1 needs for multi-line JSON.

```powershell
$split = herdr pane split --current --direction right --no-focus | Out-String | ConvertFrom-Json
$review_pane = $split.result.pane.pane_id
```

Start Codex in that pane under the name `reviewer`. The pane must be at its shell prompt. The command returns only once Herdr detects Codex and marks it ready for input, within 30 seconds by default.[^startready] Arguments after `--` go to `codex` unchanged.

```bash
herdr agent start reviewer --kind codex --pane "$review_pane"
```

Prompt it and wait up to two minutes for the state to settle. The same line works in PowerShell. On Windows, Herdr sends Codex a paste boundary before Enter, so long prompts submit reliably.[^winpaste]

```bash
herdr agent prompt reviewer "Review the current diff" --wait --timeout 120000
```

Read the answer. `recent-unwrapped` joins wrapped lines; `--lines` sets how many rows to read.

```bash
herdr agent read reviewer --source recent-unwrapped --lines 120
```
:::

These four commands are the docs' first recipe, minus the model flag.[^recipe]

## Let Claude Code drive

You do not have to write the script. Herdr ships a skill file that "teaches the agent how to control Herdr from inside a Herdr pane":[^skill] inspecting panes and neighboring agents, splitting panes, reading output, waiting for tests or another agent, and starting helper agents.

```powershell
npx skills add herdrdev/herdr --skill herdr -g
```

`-g` installs it for all projects; omit it to install into the current project only. Then start Claude Code inside Herdr, so that `HERDR_ENV=1` is set for it. The skill's first rule is a guardrail: without `HERDR_ENV=1`, the agent "should stop and say it is not running inside a Herdr-managed pane."[^guard] That keeps an agent outside Herdr from controlling a session it does not own.

A prompt that uses it, typed into Claude Code (an example, not from the docs):

```text
Use the herdr skill. Split a pane to the right without focusing it and start
Codex there as "reviewer". Ask it to review `git diff` for correctness bugs,
missing tests and slow code paths, and to not edit any files. Wait with a
timeout. Read its answer, tell me which findings you agree with and why,
then fix those and run the tests.
```

## A builder-reviewer loop

The docs supply the primitives; the loop below is one way to combine them for correctness, not a documented Herdr feature.

```flow One round of the loop; repeat until tests pass and the review is clean
Claude Code implements : builder pane
Tests run : `pane run` + `pane wait-output`
Codex reviews the diff : reviewer pane, read-only
Claude Code triages findings : agrees, disputes, fixes
loop: next round
```

1. **Layout.** One workspace per repository. In it, a tab with Claude Code (builder) and Codex (reviewer) side by side, and a second tab with a plain pane for tests.
2. **Build.** Give Claude Code the task. Watch for `blocked` in the sidebar; approvals stay with you.
3. **Test.** Run the tests in the plain pane and wait for a verdict. Use pane commands, not agent commands, because a test runner is not an agent.
4. **Review.** Prompt Codex to review the diff without editing. Waiting on `--until idle --until done` excludes `blocked`, so if Codex asks for approval, the wait keeps going until you answer.
5. **Triage.** Have Claude Code read the review, state which findings it accepts and why, fix them, and rerun the tests. Disputed findings go to you, or to a test that proves one side right.

Swapping roles from time to time (Codex builds, Claude Code reviews) exercises the other model's blind spots.

:::recipes
- Run a test command in a pane and wait for a verdict:
  `herdr pane run {{pane_id}} "{{test_command}}"; herdr pane wait-output {{pane_id}} --regex "passed|failed" --timeout 120000`

- Start Claude Code as the builder in an existing shell pane:
  `herdr agent start builder --kind claude --pane {{pane_id}}`

- Prompt and wait only for a finished state, not an approval:
  `herdr agent prompt reviewer "{{prompt}}" --wait --until idle --until done --timeout 300000`

- Wait until an agent asks for something, then look at it:
  `herdr agent wait reviewer --until blocked --timeout 120000; herdr agent read reviewer --source recent-unwrapped --lines 80`

- Dismiss a dialog deliberately:
  `herdr agent send-keys reviewer esc`

- Create a workspace for a repository without switching to it:
  `herdr workspace create --cwd {{path_to_repo}} --label {{label}} --no-focus`

- Name an agent you started by hand:
  `herdr agent rename {{pane_id}} {{name}}`
:::

## Reading results

`pane read` and `agent read` print plain UTF-8 text with ANSI escapes stripped;[^read80] reads of recent output return the last 80 rows unless you pass `--lines`.

Claude Code is a full-screen program that keeps its history in the terminal's alternate screen, not in Herdr's scrollback. For an idle agent, a read that asks for more lines than the screen holds scrolls the agent's own view, collects the pages and scrolls back.[^altscreen] While the agent is working, blocked or unknown, `agent read --lines N` that needs that history "returns `agent_not_idle`".[^notidle] Wait for idle first.

For long answers, the docs suggest a sturdier route: "ask the agent to write it as Markdown in a temporary directory and reply only with the file path, then read the file directly."[^mdfile] For reviews this is the better default anyway: the findings survive as a file Claude Code can work through.

## Reference

| Goal | Command |
|---|---|
| Run a shell command and submit it | `pane run` |
| Send literal text without Enter | `pane send-text` |
| Send keys or modifier chords | `pane send-keys` |
| Wait for text or a regular expression | `pane wait-output` |
| Start a supported agent in an existing pane | `agent start` |
| Submit a prompt, optionally waiting | `agent prompt` |
| Send keys to an agent's UI (`esc`, `up`, `enter`, `ctrl+c`) | `agent send-keys` |
| Wait for an agent state | `agent wait` |

| Result | Meaning |
|---|---|
| `agent_blocked` | The agent was already `blocked`; nothing was sent. |
| `agent_not_ready` | `agent start` saw `blocked` during startup. The name still works for `agent read` and `agent send-keys`. |
| `agent_prompt_stalled` | No `working` or `blocked` within five seconds of the prompt. |
| `agent_not_idle` | A history read needs the agent idle. |
| `agent_not_running` | A wait was in progress when the pane moved to another workspace. |
| `timeout` | `--timeout` expired. Input may still have been sent. |

`--kind` values include `claude` and `codex`. `agent start --timeout` accepts more than 3000 and at most 300000 milliseconds.[^starttimeout] `pane wait-output` matches text already on screen too, and its `--regex` uses Rust regular-expression syntax, one line at a time.[^waitoutput]

## Pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| `agent prompt --wait` returned but the review is not there | The default wait also ends on `blocked`. | Check the returned state; use `--until idle --until done`. |
| The script hangs | Waits have no default timeout. | Always pass `--timeout`. |
| The same prompt was sent twice | A timeout was retried blindly. | Read the agent before retrying. |
| `agent start` returns `agent_not_ready` | Herdr detected `blocked` during startup: the agent is showing a question or approval. | `agent read`, answer with `agent send-keys`, then prompt once it is `idle`. |
| `agent start` fails in a pane that is running something | The pane must be at its shell prompt. | Use a fresh split, or return the pane to its prompt. |
| Both agents edited the same files | Two writers in one working tree. | Keep the reviewer read-only, or use one `git worktree` and workspace per agent. |
| A script typed into an approval dialog | The prompt showed as `idle` because Herdr did not recognize it. | Read before sending input to an agent in an unexpected state. |
| Commands target the wrong pane after a move | Moving a pane changes its workspace-qualified ID. | Use the agent name, or the new ID from the move response. |
| Bash examples fail in PowerShell | `$(...)`, `printf` and `jq` are Bash tools. | Use the PowerShell versions, or run the Bash ones in Git Bash with `jq` installed. |

## Not covered

- **The skill file's own text**: its command guide and coordination recipes. See [`skills/herdr/SKILL.md`](https://github.com/herdrdev/herdr/blob/v0.9.5/skills/herdr/SKILL.md), or run `herdr --skill`.
- **Every command and option**. See the [CLI reference](https://herdr.dev/tui/docs/cli-reference/).
- **The socket API**, for tools that talk to Herdr directly. See [Socket API](https://herdr.dev/tui/docs/socket-api/).
- **Plugins** with actions and event hooks. See [Plugins](https://herdr.dev/tui/docs/plugins/).
- **Completion tracking fields** (`completion_seq`, `state_change_seq`). See [Agent automation § Choose the control surface](https://herdr.dev/tui/docs/agent-automation/#choose-the-control-surface).

## Check yourself

:::recall
Why does `agent start` need a pane that already exists?
: Agents are occupants of panes. `agent start` never creates, splits or moves layout, so you split first and start the agent in the new pane.[^nolayout]
`agent prompt reviewer "..." --wait` returned. Is the review done?
: Not necessarily. By default the wait also ends on `blocked`. Check the state, or wait with `--until idle --until done`.[^defaults]
A wait timed out. Can you resend the prompt right away?
: No. A timeout does not prove nothing was sent; read the agent first.[^retry]
Why should a script not answer a dialog just because the agent shows `idle`?
: `blocked` is detected only for known approval screens; an unknown one shows as `idle`, and idle is not authorization to approve.
What stops the Herdr skill from controlling a session from outside Herdr?
: Its first rule: without `HERDR_ENV=1`, the agent stops and says it is not in a Herdr-managed pane.[^guard]
Why run tests with `pane run` rather than `agent` commands?
: A test runner is an ordinary process, not a recognized agent; pane commands control raw terminals and wait for output.
:::

[^layer]: "A script can control them, or one agent can create work for other agents, inspect their state, and collect their results." https://herdr.dev/tui/docs/agent-automation/
[^primitives]: "Layout (workspace, tab, and pane topology) | Create and organize terminal locations." https://herdr.dev/tui/docs/agent-automation/#three-primitives
[^names]: "Names must match [a-z][a-z0-9_-]{0,31} and be unique among live agents." https://herdr.dev/tui/docs/agent-automation/#agent-identity-and-launch
[^exit]: "CLI commands print a JSON error to stderr and exit with status 1; invalid CLI syntax exits with status 2." https://herdr.dev/tui/docs/agent-automation/#alternate-screen-history-reads
[^nolayout]: "agent start therefore requires an existing shell pane and never creates, splits, or moves layout." https://herdr.dev/tui/docs/agent-automation/#three-primitives
[^capture]: "Creation commands print JSON. Capture IDs from the response instead of predicting them" https://herdr.dev/tui/docs/agent-automation/#three-primitives
[^alias]: "The alias is cleared when that agent exits, is released, or is replaced" https://herdr.dev/tui/docs/agent-automation/#agent-identity-and-launch
[^scoped]: "IDs and agent names are scoped to one server" https://herdr.dev/tui/docs/agent-automation/#choose-the-control-surface
[^readystate]: "idle and done both mean the agent is ready for input." https://herdr.dev/tui/docs/agent-automation/#choose-the-control-surface
[^defaults]: "Both commands default to idle, done, or blocked." https://herdr.dev/tui/docs/agent-automation/#choose-the-control-surface
[^agentblocked]: "If the agent is already blocked, it returns agent_blocked without sending terminal input" https://herdr.dev/tui/docs/agent-automation/#choose-the-control-surface
[^unknown]: "unknown means an agent is present but Herdr cannot classify its lifecycle confidently; it does not prove successful completion." https://herdr.dev/tui/docs/agent-automation/#choose-the-control-surface
[^stalled]: "Herdr waits up to five seconds after submission to observe working or blocked. Otherwise, it returns agent_prompt_stalled" https://herdr.dev/tui/docs/agent-automation/#choose-the-control-surface
[^indef]: "Wait commands have no default timeout and can wait indefinitely." https://herdr.dev/tui/docs/agent-automation/#alternate-screen-history-reads
[^retry]: "A timeout or agent_prompt_stalled does not prove that no input was sent. Read the agent before retrying to avoid submitting the same prompt twice." https://herdr.dev/tui/docs/agent-automation/#choose-the-control-surface
[^startready]: "Successful agent start returns only after Herdr detects the expected agent in the same terminal and marks it ready for interactive input." https://herdr.dev/tui/docs/agent-automation/#agent-identity-and-launch
[^winpaste]: "On Windows, Codex receives a paste boundary before Enter so submission does not depend on prompt size." https://herdr.dev/tui/docs/agent-automation/#choose-the-control-surface
[^recipe]: "Start a helper, give it work, and wait for that work to settle" https://herdr.dev/tui/docs/agent-automation/#recipes
[^skill]: "The skill teaches the agent how to control Herdr from inside a Herdr pane." https://herdr.dev/tui/docs/agent-skill/
[^guard]: "if HERDR_ENV=1 is not set, the agent should stop and say it is not running inside a Herdr-managed pane." https://herdr.dev/tui/docs/agent-skill/#safety-rule
[^read80]: "The default is UTF-8 text with ANSI escapes stripped" https://herdr.dev/tui/docs/agent-automation/#choose-the-control-surface
[^altscreen]: "Full-screen agents such as Claude Code and OpenCode render transcript history in the terminal's alternate screen instead of Herdr's host scrollback." https://herdr.dev/tui/docs/agent-automation/#alternate-screen-history-reads
[^notidle]: "An explicit agent read --lines N that needs alternate-screen history returns agent_not_idle while the agent is working, blocked, or unknown" https://herdr.dev/tui/docs/agent-automation/#alternate-screen-history-reads
[^mdfile]: "ask the agent to write it as Markdown in a temporary directory and reply only with the file path, then read the file directly." https://herdr.dev/tui/docs/agent-automation/#alternate-screen-history-reads
[^starttimeout]: "--timeout must be greater than 3000 and no more than 300000 milliseconds." https://herdr.dev/tui/docs/agent-automation/#agent-identity-and-launch
[^waitoutput]: "--regex uses Rust regular-expression syntax and matches one line at a time." https://herdr.dev/tui/docs/agent-automation/#choose-the-control-surface
