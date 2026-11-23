---
title: First session on Windows, by mouse
source: https://herdr.dev/tui/docs/windows-beta/
fetched: 2026-11-23
summary: Install Herdr with PowerShell, run Claude Code and Codex side by side using only the mouse, and know what differs on Windows.
group: Basics
---

:::hatnote This page uses the mouse for everything inside Herdr. Terminal commands are typed in PowerShell, inside or outside a pane. For keyboard bindings, see [Keyboard](https://herdr.dev/tui/docs/keyboard/).

Herdr runs natively on Windows: "Native Windows support is generally available."[^ga] You install it with one PowerShell command, start it with `herdr` from your project folder, and then click, drag and right-click to split panes and run agents. Most workflows match Linux and macOS, but panes run on ConPTY rather than a Unix PTY, so a few behaviors differ: copy and paste, cursor drawing, live working-directory tracking, and some attach features.

:::infobox
Install: PowerShell one-liner (below)
Update channel: `stable` by default[^stable]
Installed under: `%USERPROFILE%\.herdr\packages\standalone\releases`[^where]
Start or reattach: `herdr`
Detach: close the terminal window
Stop: `herdr server stop`
Copy: drag-select text in a pane
Paste: `ctrl+shift+v` in Windows Terminal[^paste]
## Windows support
Claude Code and Codex integrations: supported[^wininteg]
Plugins: preview
`herdr terminal attach`, live handoff: unsupported[^unsupported]
:::

## Install

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://herdr.dev/install.ps1 | iex"
```

If endpoint security blocks that "fileless PowerShell command",[^fileless] use the Command Prompt fallback instead:

```bat
curl.exe -fsSLo install.cmd https://herdr.dev/install.cmd && install.cmd && del install.cmd
```

The installer "puts the active versioned release directory on PATH" and keeps a few older releases "so running processes do not block updates."[^path] Open a new terminal afterwards so the updated `PATH` is picked up.

:::warning Unsigned binary
The Windows support table lists "Signed binary / SmartScreen avoidance" as unsupported.[^unsupported] Expect Windows to treat `herdr.exe` as an unrecognized program, and install only from `herdr.dev`.
:::

## First session

:::exercise Two agents in one window (10 minutes)
1. Open Windows Terminal, `cd` to a Git project, and run `herdr`. A workspace opens automatically when the session has none.[^autows]
2. Right-click inside the pane and choose to split it. Drag the border between the two panes to resize them.
3. Click the left pane and run `claude`. Click the right pane and run `codex`.
4. Give each agent a small task. Watch the sidebar: each agent shows `working`, `blocked`, `done` or `idle`.[^states]
5. Drag-select a few lines in one pane. They are now on the clipboard; no `ctrl+c` is needed.[^copy]
6. Close the Windows Terminal window. Open a new one in any folder and run `herdr` again.

**Check:** both agents are where you left them, and an agent that finished while you were away shows `done`.

**Variation:** right-click to create a second tab and run your test command there. Tabs are views inside the same workspace.
:::

## Mouse reference

Herdr is mouse-native, "so start by clicking panes, tabs, workspaces, and agents to focus them."[^click]

| Gesture | Effect |
|---|---|
| Click a pane, tab, workspace or agent | Focus it. Typing goes to the focused pane. |
| Drag a split border | Resize the panes |
| Right-click | Context menu: split pane, create tab and more |
| Drag-select text | Copy to the clipboard on release |
| Double-click a word | Select and copy that token; hold the second press and drag to extend by whole words |
| `ctrl`+click a link | Open `http://` or `https://` links in the default browser |
| `shift`+right-click | Use Windows Terminal's own paste instead of Herdr's menu[^shiftright] |
| Right-click the pane frame | Reopen Herdr's menu when a pane app receives right-clicks |

Paste text with `ctrl+shift+v`. "Multiline text paste is bracketed so shells and agent prompts receive it as one paste instead of submitting each line separately."[^bracketed] That matters for agents: a pasted multi-line prompt arrives as one prompt, not one submission per line.

## What is different on Windows

**Agent detection.** Windows has no Unix foreground process groups, so Herdr "scans descendants of the pane shell and recognizes direct agents plus common command wrappers, including npm/Node and Git Bash process chains."[^detect] `claude` and `codex` installed through npm are found this way.

**Working directory after `cd`.** Herdr starts panes in the right folder, but "the process field Herdr can inspect does not reliably track later logical `cd` changes in PowerShell."[^cwd] Start Herdr, or create the workspace, from the project folder rather than moving there afterwards.

**Cursor.** ConPTY can show the cursor jumping while the screen repaints, so by default Herdr draws a steady, non-blinking cursor itself on Windows.[^cursor] This is expected, not a bug.

**Modified keys.** Herdr can only forward what Windows Terminal reports: "if it reports `shift+enter` as plain Enter, Herdr can only forward plain Enter."[^shiftenter] If `shift+enter` submits instead of adding a line in an agent, the outer terminal is the cause.

**Administrator terminals.** "Elevated Windows servers require an administrator client by default."[^elevated] A Herdr server started from an administrator terminal cannot be reattached from an ordinary one.

**Updates.** The installer updates the release on `PATH`; "Compatible running servers keep their panes alive."[^update] New windows use the new client. Restart the server (stopping its panes) only when you need server-side changes.

:::recipes
- Install Herdr:
  `powershell -ExecutionPolicy Bypass -c "irm https://herdr.dev/install.ps1 | iex"`

- Start Herdr in the current project, or reattach to the running session:
  `herdr`

- Stop the server and every pane in it:
  `herdr server stop`

- Install the Claude Code and Codex integrations (session resume after a server restart):
  `herdr integration install claude; herdr integration install codex`

- Go back to the stable update channel from preview:
  `herdr channel set stable`

- List named sessions:
  `herdr session list`
:::

## Settings worth knowing

Herdr reads a `config.toml`. These keys appear in the Windows and quick-start pages:

| Key | Default | Change it when |
|---|---|---|
| `[ui] mouse_capture` | `true` | Never, for mouse use. `false` turns off Herdr's mouse controls.[^capture] |
| `[ui] host_cursor` | `"auto"` | Set `"native"` if an IME candidate window appears in the wrong place; cursor flicker may return.[^native] |
| `[server] allow_unelevated_clients` | `false` | You deliberately want ordinary terminals to control an administrator server. Read the warning first.[^allowunelev] |
| `[terminal] kitty_graphics` | enabled | Set `false` if the outer terminal mishandles graphics output. |

Windows Terminal itself detects URLs and can intercept them before Herdr does. For reliable link handling, the docs suggest `"experimental.detectURLs": false` in Windows Terminal's `settings.json`; this affects all its profiles.[^wturl]

## Pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| The install one-liner is blocked | Endpoint security rejects fileless PowerShell. | Use the `curl.exe ... install.cmd` fallback. |
| `herdr` is not found right after install | The current terminal has the old `PATH`. | Open a new terminal window. |
| An ordinary terminal cannot attach | The server was started elevated. | Start Herdr from an ordinary terminal, or `herdr server stop` and restart it unelevated. |
| `ctrl+v` does not paste text | Windows Terminal pastes with `ctrl+shift+v`. | Use `ctrl+shift+v`, or `shift`+right-click. |
| An agent cannot see a pasted screenshot | "Herdr's own clipboard-image reader is not wired into local native Windows panes."[^img] | Save the image to a file and give the agent the path. |
| A new workspace shows the wrong folder after you `cd` | Live cwd after `cd` is only partly supported. | Launch from the project folder, or set `--cwd` when creating workspaces. |

## Not covered

- **Remote machines**: `herdr --remote` and saved SSH machines work from Windows, including to Windows hosts. See [Windows support](https://herdr.dev/tui/docs/windows-beta/#not-supported-on-windows) and [Connecting machines](https://herdr.dev/tui/docs/connecting-machines/).
- **IME and Korean input-source switching**, Kitty graphics details, and WezTerm paste decoding. See [Windows support § Partial support](https://herdr.dev/tui/docs/windows-beta/#partial-support).
- **All other settings**: themes, notifications, sidebar rows. See [Configuration](https://herdr.dev/tui/docs/configuration/) and the [config reference](https://herdr.dev/llms.txt).
- **Plugins on Windows** (preview). See [Plugins](https://herdr.dev/tui/docs/plugins/).
- **Troubleshooting** beyond this page. See [Troubleshooting](https://herdr.dev/tui/docs/troubleshooting/).

## Check yourself

:::recall
How do you copy text out of a pane without the keyboard?
: Drag-select it, or double-click a token. Both copy when you release the mouse.[^copy]
Why should you start Herdr from the project folder rather than `cd` there afterwards?
: On Windows, Herdr cannot reliably see later `cd` changes in PowerShell, but it does launch panes and the first workspace in the starting directory.[^cwd]
You started Herdr in an administrator terminal. What happens when you run `herdr` in an ordinary one?
: It cannot attach: elevated servers require an administrator client by default.[^elevated]
After updating Herdr, do running agents stop?
: No. Compatible running servers keep their panes; restart the server only when you need its server-side changes.[^update]
How does Herdr find `claude` in a pane on Windows?
: It scans the descendants of the pane's shell and recognizes direct agents and wrappers such as npm/Node and Git Bash chains.[^detect]
:::

[^ga]: "Native Windows support is generally available." https://herdr.dev/tui/docs/windows-beta/
[^stable]: "New installs use stable by default, and stable is recommended for normal use." https://herdr.dev/tui/docs/windows-beta/
[^where]: "The installer stores releases under %USERPROFILE%\.herdr\packages\standalone\releases" https://herdr.dev/tui/docs/windows-beta/
[^path]: "puts the active versioned release directory on PATH ... retains a small number of older releases so running processes do not block updates." https://herdr.dev/tui/docs/windows-beta/
[^paste]: "For text paste, use ctrl+shift+v in Windows Terminal." https://herdr.dev/tui/docs/windows-beta/#copy-and-paste
[^wininteg]: "Windows integration installation currently supports Pi, OMP, Claude Code, Codex" https://herdr.dev/tui/docs/windows-beta/#supported-on-windows
[^unsupported]: "Signed binary / SmartScreen avoidance | unsupported" https://herdr.dev/tui/docs/windows-beta/#not-supported-on-windows
[^fileless]: "If endpoint security blocks that fileless PowerShell command, open Command Prompt and run" https://herdr.dev/tui/docs/windows-beta/
[^autows]: "When a session has no workspaces, Herdr opens one automatically." https://herdr.dev/tui/docs/quick-start/#create-a-workspace
[^states]: "the sidebar shows whether each agent is working, blocked, done, or idle, so you always know which project needs you." https://herdr.dev/tui/docs/quick-start/#run-an-agent
[^copy]: "Drag-select text to copy it to your clipboard. Double-click a token to select it" https://herdr.dev/tui/docs/quick-start/#use-the-mouse
[^click]: "Herdr is mouse-native, so start by clicking panes, tabs, workspaces, and agents to focus them." https://herdr.dev/tui/docs/quick-start/#use-the-mouse
[^shiftright]: "Hold shift and right-click to use the outer terminal paste action instead of sending the click through Herdr." https://herdr.dev/tui/docs/windows-beta/#copy-and-paste
[^bracketed]: "Multiline text paste is bracketed so shells and agent prompts receive it as one paste instead of submitting each line separately." https://herdr.dev/tui/docs/windows-beta/#copy-and-paste
[^detect]: "scans descendants of the pane shell and recognizes direct agents plus common command wrappers, including npm/Node and Git Bash process chains." https://herdr.dev/tui/docs/windows-beta/#supported-on-windows
[^cwd]: "the process field Herdr can inspect does not reliably track later logical cd changes in PowerShell." https://herdr.dev/tui/docs/windows-beta/#partial-support
[^cursor]: "the default host_cursor = "auto" draws Herdr's cursor as terminal cell content on native Windows and WSL." https://herdr.dev/tui/docs/windows-beta/#cursor-rendering
[^shiftenter]: "if it reports shift+enter as plain Enter, Herdr can only forward plain Enter." https://herdr.dev/tui/docs/windows-beta/#keyboard-and-mouse
[^elevated]: "Elevated Windows servers require an administrator client by default" https://herdr.dev/tui/docs/windows-beta/#supported-on-windows
[^update]: "Compatible running servers keep their panes alive. Restart a server later only when you need server-side changes from the release." https://herdr.dev/tui/docs/windows-beta/#not-supported-on-windows
[^capture]: "Disabling capture also disables Herdr's mouse controls, including clicking tabs and dragging split borders." https://herdr.dev/tui/docs/quick-start/#use-the-mouse
[^native]: "Native mode restores the IME anchor, but it can reintroduce occasional cursor flicker" https://herdr.dev/tui/docs/windows-beta/#cursor-rendering
[^allowunelev]: "Either option allows ordinary local processes belonging to that account to control administrator panes" https://herdr.dev/tui/docs/windows-beta/#supported-on-windows
[^wturl]: "For reliable plugin priority on those URLs, set "experimental.detectURLs": false in Windows Terminal's settings.json." https://herdr.dev/tui/docs/quick-start/#use-the-mouse
[^img]: "Herdr's own clipboard-image reader is not wired into local native Windows panes" https://herdr.dev/tui/docs/windows-beta/#partial-support
