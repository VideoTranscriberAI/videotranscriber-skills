# Client connection steps

Video Transcriber AI serves remote Streamable HTTP at `https://videotranscriber.ai/mcp`. First inspect the effective connections in the active client and profile, including plugin-managed connections. Reuse the user's intended entry regardless of its local name. If a connection is already registered, skip all add commands below. If you cannot inspect the active host, guide the user to its MCP settings and state what remains unverified.

## Native OAuth

For a new connection, register the URL without a Key header or bearer environment variable. The client opens the browser for sign-in and consent, receives the callback and manages refresh. Use the options and controls available in the installed version.

### Codex

In Codex desktop, open Settings → MCP servers, add a Streamable HTTP server with the URL above and select Authenticate if prompted. For a new CLI connection:

```bash
codex mcp add videotranscriber --url https://videotranscriber.ai/mcp
```

Complete any authorization started by the client. If it still needs sign-in, run `codex mcp login videotranscriber` using the existing server name. Reconnect and inspect fresh native tool discovery in the MCP view. [Codex MCP documentation](https://developers.openai.com/codex/mcp/)

### Claude Code

For first-time OAuth, install the standalone GitHub Skills in Claude Code. The repository's Claude marketplace plugin includes its own API Key server and form. Keep that route for users who select or already use the plugin Key. If the plugin is installed with an empty Key field and the user wants OAuth, deactivate the plugin route and use standalone Skills before registering a server.

With standalone Skills and no existing connection, register one user-scoped server:

```bash
claude mcp add --transport http --scope user videotranscriber https://videotranscriber.ai/mcp
```

Open `/mcp`, select the server, authenticate and check freshly loaded tools. A static Authorization header selects Key authentication. Leaving the plugin Key field empty does not turn that plugin entry into an OAuth server. [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp)

### OpenClaw

Use the [OpenClaw Gateway connection guide](openclaw.md) to reuse the active account, choose shared or per-user OAuth, or manage an existing API Key connection.

### Other local clients

| Active client | First connection and verification |
| --- | --- |
| Cursor | Add the URL under the active user MCP settings (`mcpServers`, `url`). Use the client's sign-in prompt and refresh the server tools. [Cursor MCP](https://prod.cursor.com/docs/mcp) |
| Windsurf / Cascade | Use the active Cascade MCP view and remote `serverUrl`. Follow the host's Authenticate action and rediscover tools. [Cascade MCP](https://docs.devin.ai/desktop/cascade/mcp) |
| Gemini CLI | Use `httpUrl` for Streamable HTTP. Follow the browser prompt or run `/mcp auth videotranscriber` for the registered name, then inspect `/mcp list` after refresh. [Gemini MCP](https://geminicli.com/docs/tools/mcp-server/) |
| GitHub Copilot CLI | Register one HTTP server in its MCP settings. Use `/mcp auth <server-name>` when it needs authentication, then inspect the reconnected server. [Copilot CLI commands](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference) |
| VS Code | Use the active profile's MCP configuration or Copilot session's server actions as appropriate. Add an HTTP server and follow Authenticate when offered. Verify tools in that session. [VS Code MCP configuration](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) |
| Cline | For the CLI, use `cline mcp` and its Authorize OAuth action. In the extension, use Remote Servers → Streamable HTTP, then the authorization controls available in that version. [Cline MCP](https://docs.cline.bot/mcp/mcp-overview) |
| WorkBuddy | Upload the per-Skill ZIPs. Use native OAuth if the installed client has a compatible remote OAuth entry for this service. The repository's Token connector provides a private Key form. Reuse an installed connector before adding anything. [WorkBuddy MCP](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/MCP-Guide) · [Connector formats](https://open.workbuddy.cn/docs/connector) |
| Roo Code | Its global MCP configuration supports `streamable-http`. Check the installed version for native OAuth before offering that route. Use the Key guide when it lacks browser authorization. [Roo MCP](https://roocodeinc.github.io/Roo-Code/features/mcp/using-mcp-in-roo/) |

### ChatGPT web

Use the web workspace's custom MCP server/app settings if the account and workspace permissions allow it. Select the remote endpoint and OAuth, complete sign-in and scan the tools. The local GitHub Skill installer, Codex CLI commands and Python helpers apply only to their respective local clients. [OpenAI custom MCP connections](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

## Switch an existing API Key to OAuth

1. Start only on an explicit switch request. Identify the selected server name, profile, account and original Key source (private client field, environment reference, local Key entry or plugin). Keep a way for the user to restore the Key through its original private source before detaching it. If the client would erase the only local copy, explain that restoring Key access would require supplying a Key privately and let the user decide whether to proceed. Never display/export the Key, copy it to chat or create a backup file containing it.
2. Use the host's settings to change the **same entry** to native OAuth. Detach its static Authorization header or bearer reference from this server. Preserve unrelated headers, settings and other services. Leave the API Key valid in the account. If the settings are policy-managed or the client cannot switch in place, explain the specific manual switch before proceeding.
3. For a Key bound to the **Claude marketplace plugin**, use the client's plugin manager to disable that plugin in its original scope, preserving its saved Key. Confirm its MCP entry is inactive, use the standalone Skills and configure a single user-scoped HTTP entry. If a user-scoped entry already exists, select it. For a WorkBuddy Token connector, use an OAuth-capable route only if available and deactivate the Token connector before activating OAuth. If the client cannot confirm the old entry is inactive, stop at that step.
4. Start native sign-in, select the account that owns any existing task, and verify fresh authenticated `tools/list`. If the user cancels or the client reports an error, report the stage and wait. To retry, use the same OAuth entry. If the user chooses to restore the Key, switch that entry back via the original private source and verify discovery. For a plugin-managed Key, deactivate the OAuth entry before re-enabling the original plugin/connector. If the host requires removing an entry to switch, explain the effect and obtain the user's approval first. Never create a parallel fallback connection.

## API Key

Use a native private credential form or the [local Key helper](local-setup.md) for a selected Key connection. Obtain a Key from the [Video Transcriber AI API console](https://videotranscriber.ai/). Authentication is `Authorization: Bearer API_KEY`; enter the value in the private form. Hosted clients need a supported private credential UI. When switching a URL-only entry from OAuth to Key, use the client's authentication settings on the same entry. The helper protects URL-only and client-managed entries. If this host only supports removing and re-adding to switch, obtain approval to remove the selected entry first. After it is gone, use the normal private Key setup and verify discovery.

## Advanced: environment-based setup

Offer only if the user explicitly chooses environment setup. On the API Key route the one-paste helper persists the selected client's header and avoids desktop environment inheritance issues.

Codex non-secret registration command:

```bash
codex mcp add videotranscriber --url https://videotranscriber.ai/mcp --bearer-token-env-var VS_API_KEY
```

Claude Code non-secret registration command (literal variable reference):

```bash
claude mcp add --transport http --scope user videotranscriber https://videotranscriber.ai/mcp --header 'Authorization: Bearer ${VS_API_KEY}'
```

A user who chooses terminal setup can enter the Key in their own local `bash` session:

```bash
read -r -s -p "Video Transcriber AI API Key: " VS_API_KEY
export VS_API_KEY
printf '\n'
```

Then register and launch the client from that same environment. A terminal export does not update an already-running desktop app; a session variable is lost when the shell closes. Do not print the variable, expand it into command arguments, or claim that another Agent automatically inherits it.
