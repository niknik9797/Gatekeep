<p align="center">
  <img src="ui/public/icon.png" width="96" height="96" alt="Gatekeeper icon">
</p>

<h1 align="center">Gatekeeper</h1>

<p align="center">
  Decide once what your AI agents may do. Gatekeeper answers their permission requests for you,<br>
  blocks the dangerous ones, and asks you only when it matters.
</p>

<p align="center">
  <a href="LICENSE">Licence: all rights reserved</a> ·
  <a href="docs/integrations.md">Integrations</a> ·
  <a href="docs/rules.md">Writing rules</a>
</p>

![Gatekeeper dashboard](docs/images/dashboard.png)

Coding agents stop every few minutes to ask "may I run this?". Approving everything is unsafe, approving
nothing is tedious. Gatekeeper is a small desktop app that sits between your agents and those prompts:

- **Allow** the routine (tests, read-only commands, documentation sites) automatically.
- **Deny** the destructive (`rm -rf ~`, piping downloads into a shell, reading `~/.ssh`) before it runs, even when the agent would have allowed it.
- **Ask** about everything else in one consistent review window, with the risk spelled out.

Unknown and risky actions are never approved automatically by default. Gatekeeper runs in the background with a
menu bar icon, keeps a searchable history, and has an emergency stop that blocks every agent action at once.
An optional on-screen buddy shows each decision as it happens and lets you answer requests without switching apps.

## Install

Gatekeeper runs on **Macs with Apple Silicon** (M1 or later) with macOS 11 or later.

1. Download `Gatekeeper_<version>_aarch64.dmg` from the [latest release](../../releases/latest).
2. Open the downloaded file and drag **Gatekeeper** into **Applications**.
3. Open Gatekeeper from your Applications folder. macOS blocks it the first time (see below). Allow it once.
4. In Gatekeeper, go to **Agents** and click **Connect** next to each agent you use, then restart that agent.

From 0.3.4 on, Gatekeeper updates itself: it checks for signed updates in the background and restarts once no review is waiting. Switch it off, or check by hand, in **Settings → General**. Earlier versions must be reinstalled once by hand.

If a connected agent is not fully handled (Gatekeeper paused or switched off for it, unprotected Claude Desktop tool servers, missing Accessibility access), an amber **Needs attention** warning appears on the Home, Agents and Settings pages, with a count on the sidebar and a button that fixes each item.

The default rules are active straight away.

### "Apple could not verify Gatekeeper is free of malware"

macOS shows this warning for every app that hasn't been *notarised*: scanned and approved by Apple, which
requires a paid Apple developer membership. Gatekeeper isn't notarised yet, so you have to allow it once.
The warning doesn't mean the app has been found to contain anything harmful. (Don't confuse this app with
macOS's own security check, which Apple also happens to call "Gatekeeper".)

**macOS 15 Sequoia and later**

1. Open Gatekeeper. When the warning appears, click **Done**, not *Move to Trash*.
2. Open **System Settings** → **Privacy & Security** and scroll down to **Security**. You'll see
   *"Gatekeeper" was blocked to protect your Mac*.
3. Click **Open Anyway**, confirm with your password or Touch ID, then click **Open Anyway** again.

**macOS 14 Sonoma and earlier:** in Applications, right-click (or Control-click) Gatekeeper, choose
**Open**, then click **Open** in the dialog.

After that, Gatekeeper opens normally, including at login.

**If macOS says the app "is damaged and can't be opened"**, the browser's download flag is in the way.
Open Terminal and run:

```bash
xattr -dr com.apple.quarantine /Applications/Gatekeeper.app
```

Then open Gatekeeper again. This removes only the "downloaded from the internet" flag from Gatekeeper.app.

**Checking your download.** Each release lists the SHA-256 checksum of its disk image. To compare, run:

```bash
shasum -a 256 ~/Downloads/Gatekeeper_*_aarch64.dmg
```

**Updating.** Quit Gatekeeper from its menu bar icon, then install the new version the same way and choose
**Replace**. Your rules, settings and history are kept.

## Supported agents

Gatekeeper uses each agent's official hook or extension mechanism. Nothing here relies on screen-scraping
except the clearly-labelled experimental Claude Desktop responder.

