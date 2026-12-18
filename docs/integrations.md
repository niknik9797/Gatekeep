# Integrations

Each agent asks for permission in its own way. This page explains, agent by agent, what Gatekeeper hooks into,
what it can and cannot control, and what to watch out for. Clicking **Connect** in the Agents page (or running
`gatekeeper install <agent>`) makes the configuration changes described here. Before changing a config file for the
first time, Gatekeeper saves a copy next to it with the extension `.gatekeeper.bak`. **Disconnect** removes only
Gatekeeper's own entries.

Every integration runs the Gatekeeper executable itself as the hook command, `"<path to gatekeeper>" hook <agent>`.
If you move the app, open it once and reconnect the agents so the path is updated.

## Claude Code

**Support: full.** Uses Claude Code's official [hooks](https://code.claude.com/docs/en/hooks).

Gatekeeper adds two hooks to `~/.claude/settings.json` (or `$CLAUDE_CONFIG_DIR/settings.json`):

| Hook | What Gatekeeper does with it |
| --- | --- |
| `PreToolUse` (all tools) | Blocks the call when a **deny rule** or the **emergency stop** applies. Otherwise says nothing. This catches actions Claude Code would have allowed without asking. |
| `PermissionRequest` (all tools) | Runs whenever Claude Code is about to show its permission prompt. Gatekeeper answers *allow* or *deny*, or shows its own review window, or stays silent so Claude Code shows its normal prompt. |

Covered tools: `Bash`, `PowerShell`, `Read`, `Write`, `Edit`, `MultiEdit`, `NotebookEdit`, `Glob`, `Grep`,
`WebFetch`, `WebSearch` and every `mcp__server__tool`.

Notes:

- Restart running Claude Code sessions after connecting.
- Deny rules in your Claude Code settings still apply. Gatekeeper cannot approve something Claude Code's own settings deny.
- In `bypassPermissions` mode Claude Code never asks, so only the `PreToolUse` deny path is active.
- This also covers Claude Desktop sessions that run Claude Code (the **Code** tab and chat-mode sessions). Their
  requests are recorded under **Claude Desktop**, recognised by the `CLAUDE_CODE_ENTRYPOINT` Claude Code passes to hooks.

Verified against a real Claude Code session: deny, allow, review in Gatekeeper's window, and emergency stop.

## Codex (OpenAI)

