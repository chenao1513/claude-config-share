# Claude Code 配置共享包

学术论文写作全流程的 Claude Code skill 集合 + 全局配置。

## 包含内容

- **17 个自定义 Skill**（`skills/`）— 覆盖论文写作、审稿、校对、图表、文献研究、工程规范
- **CLAUDE.md** — 全局行为配置（语言风格、自主执行、文件布局、教训库）

## 一键安装

```bash
# 1. 克隆仓库
git clone <本仓库地址> /tmp/claude-config
cd /tmp/claude-config

# 2. 安装 skills
cp -r skills/* ~/.claude/skills/

# 3. 安装全局配置
cp CLAUDE.md ~/.claude/CLAUDE.md

# 4. 重启 Claude Code
```

> ⚠️ **不要复制 settings.json** — API key 等敏感信息各人不同，settings.json 不在本仓库中。

## 更新

```bash
cd <你克隆的位置>
git pull
cp -r skills/* ~/.claude/skills/
cp CLAUDE.md ~/.claude/CLAUDE.md
```

## Skill 清单

| Skill | 触发词示例 |
|-------|-----------|
| academic-paper-pro | "写论文"、"投稿" |
| 论文修改 | "修改论文"、"对照数据修改" |
| academic-paper-reviewer | "审稿"、"同行评审" |
| proofread | "校对"、"投稿前检查" |
| figura | "论文图表"、"出图" |
| plot-cn | "中文图"、"中文论文图" |
| nature-figure | "Nature图"、"英文期刊图" |
| docx-template-translator | "排版"、"转Word" |
| deep-researcher | "文献综述"、"查文献" |
| autonomous-agent | "自主完成"、"不停下" |
| matt-pocock-engineering | "测试"、"调试"、"重构" |
| consolidate-memory | "整理记忆" |
| strategic-compact | 长会话自动建议 |
| lessons-learned | 教训库（自动参考） |
| schedule | "定时"、"提醒我" |
| skill-creator | "创建skill" |
| workspace-navigator | "文件在哪" |

## 前置依赖

- Claude Code（[安装文档](https://docs.claude.cool/docs/claude-code/overview)）
- Python 3.12+（figura / plot-cn / nature-figure 出图需要）
- 中文字体：Microsoft YaHei（plot-cn 需要）

## CLAUDE.md 中需要修改的部分

对方拿到 CLAUDE.md 后，建议修改这几行：

```
Python 执行通道 → 改成你自己的 Python 路径
文件布局 → 改成你自己的目录习惯
npm 全局路径 → 改成你自己的
Clash 代理 → 删掉或改成你自己的
```

其余论文流程规范、语言风格、自主执行模式等可直接沿用。
