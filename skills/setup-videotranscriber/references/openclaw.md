# Connect Video Transcriber AI in OpenClaw

For supplied text, SRT or VTT, use `transcript-insights` directly. For an MCP request, identify the Gateway, profile and account serving this conversation. The setup Skill works with OpenClaw's native MCP controls. Never run the desktop Key helpers, inspect a credential file, or ask for a password, authorization code, callback URL, token or Key in chat.

## Reuse the active connection

Inspect the redacted MCP inventory for `https://videotranscriber.ai/mcp`, including aliases and plugin entries. Check tool discovery for the intended account before changing anything. Reuse a working OAuth or API Key connection, including the native Gateway entry configured for ClawHub 0.4.2. Recover a saved connection in its current mode. If multiple entries match, resolve which to use. A plugin upgrade alone does not authorize changing the authentication method.

If an operator previously used a bundle-provided Key entry and it disappeared on update, restore one native entry using the same private Key reference once the old entry is inactive. Do not collect the Key again. On shared Gateways, confirm the connection belongs to the intended account before reusing it. Changes to a shared entry require the Gateway operator.

## First connection with OAuth

Use remote Streamable HTTP on an OpenClaw version with native MCP OAuth. For a new **personal Gateway** connection, register the server once in the active profile. This example uses the name `videotranscriber`. Use an available name if it already identifies a different service.

```bash
openclaw mcp set videotranscriber '{"url":"https://videotranscriber.ai/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login videotranscriber
```

The user follows the Gateway's sign-in link in their browser and grants Video Transcriber AI access. OpenClaw handles the callback and token refresh. A remote Gateway needs a callback address reachable from that browser.

For a **Gateway shared by people with separate accounts**, the operator must configure the externally reachable HTTPS `gateway.publicOrigin` and set the following server definition in the intended profile. Use it in place of the personal Gateway example. Each person asks to connect in their own authenticated, private Control UI chat and opens their own sign-in link. CLI login manages the operator's shared credentials. Never substitute the operator's identity for the requester's account. If the installed version or chat surface cannot provide per-requester sign-in, tell the operator before configuring shared credentials.

```json
{
  "url": "https://videotranscriber.ai/mcp",
  "transport": "streamable-http",
  "auth": "oauth",
  "oauth": {"identity": "per-requester"}
}
```

If native OAuth is unavailable, offer the Key route for the intended account. If an OAuth attempt is cancelled or fails, stop at the last observed stage (discovery, sign-in, consent, callback, refresh or tool listing). Let the user choose whether to retry this entry or use a Key.

## API Key and explicit migration

For a user who selects API Key, use the Gateway's existing private secret source or have the operator set `VS_API_KEY` through the service's secret input or the active profile's private `.env` editor. Preserve other entries. An export in a different terminal does not configure a running or remote Gateway. Apply the service environment through its normal reload/restart procedure.

Use this native server definition for that Key connection. The literal variable reference is expanded by the Gateway's config loader. Keep the actual Key out of commands, output and Skill settings.

```json
{
  "url": "https://videotranscriber.ai/mcp",
  "transport": "streamable-http",
  "headers": {"Authorization": "Bearer ${VS_API_KEY}"}
}
```

When the user explicitly asks to upgrade, keep the original name, profile, account and private Key source. Use the MCP settings editor to detach only its static bearer binding and select native OAuth on that entry. Preserve other settings. Follow the appropriate personal or per-requester sign-in flow above. A cancelled upgrade leaves the Key valid. Restore its binding on the same entry only if requested, then verify it. If an older plugin still contributes a Key entry, confirm it is inactive before enabling another route.

## Verify and resume

On a personal Gateway, `openclaw mcp probe <name>` opens a fresh connection. On versions offering `mcp doctor <name> --probe`, use that live probe. For per-requester OAuth, check fresh discovery in the signed-in requester's session. An operator probe cannot verify another person's access.

Confirm that authenticated `tools/list` returns `create_transcription`, `get_transcription` and `get_transcription_result` (OpenClaw may prefix the names). If only the configuration, browser consent or cached inventory is visible, report that stage and say tool discovery is pending. Never call `create_transcription` to check the connection. Transcription uses the authorized account's API Quota. Resume an existing task in its owning account with the original `request_id`.

For a rejected Key, replace it privately only after an explicit invalid/revoked-Key error. For a generic 401/403, check Gateway binding and access policy. For a disabled account, direct the user to account settings or support.

[OpenClaw MCP commands](https://docs.openclaw.ai/cli/mcp) · [OAuth and requester identity](https://docs.openclaw.ai/cli/mcp/transports) · [Gateway environment](https://docs.openclaw.ai/help/environment)