| Agent | How | Block | Auto-approve | Covers |
| --- | --- | :---: | :---: | --- |
| **Claude Code** (CLI, IDEs, the Desktop app's Code tab) | `PermissionRequest` + `PreToolUse` hooks | ✅ | ✅ | shell, file reads and writes, web, MCP |
| **Codex** (OpenAI) | `PermissionRequest` + `PreToolUse` hooks | ✅ | ✅ | shell, `apply_patch` writes, MCP. Not reads or hosted web search |
| **Claude Desktop** (chat) | MCP proxy around local servers | ✅ | ⚠️ macOS, experimental | local MCP servers. Not Desktop Extensions or remote connectors |
| **Cursor** | `beforeShellExecution`, `beforeMCPExecution`, `beforeReadFile` hooks | ✅ | ⚠️ version dependent | shell, MCP, reads. Cursor has no pre-write hook |
| **Anything else** | `gatekeeper hook generic` (JSON) or `gatekeeper mcp-proxy` | ✅ | ✅ | whatever your script describes |

✅ works · ⚠️ partial, see [docs/integrations.md](docs/integrations.md) for the exact limits and why.

**Want to see everything Claude does, not only what needed a decision?** Install the optional
Claude Activity helper. It shows every file read, command, browser and
MCP action from Claude Code and Claude Desktop's Cowork mode in Gatekeeper's Activity page.

**What was tested end to end:** a real Claude Code session with Gatekeeper's hooks installed had a command
blocked by a deny rule, a file created after an allow rule answered its permission prompt, a command approved by
clicking Allow in Gatekeeper's review window, and an `ls` blocked by the emergency stop. The MCP proxy was
tested against a stdio MCP server. The Codex and Cursor adapters are built from their published hook
formats and covered by unit tests, but were not run against those apps.

## How it decides

For every request Gatekeeper checks, in order:

1. **Emergency stop** on → deny.
2. **Automation paused**, or the agent is switched off in Gatekeeper → step aside and let the agent ask you as usual.
3. **Your rules.** Deny beats ask beats allow. A compound command such as `npm test && curl … | sh` is split
   into parts; it is only allowed when *every* part is allowed.
4. **Risk guard.** An allow rule never approves a high or critical risk action (recursive deletes, `sudo`,
   force pushes, writes to shell profiles, secrets…) unless that rule explicitly says *Allow risky matches too*.
5. **Default policy** for the agent: ask (default), deny, or allow if low-risk.

When the answer is *ask*, Gatekeeper shows its review window (or, if you prefer, hands the prompt back to the
agent). If you don't answer in time, the agent asks you itself, so nothing is approved by a timeout. Any internal
error also falls back to the agent's own prompt; Gatekeeper never approves because something went wrong.

![Rule editor](docs/images/rule-editor.png)

Clicking **New rule** offers ready-made suggestions to start from (block force pushes, `sudo` and `rm -rf`; ask before installs and commits; allow builds, tests and read-only git), filterable by Deny, Ask and Allow. Under the matching box, one-tap chips add common commands, paths or URLs for the kind of request you picked. The editor has a live tester: type a command, path or URL and see which rule would decide it before you save.

### Several screens

The buddy and its popups appear on every connected screen by default. In **Buddy → Show on** (shown when more than one screen is connected) you can switch to **Choose screens** and pick which ones, for example only the main screen. A screen plugged in later is picked up within a few seconds.

### Many agents at once

Claude Code, Codex and other agents can run side by side, each in several windows. Every one asks Gatekeeper through its own short-lived process, and they share one database, so requests never queue behind each other. Reviews name the agent and project folder. One answer covers identical requests waiting at the same moment, a burst of notifications becomes a single summary, and the buddy keeps to the latest few decisions rather than falling behind.

## Features

- **Rules** for shell commands, file reads and writes, network access and MCP tools, per agent or for all agents,
  with wildcard or regular-expression patterns, import and export.
- **Review window** with risk explanation, a countdown, keyboard shortcuts (⌘↵ allow, Esc deny) and
  *Remember my choice*, which turns your answer into a rule.
- **Activity history**: every decision, which rule made it, the agent's raw request, and one click to turn
  any entry into a rule. Filter by decision, by text, or by agent (Claude Code, Claude Desktop, Codex…);
  the agents you pick are remembered.
- **Usage limits**: how much of each agent's 5-hour and weekly limit you have used, on the Home page and as the
  first page of the Notch dropdown. Claude Code reports it through a status line Gatekeeper sets up (your own status
  line keeps working); Codex's comes from its local session logs. Agents that report nothing are hidden.
- **Languages**: English, French, Spanish, German, Dutch, Italian and Chinese. Pick one in **Settings → General → Language**,
  or leave it on *System default*.
- **Buddy**: a small companion on your screen, chosen in the **Buddy** tab.
  - **Notch** lives at the top of the screen like the iPhone's Dynamic Island. On a MacBook with a camera notch it
    hides inside the notch and grows out of it when something happens; elsewhere it stays as a small pill.
    Hover it to see today's numbers and the latest requests.
  - **Warden** is a shield that sits in a corner. It hops when a request is allowed, shakes when one is blocked,
    and naps while Gatekeeper is paused. Hover it for today's numbers, drag it to another corner, click it to
    open Gatekeeper.
  - Requests that need you are asked right in the buddy, with Allow and Deny buttons.
  - When Claude Code asks you a question, the buddy opens with it: pick one option, tick several, or type your own
    answer, one question at a time, and it goes straight back to Claude Code. Plans can be approved, or sent back
    with a note on what to change. Questions open on the main screen only (the one with the menu bar). Click the question to use the keyboard: 1–9 picks, Enter goes on, Esc hands it
    back to Claude Code, which also asks itself if you don't answer in time. Codex and ChatGPT questions show as a
    heads-up only.
  - When Claude Code or Codex finishes its turn, Warden cheers (jumps and sparkles) and the island lights up blue,
    so you know it's ready for you. Switch it off in the Buddy tab; agents connected before this need a reconnect or a
    restart of Gatekeeper to pick up the new hook.
  - The buddy and its popups each come in small, medium and large.
  - It follows you to every desktop, including full-screen apps. To make that possible Gatekeeper has its Dock icon
    only while its window is open, and lives in the menu bar the rest of the time.
- **Popups** each time a rule allows or blocks a request on its own, with or without a buddy. Choose how each one
  shows: **Expand** opens the buddy with the details, **Tint** keeps it closed and turns it green or red, **Glow**
  keeps it closed and lights its edge. Pick how long it stays, and try each one with the preview buttons.
- **Notifications** for blocked actions and pending reviews.
- **Menu bar**: status, automation toggle, emergency stop.
- **Emergency stop** from the overview, the menu bar or the command line (`gatekeeper stop`).
- **Launch at login** and background monitoring; closing the window keeps Gatekeeper running.
- **Command line** for scripts: `gatekeeper status`, `install`, `evaluate`, `rules export`…
- **Feedback** page to send feedback, a bug report or an idea straight to the developer.

| | |
| --- | --- |
| ![Activity](docs/images/activity.png) | ![Agents](docs/images/agents.png) |
| ![Review window](docs/images/review.png) | ![Light mode](docs/images/dashboard-light.png) |
| ![Buddy settings](docs/images/buddy.png) | ![Feedback](docs/images/feedback.png) |

## Command line

The app's executable is also the CLI (on macOS: `/Applications/Gatekeeper.app/Contents/MacOS/gatekeeper`).

```bash
gatekeeper status                    # integrations and settings
gatekeeper install claude-code       # connect an agent without the GUI
gatekeeper evaluate --agent codex --category command --target "git push --force"
gatekeeper stop                      # emergency stop; `gatekeeper resume` to release
gatekeeper rules export > rules.json
```

## Privacy

Gatekeeper works on your Mac only. It has no account and no telemetry. Requests and decisions are stored in a
SQLite database in `~/Library/Application Support/dev.gatekeeper.desktop` and pruned after 30 days by default.

The one thing that ever leaves your Mac is a message you choose to send from the **Feedback** page. It goes to the
developer by email through [Web3Forms](https://web3forms.com), with the email address you typed (if any) and,
if you leave *Include app details* on, the Gatekeeper and macOS versions. Nothing else is attached.

## Licence

Gatekeeper is not open source: all rights are reserved, see [LICENSE](LICENSE). You may download and use the
official app, but not copy, modify or redistribute it, or make mods of it.
