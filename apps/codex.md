# Codex 装配方案

Superpowers 使用 Codex 原生插件系统；安装、升级和当前来源统一见
[开源插件清单](../open-source.md#superpowers)。本仓只同步常驻准则和自定义技能。

| 本仓来源 | 落地位置 | 机制 |
|---|---|---|
| `memories/agent-principles.md` | `~/.codex/AGENTS.md` | 替换 `agent-dotfiles` 标记块，保留块外内容 |
| `skills/architectural-coherence/` | `~/.codex/skills/architectural-coherence/` | 同步技能目录 |

```bash
./scripts/sync.sh --app codex --dry-run
./scripts/sync.sh --app codex
```

[`config/codex-config.toml`](../config/codex-config.toml) 是基础配置模板，`sync.sh` 不会自动应用。
按需将模板中的字段合并到 `~/.codex/config.toml`，保留本机的模型和插件配置。
要在鼠标选中后自动复制，在 `[tui]` 下添加或更新 `copy_on_select = "always"`，然后重启 Codex。
若已有 `[tui]`，请直接修改该表，避免重复声明。

`Ctrl+x` 和 `Ctrl+w` 都可作为快捷键前缀。先按前缀，松开后按 `a` 打开会话中心，按 `c` 返回主会话。
请一起合并 `[tui.keymap.global]` 和 `[tui.keymap.editor]`，让 `Ctrl+w` 用作前缀。向后删除一个单词可用 `Alt+Backspace`。

同步后核对托管块与源文件一致，再在新会话中确认准则和插件已加载。
当前会话的上下文不会因磁盘文件更新而自动替换。
