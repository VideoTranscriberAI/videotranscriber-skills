# Video Transcriber AI Skills for OpenClaw

Transcribe public audio or video and turn transcripts into subtitles, summaries or learning notes. To install the plugin from ClawHub, run:

```bash
openclaw plugins install clawhub:videotranscriber-skills@latest
```

Ask **“Help me connect Video Transcriber AI and check the connection.”** OpenClaw reuses your working connection, including an existing API Key. On first use with native OAuth, follow the browser prompt to sign in and grant access. The connection check lists tools without creating a transcription. Once connected, send a public media URL and ask for the output you want.

To switch an existing Key connection, ask **“Switch my Video Transcriber AI connection to OAuth.”** See the [OpenClaw connection guide](skills/setup-videotranscriber/references/openclaw.md) for personal and shared Gateways, API Key setup, and recovery.

| Skill | When to use it |
| --- | --- |
| `setup-videotranscriber` | Connect, switch authentication or check access. |
| `transcribe-media` | Transcribe public media or retrieve an existing task by ID. |
| `transcript-insights` | Analyze supplied text or subtitles without signing in. |

Transcription sends the media URL and selected options to Video Transcriber AI and uses the authorized account's API Quota. Analyzing supplied text uses the host agent and its data policy. [Privacy](https://videotranscriber.ai/privacy) · [Terms](https://videotranscriber.ai/terms) · [MIT License](LICENSE)
