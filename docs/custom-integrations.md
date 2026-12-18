# Custom integrations

Any tool that can run a command before doing something can ask Gatekeeper first.

## Generic JSON hook

Pipe a JSON object to `gatekeeper hook generic`:

```bash
echo '{"agent":"my-bot","category":"command","target":"git status","cwd":"/tmp"}' \
  | gatekeeper hook generic
# {"decision":"allow","reason":"Allowed by Gatekeeper rule \"Allow read-only shell commands\"."}
```

### Input

| Field | Required | Meaning |
| --- | --- | --- |
| `category` | yes | `command`, `file_read`, `file_write`, `network`, `mcp` or `other` |
| `target` | yes | the command, path, URL or `server/tool`. `command`, `path` and `url` are accepted as aliases. |
| `agent` | no | your integration's id (letters, digits, `-`, `_`). Shown in Activity and usable in rules. Default `generic`. |
| `tool` | no | the tool name, for tool-name filters. |
| `cwd` | no | working folder, used to resolve relative paths. |
| `session_id` | no | groups requests in Activity. |

The whole object is stored with the event, so you can add any extra fields for your own reference.

### Output

One line of JSON on stdout: `{"decision": "allow" | "deny" | "ask", "reason": "…"}`.

The exit code is `2` when the decision is `deny` and `0` otherwise, so a shell wrapper can simply do:

```bash
gatekeeper hook generic <<<"$payload" >/dev/null || { echo "blocked"; exit 1; }
```

`ask` means Gatekeeper did not decide: ask your user in your own way. When the Gatekeeper app is running and its
review mode is *Gatekeeper*, the hook first shows Gatekeeper's review window and waits for the user's answer
(up to the review timeout in Settings), so you only see `ask` if they did not answer.

If Gatekeeper itself fails, the output is `{"decision":"ask","reason":"Gatekeeper error"}`; it never allows on error.

## Wrapping an MCP server

Put `gatekeeper mcp-proxy` in front of any stdio MCP server:

```bash
gatekeeper mcp-proxy --agent my-app --server github -- npx -y @modelcontextprotocol/server-github
```

Configure your MCP client to run that command instead of the server. Every `tools/call` is checked against your MCP
rules (`github/<tool>`) and logged; denied calls are answered with an error result and never reach the server.
Everything else passes through unchanged.

## Checking a decision without logging it

```bash
gatekeeper evaluate --agent my-bot --category file_write --target ~/.zshrc
```

prints the verdict, the deciding rule and the risk assessment as JSON. Nothing is logged and no review is shown.
