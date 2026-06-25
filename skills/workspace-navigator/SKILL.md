---
name: workspace-navigator
description: |
  用户文件系统布局导航：AI工具位置、Python路径、项目目录、关键脚本。用于定位工具和文件。
  触发词："文件在哪"、"工具路径"、"项目目录"、"安装位置"、"workspace"、"文件布局"。
  NOT for: 搜索文件内容（用 Grep）、搜索文件名（用 Glob）。
---

# Workspace Navigator — 文件布局导航

## 用户系统布局

```
D:\DailyTool\StudyTool\AI\              ← AI 工具集合
D:\DailyTool\StudyTool\pycharm\         ← PyCharm 项目
D:\DailyTool\StudyTool\python\          ← Python 3.12 安装
C:\Users\a\Desktop\                     ← 活跃项目
C:\Users\a\.claude\                     ← Claude Code 配置和数据
C:\Users\a\.claude\skills\             ← 用户自定义 skill
C:\Users\a\.claude\projects\           ← 项目级配置和 memory
D:\GameApp\                             ← 游戏
```

## 关键路径

### Python 环境
- Python 可执行文件：`D:\DailyTool\StudyTool\python\python.exe`（3.12）
- 已装包：numpy, pandas, matplotlib, scipy, scikit-learn, requests
- 临时脚本：放 `C:\Users\a\Desktop\py-tasks\`，命名 `YYYYMMDD-HHMMSS_描述.py`

### AI 工具
- Claude Code 配置：`C:\Users\a\.claude\settings.json`
- CLAUDE.md（全局）：`C:\Users\a\.claude\CLAUDE.md`
- 自定义 skill：`C:\Users\a\.claude\skills\`
- 用户级配置：`C:\Users\a\.claude\CLAUDE.md`
- Skill 原始备份：`C:\Users\a\Desktop\所有的skill\`

### 网络
- 代理：`127.0.0.1:7897`（Clash）

### 其他工具
- Node.js：`C:\Program Files\nodejs\`
- npm 全局路径：`D:\DailyTool\StudyTool\AI\npm-global\`
- Git Bash：通过 Bash 工具调用

## 安装规则（🔴 铁律）

### 工具放对位置

| 类型 | 安装方式 | 位置 | 例子 |
|------|----------|------|------|
| 自己写的脚本 | 手动创建 | `D:\DailyTool\StudyTool\AI\<工具名>\` | `AI/vision-bridge/vision_server.py` |
| Python 包（有 C 扩展） | `pip install` | site-packages（系统管理） | `mcp`, `pywin32` |
| Python 包（纯 Python） | `pip install --target` ⚠️ 慎用 | 仅限单文件无依赖 | 几乎不用 |
| Node 工具 | `npm install -g` | `D:\DailyTool\StudyTool\AI\npm-global\` | `claude-code` |
| MCP Server 配置 | `.mcp.json` 文件 | 项目根目录 or `~/.mcp.json` | `mcp-vision` |

### ⛔ 禁止操作

- **禁止 `pip install --target` 装含 .pyd / C 扩展 / 多层依赖的包** — 依赖链必定断裂
- **禁止在 `AI/` 根目录放散文件** — 每个工具必须有自己的文件夹
- **禁止不测试就写配置** — 必须本地 python 验证通过后再写 .mcp.json
- 活跃项目 → `C:\Users\a\Desktop\`
- 临时脚本 → `C:\Users\a\Desktop\py-tasks\`（用完即删）
