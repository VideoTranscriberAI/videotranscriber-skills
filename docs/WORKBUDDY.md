# WorkBuddy 接入与打包

本仓库提供三个标准 Skill 和一个使用 API Key 的 MCP 连接器适配层。转写消耗用户 API 账户的 API Quota。

## 用户安装

1. 获取由本仓库源码打包的 `setup-videotranscriber.zip`、`transcribe-media.zip`、`transcript-insights.zip`。打包命令见下文；这里不声明存在已发布的下载附件。
2. 在 WorkBuddy 的 **技能 → 添加技能 → 上传技能** 中逐个导入。Skill 包与连接器提交包用途不同，不能把连接器 ZIP 当成单个 Skill 上传。
3. 说“帮我连接 Video Transcriber AI”。先复用当前客户端可用的连接。如果当前入口支持该服务的原生 OAuth，首次连接在浏览器中登录并同意授权。随后在同一连接刷新工具列表。
4. 如果该入口缺少原生 OAuth，或用户指定使用 Key，使用连接器私密表单或本地配置助手（`--client workbuddy`）。配套 `call_mcp.py` 只适用于助手可读取已保存 Key 的连接。连接检查只执行认证后的工具发现。

若已经安装通过平台审核的 Token 连接器，在连接器的密码输入框粘贴 API Key 即可，由表单注入请求头。不要假设当前市场中已经存在该条目。当前仓库包含适配配置和打包测试，目标 WorkBuddy 版本的安装、凭证保存和工具发现仍需实机验收。

安装行为依据 [WorkBuddy 技能上传说明](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)。界面名称可能随版本调整。

## 为用户生成 Skill 上传包

在仓库根目录运行，脚本需要 Python 3.10 或更新版本，只使用标准库：

```bash
python3 scripts/build_workbuddy_connector.py --skill setup-videotranscriber
python3 scripts/build_workbuddy_connector.py --skill transcribe-media
python3 scripts/build_workbuddy_connector.py --skill transcript-insights
```

输出位于 `dist/`。每个 Skill ZIP 根目录都包含 `SKILL.md` 及该 Skill 的引用和资源。默认不覆盖已有包；更新时通过 `--output` 选择新文件名。三个包都从 `skills/` 中读取，不维护平台专属副本。发布附件需按项目发布流程单独执行。

## 为平台审核生成连接器包

```bash
python3 scripts/build_workbuddy_connector.py
```

默认生成 `dist/videotranscriber-workbuddy.zip`，包含：

```text
connector-meta.json
mcp.json
token-schema.json
icon.png
skills/
  setup-videotranscriber/
  transcribe-media/
  transcript-insights/
```

适配配置位于 `integrations/workbuddy/`。`auth_mode: token` 声明本地凭证表单，`VS_API_KEY` 对应 `Authorization` 中的占位变量。包含双语示例，因此最低版本为 WorkBuddy 4.24.0。源码和 ZIP 中都不包含真实 Key。

按照 [WorkBuddy 连接器规范](https://open.workbuddy.cn/docs/connector)提交平台审核；本次代码修改不提交审核或上架。平台审核通过并完成实机验收后，才能向用户提供对应市场安装入口。

## 验证

```bash
python3 -m unittest discover -s tests -p 'test_*.py'
```

覆盖归档内的共享 Skill 内容、入口与引用、凭证表单和请求头变量匹配、现有输出文件保护。实机还需检查安装、Key 输入与更新、重启后连接、无 Key 的文本分析，以及网络或鉴权失败时的恢复步骤。
