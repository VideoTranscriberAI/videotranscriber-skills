# Advanced installation

For installation choices and a natural-language first run, start with the [English README](../README.md) or [中文说明](../README_zh.md). The local packages install Skills. MCP sign-in takes place in the active client. ChatGPT web uses its workspace's custom MCP settings.

## Agent Skills CLI

For agents supported by the Skills CLI:

```bash
npx skills add VideoTranscriberAI/videotranscriber-skills
```

Select `setup-videotranscriber`, `transcribe-media`, and `transcript-insights` and the intended agent. A standalone business Skill remains usable when the setup Skill is absent, with the documented manual connection fallback.

## Codex CLI — standalone Skills

```bash
git clone https://github.com/VideoTranscriberAI/videotranscriber-skills.git
mkdir -p ~/.agents/skills
cp -R videotranscriber-skills/skills/setup-videotranscriber ~/.agents/skills/
cp -R videotranscriber-skills/skills/transcribe-media ~/.agents/skills/
cp -R videotranscriber-skills/skills/transcript-insights ~/.agents/skills/
```

Check for existing Skill directories before copying; preserve local modifications and avoid installing a duplicate plugin/standalone copy. Start a new conversation if discovery does not refresh.

## Claude Code — standalone Skills

Use the same repository clone, then:

```bash
mkdir -p ~/.claude/skills
cp -R videotranscriber-skills/skills/setup-videotranscriber ~/.claude/skills/
cp -R videotranscriber-skills/skills/transcribe-media ~/.claude/skills/
cp -R videotranscriber-skills/skills/transcript-insights ~/.claude/skills/
```

Use standalone Skills for native OAuth. The Claude marketplace plugin provides a separate API Key route and can continue using its existing private credential. Use the [client connection steps](../skills/setup-videotranscriber/references/clients.md).

## Other local clients

The setup helper has adapters for Cursor, WorkBuddy, Windsurf/Cascade, Gemini CLI, GitHub Copilot CLI, VS Code, Cline, and Roo Code. Install all three Skills in a location the active host actually discovers; do not assume a Codex/Claude plugin is installed in another host. For supported clients, the Skills CLI route above can select the target Agent.

Then use ordinary language, such as “Help me turn this video into learning notes: URL.” Setup runs automatically if the transcription tools are missing. Reuse the active connection. First-time users can authorize through the client's native OAuth flow. If native OAuth is unavailable or the user selects a Key, use the private Key form or local helper. See [client-specific setup](../skills/setup-videotranscriber/references/clients.md).

## Updating existing Skills

Some installers skip an existing directory instead of upgrading it. When updating, compare the installed copy with the intended repository revision, preserve any local changes, and replace all three Skills consistently. Check user, project, and plugin installations for duplicate names. Start a fresh conversation; restart the client if discovery remains stale. Installing one missing Skill does not establish that the existing two were updated.

For first-use acceptance, remove only this service's connection and installed Skills with the user's authorization, then reinstall from the intended revision. Do not wipe the client's complete configuration. See [client acceptance](CLIENT_TESTING.md).

## Project installation

Copy a selected Skill directory under the host's project Skills path, such as `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Keep credentials out of the project and version control. Choose the installation route for the active client and authentication method.

## Explicit invocation

Natural-language requests are supported. These forms are useful when multiple installed Skills overlap:

```text
Use $setup-videotranscriber to connect Video Transcriber AI and check the connection.
Use $transcribe-media to transcribe a public media URL.
Use $transcript-insights to summarize the attached subtitles.
```

Claude Code plugin:

```text
/videotranscriber-skills:setup-videotranscriber
/videotranscriber-skills:transcribe-media
/videotranscriber-skills:transcript-insights
```

Standalone Claude Skills use `/setup-videotranscriber`, `/transcribe-media`, and `/transcript-insights`.

## Packaging and connection formats

- `.codex-plugin/plugin.json`: Codex plugin metadata and canonical Skills. Use setup to configure the client-owned MCP connection and credential.
- `.claude-plugin/plugin.json`: canonical Skills plus a plugin MCP entry referencing a sensitive `userConfig.api_key` value. No real credential is bundled.
- [WorkBuddy packages](WORKBUDDY.md): per-skill upload ZIPs and a Token connector adapter built from canonical sources.

The remote endpoint supports client-managed OAuth and Bearer API Keys. Follow the [client connection guide](../skills/setup-videotranscriber/references/clients.md) to reuse a connection or explicitly switch authentication.
