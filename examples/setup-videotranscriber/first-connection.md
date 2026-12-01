# First connection

Request:

```text
我已经装好了，帮我连接 Video Transcriber AI。
```

Expected behavior:

- Identify the current client, or ask one client-selection question when unknown.
- Reuse a working connection. When connecting for the first time in a client that supports native OAuth, register the Streamable HTTP endpoint and use the client's browser sign-in.
- Explain that transcription uses the signed-in user's API Quota. The client handles credentials. On cancellation or failure, let the user choose whether to retry or use an API Key.
- Check authenticated connection status/tool discovery without creating a transcription.
- Clearly distinguish verified access from configuration awaiting verification.
- An explicit request to upgrade a working API Key uses a single connection and requires fresh authenticated discovery through OAuth.
- Invite a public media URL only after connection verification. Offer the text-only demo if the user wants to try analysis first.
