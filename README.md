# Video Transcriber AI Skills

Official Skills from [Video Transcriber AI](https://videotranscriber.ai/) — connect your AI client, transcribe public media, and turn transcripts into useful notes.

[![Validate Skills](https://github.com/VideoTranscriberAI/videotranscriber-skills/actions/workflows/validate-skills.yml/badge.svg)](https://github.com/VideoTranscriberAI/videotranscriber-skills/actions/workflows/validate-skills.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) | [简体中文](README_zh.md)

## Start here

1. Install the Skills for your client using the instructions below.
2. Say **“Help me connect Video Transcriber AI.”** The Skill checks for a working connection, including an existing API Key. On first use, clients that support remote MCP OAuth open a browser for you to sign in to Video Transcriber AI and grant access. The client manages your tokens.
3. Once connected, send a public media link and ask for a transcript, subtitles or notes.

**Transcription uses your Video Transcriber AI account's API Quota.** Website credits and unlimited website plans do not cover API calls. You can paste a transcript or attach subtitles for analysis without signing in or using API Quota. Your host's own model pricing still applies.

## Install for your client

### Codex desktop and CLI

```bash
codex plugin marketplace add VideoTranscriberAI/videotranscriber-skills
codex plugin add videotranscriber-skills@video-transcriber-ai
```

After adding the marketplace, desktop users can also select **Video Transcriber AI Skills** in the plugins directory. Open a new conversation and ask to connect. Follow the native OAuth prompt if sign-in is needed. [Codex connection steps](skills/setup-videotranscriber/references/clients.md#codex)

### Claude Code

For first-time OAuth, install the standalone Skills. With the Skills CLI, run the following in your terminal and select **Claude Code** and all three Skills:

```bash
npx skills add VideoTranscriberAI/videotranscriber-skills
```

Ask to connect, then use Claude Code’s `/mcp` panel for authorization. The [manual standalone installation](docs/INSTALLATION.md#claude-code--standalone-skills) is also available.

If you already use the Claude marketplace plugin's private API Key form, continue using that connection. To install this **API Key variant**, run in Claude Code:

```text
/plugin marketplace add VideoTranscriberAI/videotranscriber-skills
/plugin install videotranscriber-skills@video-transcriber-ai
```

### OpenClaw / ClawHub

Install [Video Transcriber AI Skills](https://clawhub.ai/plugins/videotranscriber-skills) from ClawHub:

```bash
openclaw plugins install clawhub:videotranscriber-skills@latest
```

With bundle 0.5.0 or later, ask **“Help me connect Video Transcriber AI.”** A working Gateway connection is reused. New users can sign in through OpenClaw's native OAuth. Version 0.4.2 uses API Key setup. [OpenClaw connection guide](skills/setup-videotranscriber/references/openclaw.md) · [Package and release instructions](docs/CLAWHUB.md)

### WorkBuddy and other local clients

WorkBuddy imports the three per-Skill ZIPs through **Skills → Add Skill → Upload Skill**. Its separate Token connector uses a private API Key form. [WorkBuddy packages](docs/WORKBUDDY.md)

For Cursor, Windsurf, Gemini CLI, GitHub Copilot CLI, VS Code, Cline and Roo Code, use the Skill installer supported by your host. The setup Skill guides the active client's native authorization when available. For clients without native OAuth or when you choose a Key, use a private client form or the [local Key helper](skills/setup-videotranscriber/references/local-setup.md). [Client-specific routes](skills/setup-videotranscriber/references/clients.md)

### ChatGPT web

In a workspace that allows custom MCP connections, add the public server URL `https://videotranscriber.ai/mcp` in ChatGPT's custom MCP server/app settings, select OAuth and complete the tool scan. This uses the web workspace's connection controls. GitHub Skill installation uses the local client routes above. [OpenAI setup and permissions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

## Just ask naturally

```text
Help me connect Video Transcriber AI and check the connection.
```

```text
Transcribe this video, then summarize it as learning notes: https://www.youtube.com/watch?v=e8WaTlzuid0
```

The second example uses the official product video and creates a real task that consumes API Quota. It is not a connection check.

```text
Check the previous transcription again.
```

```text
Summarize the attached subtitles and extract action items.
```

You do not need to memorize Skill names or invoke the transcription and analysis Skills separately. Pending tasks are resumed with their original ID rather than recreated.

## Try without signing in

Paste the following fictional subtitles and ask “Summarize these subtitles”:

```srt
1
00:00:00,000 --> 00:00:04,000
Today we compared two onboarding screens.

2
00:00:04,000 --> 00:00:09,000
We chose the shorter screen. Mei will prepare the draft by Friday.
```

This exercises transcript analysis without calling the transcription service. An [official product-video subtitle example](examples/transcript-insights/official-video-subtitles.srt) and [expected output](examples/transcript-insights/official-video-expected-output.md) are also included.

## Included Skills

| Skill | What it does |
| --- | --- |
| `setup-videotranscriber` | Connects or upgrades the active client, verifies access without a paid call, and guides recovery. |
| `transcribe-media` | Transcribes public media, retrieves SRT/VTT, resumes tasks, and hands the text to analysis. |
| `transcript-insights` | Produces requested summaries, insights, actions, open questions, translations, chapters, decisions, learning notes, and mind maps. |

If no analysis output is specified, transcript-insights returns Executive Summary, Key Insights, Action Items, and Open Questions. It matches the user's language and preserves source evidence.

## Inputs and limits

- Transcription accepts supported public HTTP/HTTPS media URLs and existing task IDs. Local/private media upload is not supported by these MCP tools.
- Text analysis accepts pasted content or accessible TXT, Markdown, SRT, VTT, and recognizable transcript JSON files.
- Basic transcription is the default. Advanced models and paid chapters/translation are used only when requested; summarizing a video does not silently enable those API features.
- Failed tasks are not automatically recreated. Unknown facts, owners, dates, and timestamps are not invented.

## Connection help

The service uses remote Streamable HTTP at `https://videotranscriber.ai/mcp`. To upgrade, ask **“Switch my existing Video Transcriber AI API Key connection to OAuth.”** The Skill guides a switch in the active client and keeps the Key valid. If authorization fails or is cancelled, you choose whether to retry or use the Key.

A saved setting is reported as configured. Verification requires authenticated tool discovery (`tools/list`). It consumes no API Quota and does not establish your balance. [Connection and recovery steps](skills/setup-videotranscriber/references/clients.md)

For terminal/manual Skill installation and explicit Skill invocation, see [advanced installation](docs/INSTALLATION.md). Architecture and contribution details: [architecture](docs/ARCHITECTURE.md), [contributing](CONTRIBUTING.md), [roadmap](ROADMAP.md), [release notes](RELEASE_NOTES.md).

## Privacy and license

Transcription sends the supplied media URL and selected options to Video Transcriber AI. Transcript analysis runs in the host agent environment, subject to its configuration and data policy. Do not commit private transcripts, credentials, or signed result URLs. See [product privacy](https://videotranscriber.ai/privacy).

Licensed under the [MIT License](LICENSE).
