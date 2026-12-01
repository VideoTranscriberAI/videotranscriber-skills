# Video Transcriber AI Skills

[Video Transcriber AI](https://videotranscriber.ai/) 官方 Skills：连接 AI 客户端，转写公开视频，并整理摘要、字幕和学习笔记。

[![Validate Skills](https://github.com/VideoTranscriberAI/videotranscriber-skills/actions/workflows/validate-skills.yml/badge.svg)](https://github.com/VideoTranscriberAI/videotranscriber-skills/actions/workflows/validate-skills.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) | [简体中文](README_zh.md)

## 第一次使用

1. 按下方对应客户端的说明安装 Skills。
2. 说 **“帮我连接 Video Transcriber AI”**。接入 Skill 会先检查已有连接。可用的 API Key 连接会直接复用。首次连接时，支持远程 MCP 和原生 OAuth 的客户端会引导你在浏览器中登录 Video Transcriber AI 并同意授权，令牌由客户端管理。
3. 连接验证通过后，发一个公开音视频链接，说明需要全文、字幕还是学习笔记。

**转写消耗授权用户 API 账户的 API Quota。** 网站积分和无限会员权益不能抵扣。直接提供文字或字幕可以免登录分析，不消耗 API Quota，宿主模型费用按客户端规则计算。

## 选择你使用的客户端

### Codex 桌面端和 CLI

```bash
codex plugin marketplace add VideoTranscriberAI/videotranscriber-skills
codex plugin add videotranscriber-skills@video-transcriber-ai
```

添加 Marketplace 后，桌面端也可以在插件目录中选择 **Video Transcriber AI Skills**。打开新对话并要求连接，需要登录时按客户端原生提示授权。[Codex 连接步骤](skills/setup-videotranscriber/references/clients.md#codex)

### Claude Code

首次使用 OAuth，安装独立 Skills。使用 Skills CLI 时，在终端运行以下命令，选择 **Claude Code** 和本仓库的三个 Skill。

```bash
npx skills add VideoTranscriberAI/videotranscriber-skills
```

安装后说“帮我连接 Video Transcriber AI”，在 Claude Code 的 `/mcp` 面板中完成授权。也可以[手动安装独立 Skills](docs/INSTALLATION.md#claude-code--standalone-skills)。

已经在 Claude 插件私密表单里保存 API Key 的用户可以直接沿用。要安装这个 **API Key 版本**，在 Claude Code 内执行以下命令。

```text
/plugin marketplace add VideoTranscriberAI/videotranscriber-skills
/plugin install videotranscriber-skills@video-transcriber-ai
```

### OpenClaw / ClawHub

从 ClawHub 安装 [Video Transcriber AI Skills](https://clawhub.ai/plugins/videotranscriber-skills)：

```bash
openclaw plugins install clawhub:videotranscriber-skills@latest
```

使用 0.5.0 及以上版本时，发送 **“帮我连接 Video Transcriber AI”**。已有可用连接会直接复用，首次连接可由支持原生 OAuth 的 OpenClaw 引导浏览器授权。0.4.2 使用 API Key 接入。[OpenClaw 接入指南](skills/setup-videotranscriber/references/openclaw.md) · [打包与发布](docs/CLAWHUB.md)

### WorkBuddy 和其他本地客户端

WorkBuddy 通过 **技能 → 添加技能 → 上传技能** 导入三个独立 Skill ZIP。单独提供的 Token 连接器使用私密 API Key 表单。[WorkBuddy 安装与打包](docs/WORKBUDDY.md)

Cursor、Windsurf、Gemini CLI、GitHub Copilot CLI、VS Code、Cline 和 Roo Code 使用当前客户端支持的 Skill 安装入口。接入 Skill 会按客户端实际支持的能力引导原生授权。如果客户端缺少原生 OAuth，或你选择使用 API Key，可通过客户端私密表单或[本地 Key 配置助手](skills/setup-videotranscriber/references/local-setup.md)输入。[各客户端接入指南](skills/setup-videotranscriber/references/clients.md)

### ChatGPT 网页

如果账号和工作区允许创建自定义 MCP 连接，在网页的自定义 MCP 服务或应用设置中填写 `https://videotranscriber.ai/mcp`，选择 OAuth，完成授权和工具扫描。网页使用工作区自己的连接设置。本地客户端安装 GitHub Skills 的方式见上文。[OpenAI 接入说明和权限要求](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

## 直接用自然语言

```text
帮我连接 Video Transcriber AI，并检查连接状态。
```

```text
帮我转写这个视频，并整理成中文学习笔记：https://www.youtube.com/watch?v=e8WaTlzuid0
```

第二个示例使用官方产品视频，会创建真实转写任务并消耗 API 额度，不属于连接自检。

```text
继续查看刚才的转写。
```

```text
总结这份字幕，并提取待办事项。
```

无需记住 Skill 名称，也无需手动在转写、分析两个 Skill 之间传递文本。继续查询时会使用原任务，不重新创建。

## 免登录体验字幕分析

粘贴下面这段虚构字幕，告诉 AI“总结这份字幕”：

```srt
1
00:00:00,000 --> 00:00:04,000
今天我们比较了两种新手引导页面。

2
00:00:04,000 --> 00:00:09,000
我们选定更简洁的页面。小美将在周五前准备初稿。
```

这会直接分析已有字幕，不调用转写服务。仓库还提供[官方产品视频字幕](examples/transcript-insights/official-video-subtitles.srt)和[分析示例](examples/transcript-insights/official-video-expected-output.md)。

## 包含哪些 Skill

| Skill | 用途 |
| --- | --- |
| `setup-videotranscriber` | 引导当前客户端连接或升级，在不扣配额的情况下验证工具列表，并协助恢复连接。 |
| `transcribe-media` | 转写公开链接、获取 SRT/VTT、继续查询任务，并把文本交给分析。 |
| `transcript-insights` | 根据要求生成摘要、洞察、待办、开放问题、翻译、章节、决策、学习笔记和思维导图。 |

未指定分析类型时，默认返回摘要、关键洞察、待办事项和开放问题。输出语言跟随用户，并保留原文依据。

## 支持范围

- 转写支持服务可处理的公开 HTTP/HTTPS 媒体链接和已有任务 ID。MCP 工具不负责上传本地或私有音视频。
- 文本分析支持直接粘贴内容，或客户端可读取的 TXT、Markdown、SRT、VTT、可识别的转录 JSON。
- 默认基础模型；高级模型、API 章节和翻译仅按需求启用。整理中文学习笔记不会自动开启额外收费的 API 功能。
- 失败任务不会自动重建；缺失的人名、负责人、日期、时间戳不会被猜测补齐。

## 连接帮助

服务地址为 `https://videotranscriber.ai/mcp`，使用远程 Streamable HTTP。想升级时，说 **“把我现有的 Video Transcriber AI API Key 连接改成 OAuth”**。接入 Skill 会引导你在当前客户端切换，原 API Key 继续有效。如果取消或授权失败，由你选择重试或恢复 Key。

保存设置后，连接状态为“已配置”。认证后成功取得工具列表（`tools/list`）才算“已验证”。自检不消耗 API Quota，也不校验余额。[连接与恢复指南](skills/setup-videotranscriber/references/clients.md)

终端安装、手动复制和显式调用方式见[高级安装说明](docs/INSTALLATION.md)。开发资料：[架构](docs/ARCHITECTURE.md)、[贡献指南](CONTRIBUTING.md)、[路线图](ROADMAP.md)、[更新记录](RELEASE_NOTES.md)。

## 隐私与许可证

转写会将用户提供的媒体链接和所选参数发送到 Video Transcriber AI。字幕和文本分析在宿主 Agent 环境中完成，数据处理还受客户端配置及政策影响。不要提交私人字幕、凭证或签名下载链接。查看[产品隐私政策](https://videotranscriber.ai/privacy)。

本项目采用 [MIT License](LICENSE)。
