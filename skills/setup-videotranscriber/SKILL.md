---
name: setup-videotranscriber
description: Connect Video Transcriber AI, verify MCP access, switch an existing API Key connection to OAuth on request, or recover from authorization and tool-discovery errors in the active client.
---

# Connect Video Transcriber AI

Use this workflow for “帮我连接 Video Transcriber AI”, connection checks and explicit authentication changes. Reply in the user's language. Keep the original request, account, media URL and task ID across setup. For supplied transcript text or subtitles, go directly to analysis. A [text-only demo](references/first-run.md) is available.

## Choose one connection

In OpenClaw, follow the [Gateway connection guide](references/openclaw.md) for both authentication methods. Keep credentials and tool calls in the active Gateway and profile. The desktop Key helpers cannot configure or call an OpenClaw connection.

1. Identify the active client and profile. Inspect its current MCP server status, including user and plugin entries and aliases for `https://videotranscriber.ai/mcp`. Use a redacted status view. Never print complete configs, credentials or environment values. If multiple accounts, profiles or entries match, resolve which one the user intends before changing settings.
2. On a normal connect request, verify and reuse the existing connection, including API Key connections. If a saved entry needs attention, recover that entry through its current authentication method. Only switch a working Key connection when the user asks to upgrade to OAuth.
3. For a first connection, use the active client's [native OAuth route](references/clients.md) when it supports remote Streamable HTTP and MCP OAuth. Register the endpoint once without an Authorization header, then start the client's sign-in action if needed. The user signs in to Video Transcriber AI and grants access in the browser. The client handles the callback, token storage and refresh. Never collect a password, authorization code, callback URL or token, or ask an OAuth user for an API Key.
4. Use the **API Key route** when native OAuth is unavailable or the user chooses a Key. For an existing OAuth entry, switch the same entry in the client's settings when the user chooses a Key. Use the client's private credential form or [local Key helper](references/local-setup.md) in the selected user profile. If OAuth was attempted and failed, explain the observed stage and wait for the user's choice before switching. Keep one active connection for this endpoint.
5. Explain that transcription uses the **API Quota of the authorized user's API account**. Website credits and unlimited website plans do not cover it. A setup request alone never authorizes a transcription.

## Verify and continue

Use fresh authenticated MCP discovery on the selected server. After initialization, `tools/list` should expose `create_transcription`, `get_transcription` and `get_transcription_result` (the host may prefix their names). Use the client's reconnect or scan-tools action when necessary. A saved URL, a browser consent screen or cached tool names alone only establish partial progress. If the host cannot show fresh discovery, report the last confirmed step. Never submit a paid request to test access.

Once verified, resume the original request. For OAuth, use native tools. If tools are missing, check fresh discovery on this same entry. After cancelled or failed sign-in, a request to resume an old task may recheck the current connection. Reopen interactive authorization only if the user chooses to retry. For a **confirmed API Key** connection, prefer native tools. When they have not loaded and the local caller can read the saved Key, follow [same-session tool calls](references/local-setup.md#same-session-tool-calls). A Key helper's `credential_verified` confirms service discovery only. Keep a supplied task ID and query it in the same account.

## Switch or recover

- An explicit request such as “把现有 API Key 连接改成 OAuth” starts the [single-connection switch](references/clients.md#switch-an-existing-api-key-to-oauth). Keep the Key valid. Report success only after authenticated tool discovery through OAuth.
- On OAuth cancellation, stop. On failure, name the last observable stage (server discovery, browser login/consent, callback, refresh or authenticated tool listing). If the client gives no detail, say which step remains unverified. Offer to retry the same entry or use the Key route. Wait for the user to choose. During an upgrade, retain the option to restore the original Key source. Never silently rewrite a connection or create a second entry.
- For Key errors, follow [local Key recovery](references/local-setup.md). Only recognized invalid/revoked Key responses justify requesting replacement. An account-disabled or gateway error needs its own remedy. `client_managed_auth` directs the Agent back to the native client, including when a Key lives in a plugin credential store.
- For insufficient quota, point to the API account balance and keep the original task. Setup must never initiate a purchase or recreate a task.
