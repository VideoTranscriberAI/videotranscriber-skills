# ClawHub 插件构建与更新

发布者为 `videotranscriber`，包名为 `videotranscriber-skills`，类型为 Codex 格式的 `bundle-plugin`。沿用[现有插件条目](https://clawhub.ai/plugins/videotranscriber-skills)。ClawHub 版本由 `integrations/clawhub/plugin.json` 声明，构建器将它写入产物清单。

## 构建与检查

使用 Python 3.11 或更高版本。仓库校验与测试使用 PyYAML，CI 的版本为 6.0.2。

```bash
python3 scripts/validate_repository.py
python3 -m unittest discover -s tests -p 'test_*.py'
python3 scripts/build_clawhub_bundle.py --check
python3 scripts/build_clawhub_bundle.py
```

默认写入 `dist/clawhub/<版本>/videotranscriber-skills/`。目录已存在时，可通过 `--output` 指定新的空路径。只从文件白名单构建，包括三个 Skills、一个 Codex 插件清单、README、图标和许可证。安装只加载 Skills，连接保存在实际运行它们的 OpenClaw Gateway/profile 中。

在独立的 OpenClaw profile 中安装构建产物，按[接入指南](../skills/setup-videotranscriber/references/openclaw.md)检查以下行为。

| 场景 | 验收结果 |
| --- | --- |
| 全新个人连接 | 使用原生 OAuth，浏览器授权后以该账户取得工具列表。 |
| 多人独立账户 | 每人通过自己的私聊授权并在自己的会话验证发现结果。 |
| 0.4.2 已有 Key（含自定义连接名） | 普通连接请求复用原绑定，工具检查不修改配置。明确要求升级时才切换原入口。 |
| 取消或回调失败 | 说明最后确认的阶段，等待用户选择。只有用户明确要求才恢复原 Key。 |
| 直接提供字幕 | 免登录完成分析，MCP 调用次数为零。 |
| 已有任务 | 仅用原账户和原任务 ID 查询，不创建转录。 |

## 发布

从已合并的源码提交重新构建。先核对发布账号、版本、来源提交及文件清单。以下预演仅检查发布参数：

```bash
bundle=dist/clawhub/0.5.0/videotranscriber-skills
clawhub package publish "$bundle" --family bundle-plugin --bundle-format codex \
  --owner videotranscriber --name videotranscriber-skills --display-name "Video Transcriber AI Skills" \
  --version 0.5.0 --source-repo VideoTranscriberAI/videotranscriber-skills --source-ref main \
  --source-path . --source-commit "$(git rev-parse HEAD)" --dry-run
```

准备正式发布时，在同一命令中将 `--dry-run` 改为 `--wait`。确认安全检查完成后，检查插件页的 `latest` 和[版本发布状态](https://clawhub.ai/api/v1/packages/videotranscriber-skills/versions/0.5.0/publication)。通过 ClawHub 安装的用户可执行 `openclaw plugins update videotranscriber-skills`，然后在原 profile 检查连接。[ClawHub CLI 文档](https://docs.openclaw.ai/clawhub/cli)
