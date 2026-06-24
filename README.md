# Claude Code 高手配置包 — 发货仓库

本仓库用于分发 **Claude Code 高手配置包** 的发布版本。这套配置包帮你把 Claude Code 从"听话的工具"调成"主动的搭档"：内置实战行为规则、自动化 Hook 脚本，以及开箱即用的 Windows 配置。

## 下载

- 最新版本：[`Claude-Code高手配置包_v1.0.zip`](Claude-Code高手配置包_v1.0.zip)

点开该文件后，在文件页面右上角点击 **Download raw file** 即可下载。

## 压缩包内容（v1.0）

解压后得到 `claude-config-pack/` 目录：

| 文件 | 说明 |
| --- | --- |
| `CLAUDE.md` | 7 条实战行为规则模板（追求根因、并行推进、完成带证据、改前先读上下文……） |
| `settings-windows.json` | Windows 版 `settings.json` 模板（Git Bash 兼容，含官方 / DeepSeek 两套 API 切换方案） |
| `INSTALL.md` | 5 分钟安装说明 |
| `hooks/` | 8 个自动化 Hook 脚本：危险操作拦截、防止假装完成、连续编辑检测、会话快照保存与恢复、压缩前存摘要、多 Agent 队列检查等 |

## 安装

详细步骤见压缩包内的 `INSTALL.md`，简要流程：

1. 把 `hooks/` 复制到 `~/.claude/hooks/`；
2. 把 `settings-windows.json` 重命名为 `settings.json`，复制到 `~/.claude/`；
3. 把 `CLAUDE.md` 放到项目根目录，或 `~/.claude/CLAUDE.md` 全局生效；
4. 填入你的 API Key，重启 Claude Code 生效。

全程约 5 分钟，不需要编程基础。

## 适合谁

- 每天用 Claude Code 写代码的开发者
- 想让 AI 更靠谱、少犯低级错误的人
- Windows 用户（踩过路径坑的都懂）

## 版本

- **v1.0** — 首个发布版本。
