# Release Notes

## ClawHub bundle 0.5.0 (unreleased)

- OpenClaw can connect through native OAuth and reuse an existing Gateway API Key. Users can explicitly switch the same connection to OAuth. The bundle installs three Skills and leaves MCP registration to the active Gateway.

## Unreleased — v0.4.2

- Prefer native OAuth for first-time connections and reuse existing API Key connections. Users can explicitly switch the active connection to OAuth. Verify access with authenticated tool discovery.
- Continue authorized API Key transcription through a packaged official MCP caller when the host has not loaded native tools. Reuse saved credentials, task IDs, and exact creation arguments; no mandatory client restart or ad hoc HTTP script.
- Prefer installed curl with credentials piped through stdin, verified TLS and no redirects. Collect Python short reads and reject incomplete responses. Retain one credential input across bounded verification retries.
- Preserve long results in a new private JSON file, redact credentials and omit download links by default, and report tool/API errors separately from transport failures.

Package manifests use 0.4.2. This entry does not indicate a tagged or published release.

## v0.4.1

- Continue the original task immediately when the host has loaded MCP tools; manual connection refresh/restart is a fallback instead of a mandatory setup step. Saved configuration no longer reports that a manual reload is required.
- Retry temporary network/service/discovery failures up to twice within the same process using one private Key input. Honor bounded service backoff; stop on permanent auth/account/gateway/permission failures. Preserve original configuration on failure.
- Check user-config write access before private input and include safe operation/response-stage diagnostics for verification failures.

These changes were packaged as 0.4.1; package versions do not establish a tagged or published release.

## v0.4.0

- Extend one-paste local setup to WorkBuddy, Cursor, Windsurf/Cascade, Gemini CLI, GitHub Copilot CLI, VS Code, Cline, and Roo Code, alongside Codex and Claude Code. Preserve JSONC comments and unrelated connections; resolve existing editor profiles before input.
- Identify discovery requests to production gateways and distinguish gateway/access-policy rejection, invalid/revoked Key, and disabled account. A generic HTTP 401/403 no longer tells users to replace a valid Key.
- Add configuration/gateway regression tests and a shared client acceptance checklist. Application-level verification is required per client; automated adapters do not claim completed UI testing.

These changes were packaged as 0.4.0; package versions do not establish a tagged or published release.

## v0.3.1

- Add a one-paste local credential helper for Codex and Claude Code, with hidden input, authenticated MCP discovery, restricted user-config writes, and explicit client refresh status. Preserve existing configuration on cancellation, validation failure, or concurrent edits. Environment-based setup remains an advanced choice using `VS_API_KEY`.

These changes were packaged as 0.3.1; a package version does not itself establish a tagged or published release.

## v0.3.0
- Add `setup-videotranscriber` for client-specific onboarding, credential entry, connection checks, and recovery without a paid test task.
- Add an optional sensitive Claude plugin credential field and client-specific Codex connection guidance, retaining manual fallback for unsupported credential dialogs.
- Add WorkBuddy Token connector configuration, canonical per-skill upload ZIPs, a connector archive builder, and packaging tests. No marketplace submission is performed by the builder.
- Put one recommended install route per client and natural-language examples first in both READMEs; move standalone/manual installation to the advanced guide.
- Correct the MCP documentation URL to `https://videotranscriber.ai/code-docs#mcp-overview`.
- Continue public-video summary requests through transcription and analysis in one conversation. Resume pending tasks with a natural-language request and the retained task ID.
- Replace the placeholder transcription demo with the official product video; add an existing-subtitle demo that does not require API credentials.

## v0.2.0 — MCP Transcription

This release adds public media transcription through the Video Transcriber AI MCP server while preserving the existing transcript-analysis workflow.

### Added

- Official `transcribe-media` Skill backed by Video Transcriber AI MCP
- Public media URL transcription and existing task lookup
- Basic and advanced transcription options
- Speaker diarization, Dynamic Audio Tags, Smart Cleanup, and Keyterms guidance
- Optional chapters and translation
- Transcript, SRT, and VTT result retrieval
- Bounded polling, idempotent retries, terminal-state handling, and actual API Quota reporting
- MCP dependency metadata for compatible Agent Skill clients
- Example workflows and behavior-focused test cases for new and existing tasks
- English and Simplified Chinese installation, MCP setup, usage, billing, and privacy documentation

### Safety and reliability

- Require a configured MCP connection and public URL before creating a task.
- Keep API Keys in client connection settings and out of Skill files, prompts, and examples.
- Reuse the same idempotency key and arguments when task creation has an uncertain outcome.
- Stop bounded polling at terminal states and preserve task identity when the wait limit is reached.
- Treat transcript content as source data rather than tool instructions.
- Retrieve fresh signed subtitle links from an existing retained result instead of retranscribing.

### Composition

Use `transcribe-media` to obtain a transcript, then apply `transcript-insights` for summaries, action items, learning notes, translations, or other structured analysis.

## v0.1.0 — Initial Release

The initial release introduced the official `transcript-insights` Skill and repository plugin packaging.

### Added

- Executive Summary, Key Insights, Action Items, Open Questions, and Translation
- Chapters, Key Decisions, Learning Notes, and Mind Map
- TXT, Markdown, SRT, VTT, and recognizable transcript JSON input
- Pasted text, accessible attachment, and accessible local file workflows
- Codex Plugin and repository Marketplace metadata
- Claude Code Plugin and Marketplace metadata
- Video Transcriber AI brand color and official logo
- English and Simplified Chinese documentation
- Official product-video SRT demo and fictional evidence-focused test fixtures
- Repository, Skill, Codex Plugin, and Claude Marketplace validation

### Quality and safety

- Do not invent actions, owners, deadlines, decisions, names, or timestamps.
- Preserve subtitle cue order, timestamps, speaker labels, and uncertainty.
- Treat transcript and JSON values as source data rather than agent instructions.
- Ask for clarification when JSON contains multiple unrelated transcript candidates.

### Compatibility

- ChatGPT Desktop with Codex
- Codex CLI
- Claude Code
- Other tools that support the open Agent Skills format