**Support: full for shell, patches and MCP.** Uses Codex [hooks](https://developers.openai.com/codex/hooks),
which follow the same JSON schema as Claude Code's.

Gatekeeper adds `PreToolUse` and `PermissionRequest` hooks to `~/.codex/hooks.json` (or `$CODEX_HOME/hooks.json`).

- **Trust the hook.** Codex ignores new hooks until you approve them: run `/hooks` inside Codex and trust the Gatekeeper entry.
- Shell commands (`Bash` / `exec_command`), `apply_patch` (every file the patch touches is checked against your file-write rules) and `mcp__*` tools are covered.
- Codex does not expose file reads or its hosted web search to hooks, so those cannot be controlled.
- Codex only asks for approval according to its `approval_policy`. With `never`, there is no prompt to answer; deny rules still apply through `PreToolUse`.

Not run against a live Codex install; covered by unit tests built from the published format.

## ChatGPT (OpenAI, Mac app)

**Support: experimental.** The ChatGPT app for Mac runs its Codex and Work chats on this Mac with a bundled
copy of the Codex CLI, which reads the same `~/.codex/hooks.json`. So ChatGPT and Codex share one set of hooks:
connecting or disconnecting either one does the same for the other.

- **Trust the hook.** In ChatGPT, open **Settings → Hooks** and trust the Gatekeeper entry, then start a new chat.
- Hook payloads don't say which app sent them. A hook started by the ChatGPT app runs under it, so Gatekeeper
  checks its parent processes and records the request as ChatGPT instead of Codex.
- Covered: shell commands, `apply_patch` and MCP tools in chats that run on this Mac.
- Not covered: plain chats, cloud tasks and connectors. They run on OpenAI's servers and never ask this Mac.
- OpenAI documents the hooks for Codex, not for the ChatGPT app, so this depends on the app keeping that behaviour.

## Claude Desktop (chat)

**Support: partial.** Claude Desktop has no hooks API. Gatekeeper uses two mechanisms:

### MCP proxy (all platforms)

Every local MCP server in `claude_desktop_config.json` is wrapped so it runs through Gatekeeper:

```jsonc
// before
"github": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-github"] }
// after
"github": { "command": "/Applications/Gatekeeper.app/Contents/MacOS/gatekeeper",
            "args": ["mcp-proxy", "--agent", "claude-desktop", "--server", "github",
                     "--", "npx", "-y", "@modelcontextprotocol/server-github"] }
```

The proxy passes the MCP conversation through untouched, except for `tools/call` requests: those are checked
against your rules and logged. A denied call never reaches the server; Claude receives an error result saying
Gatekeeper blocked it. Disconnecting restores the original entries.

Claude Desktop shows its own *Allow* prompt **before** a call reaches the proxy, so the proxy can block and log
but cannot skip that prompt. Desktop Extensions and the built-in claude.ai connectors are not in the config file and
cannot be wrapped. A service that offers a remote MCP endpoint can be added as a local server through
[`mcp-remote`](https://www.npmjs.com/package/mcp-remote) instead, and then wrapped like any other server; see the
Claude Activity guide for a Supabase example.

Quit and reopen Claude Desktop after connecting.

### Accessibility responder (macOS, experimental, off by default)

Turn it on in **Settings → Claude Desktop dialogs → Answer Claude Desktop prompts**. macOS will ask you to grant Gatekeeper Accessibility access.
While Claude Desktop is running, Gatekeeper looks for its tool permission dialog in the accessibility tree. It only
reads text inside the small group that holds the dialog's **Allow once** and **Deny** buttons, so chat messages that
quote the dialog's wording are ignored. Claude Code permission prompts (shown as *Permission request: …*) are left to
the hooks, which have already answered them. It reads which tool and server the dialog is about, runs your rules, and presses **Allow once** or **Deny**. It never presses
*Always allow*. When the answer is *ask*, the dialog is left for you.

This depends on the wording and structure of Claude Desktop's dialog, which can change with any update. If it stops
recognising the dialog it does nothing, and you answer the prompt as usual. Gatekeeper is not signed with an Apple
developer certificate, so macOS can stop honouring the Accessibility permission after an update: if the responder stops
working, remove Gatekeeper from **System Settings → Privacy & Security → Accessibility** and add it again.

## Cursor

**Support: partial.** Uses Cursor's [agent hooks](https://cursor.com/docs/agent/hooks) in `~/.cursor/hooks.json`:
`beforeShellExecution`, `beforeMCPExecution` and `beforeReadFile`.

- **Blocking works.** A deny answer stops the action.
- **Auto-approve depends on the Cursor version.** Some versions ignore a hook's `allow`/`ask` answer and fall back to the agent's auto-run settings.
- Cursor has no hook before file writes, so write rules do not apply to Cursor.
- `beforeMCPExecution` does not run for cloud agents.

Restart Cursor after connecting. Not run against a live Cursor install.


## Claude Activity: see everything Claude does

**Support: show only.** Hooks only reach Gatekeeper when it has to decide something. The optional
Claude Activity helper follows the logs that Claude Code
(`~/.claude/projects`) and Claude Desktop's Cowork mode (`audit.jsonl` in each session folder) already keep. It
copies every tool call into Gatekeeper's history, a few seconds after it happens, with `hook = activity`.

- Claude Code and the Desktop Code tab: every tool call, including MCP and Chrome tools.
- Cowork: every tool call, plus each permission prompt and the answer you gave. Cowork sessions don't load
  `~/.claude/settings.json`, so Gatekeeper's hooks never run there, and this is the only way to see them.
- It cannot block anything. Calls Gatekeeper already logged through a hook are not logged again.

## Custom integrations

See [custom-integrations.md](custom-integrations.md) to connect your own agent, script or MCP server.

## Integrations that are not possible

- **ChatGPT desktop, Gemini and other chat apps** expose no permission mechanism Gatekeeper can use. Their MCP servers can still be wrapped manually with `gatekeeper mcp-proxy` if the app runs local stdio servers.
- **Hosted actions** (anything executed on the vendor's servers, such as hosted web search) happen outside your computer and cannot be intercepted.
