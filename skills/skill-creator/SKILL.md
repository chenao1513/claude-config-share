---
name: skill-creator
description: |
  为 Claude Code 环境创建、优化和评测 Skill。写 SKILL.md → 测试触发 → 评估效果 → 迭代改进。
  触发词："创建skill"、"写skill"、"新建技能"、"把这个流程变成skill"、"优化skill"、"改skill描述"。
  NOT for: 搜索社区 skill（用内置 plugin marketplace）、安装 plugin。
---

# Skill Creator — Claude Code Skill 创建与优化

## Claude Code Skill 格式

每个 skill 是一个目录，内含一个 `SKILL.md`：

```
skill-name/
└── SKILL.md
    ├── YAML frontmatter (name, description)
    │   name: "skill-name"
    │   description: "详细描述，含触发词和互斥关系。第三人称。"
    └── Markdown body (核心指令)
```

### 可选附加资源
```
skill-name/
├── SKILL.md
├── scripts/       ← 可执行脚本
├── references/    ← 按需加载的参考文档
└── assets/        ← 模板、图标、字体等
```

## 核心流程

1. **捕获意图** — Skill 要做什么？何时触发？何时不触发？
2. **访谈研究** — 边界条件、I/O 格式、依赖
3. **写 SKILL.md** — Name + 强力的 description + 核心指令
4. **测试** — 2-3 个真实提示，测试触发和输出
5. **评估** — 定性检查 + 定量评分
6. **迭代** — 基于反馈改进

## Description 规则

- **第三人称**："This skill should be used when..."
- **强力描述**抵制欠触发（pushy descriptions combat under-triggering）
- **明确互斥**：包含 "NOT for:" 避免与其他 skill 重叠
- **列出触发词**：具体的触发短语用引号括起
- **控制在 ~100 词**：description 是三级加载的第一层（Metadata），必须精简

## 三层渐进加载

| 层级 | 何时加载 | 内容 | 预算 |
|------|---------|------|------|
| Metadata | 始终 | name + description | ~100 words |
| SKILL.md Body | 触发时 | 核心指令 | <500 行 |
| References/ | 按需 | 文档、脚本、资源 | 无限制 |

## 写作原则

- 解释 WHY，不只是 WHAT — 避免全大写 MUST
- **泛化** — 不过拟合到测试用例
- 提取重复模式到 scripts/
- SKILL.md 保持在 500 行以内
- 适配当前环境：VS Code Claude Code 扩展，Windows 11 原生

## Description 优化法

1. 生成 20 个触发评估查询（10 个应该触发 + 10 个不应该触发）
2. 60/40 训练/测试分割
3. 最多 5 轮优化迭代
4. 按测试集得分选最佳 description

## 与内置 skill 的关系

- Claude Code 有内置 skill（如 deep-research, code-review, loop 等）
- 创建的 skill 放在 `C:\Users\a\.claude\skills\<name>\SKILL.md`
- 不要创建与内置 skill 完全重复的 skill
- 互补关系优于替代关系

---

## ⚠️ 安装/配置反模式（来自 2026-06-16 血泪教训）

> 参见 [[lessons-learned]] 教训 #1

### 🔴 pip install --target 是定时炸弹

```bash
# ❌ 死路：pip install xxx --target "AI/xxx" 
# 结果：依赖链断裂、.pyd 编译模块丢失、多层传递依赖消失
# 最终：2 小时 → 放弃 → 自己写

# ✅ 正确：
# 系统级依赖 → pip install 正常装到 site-packages
# 自己的脚本 → 放 AI/xxx/
```

### 🔴 不测就配

```
不是: 写代码 → 写配置 → 重启 → 报错 → 改 → 重启 → ...
而是: 写代码 → 本地 python 测试通过 → 写配置 → 一次上线
```

### 🔴 修两次 → 换方案

```
L1: 修一次
L2: 再修一次
⚠️ 两次不行 → 不是修得不够，是方案有问题 → L3 换方案
绝对不修第三次！
```

### 🔴 配完就让用户重启

每次重启都可能断流，成本巨大。**必须本地验证通过后才让用户上线。**

### 🔴 API 名称硬猜

永远先调 list/query 端点确认可用资源，不为省一个 API 调用而猜。

### 安装决策树

```
要装什么？
├── 自己的 Python 脚本 → AI/工具名/script.py → python 直接跑
├── PyPI 包（纯 Python）→ pip install --target 也许可以（但最好不）
├── PyPI 包（含 .pyd/C扩展）→ 必须 pip install 到 site-packages
├── MCP Server → python 脚本 or npx，配 .mcp.json
└── Node 工具 → npm install -g 到 npm-global/
```
