---
name: proofread
description: |
  系统化学术论文校对：结构完整性、语法风格（AI痕迹词）、数学符号一致性、图表规范（三线表/色盲安全）、统计报告（p值/效应量）、缩写术语。
  触发词："校对"、"proofread"、"投稿前检查"、"论文检查"、"查错"。
  NOT for: 内容修改（用 论文修改）、审稿（用 academic-paper-reviewer）、格式排版（用 docx-template-translator）。
---

# Academic Paper Proofreading — 6 项系统化校对

投稿前逐项检查论文，每项扫描全文，收集具体的行级发现。适用于任何格式（LaTeX、DOCX、Markdown、纯文本）。

## 环境说明

- **文件读取**：Read 工具直接读取论文文件
- **文本搜索**：Grep 精确定位关键词、符号、格式问题
- **图表检查**：可读取图片文件验证配色/字体
- **PDF 提取**：Bash `pdftotext` 或 Python `pdfplumber`

## 六项检查

### Check 1: 论文结构 🔴 P0

- 摘要：必须 Problem→Gap→Approach→Quantitative Results 四段式，顺序不可错
- 引言：Motivation→Related Work+Gap→Proposed Approach→Contribution List→(可选) Section Roadmap
- 贡献列表：具体、可证伪、编号/bullet、主动语态
- 章节路线图：提及所有主要章节，现在时，标准开头句
- **相邻章节标题完全相同 → 🔴 阻止**（已知频发问题）
- **PDF 模板占位符残留 → 🔴 阻止**

### Check 2: 语法与风格 🔴 P0 + 🟡 P1

**P0 — AI 痕迹词（≥3 次触发告警）：**
`delve into`, `crucial`, `moreover`, `furthermore`, `underscores`, `notably`, `pivotal`, `in the realm of`, `it is important to note`, `highlighting`

**P1 — 写作规范：**
- Em dash 每页 ≤2 个
- 避免 "In this section, we will discuss..." 类开头
- 段落长度 2-8 句，自然变化
- 同一概念始终用同一术语（不循环换词）
- 句子长度多样化

### Check 3: 数学符号 🔴 P0

- 每个符号首次使用时有定义
- 全文符号一致（同一符号 = 同一含义）
- 所有数值带单位
- 公式标点正确（公式是句子的一部分）
- 向量/矩阵/标量符号一致（粗体、斜体等）

### Check 4: 图表规范 🔴 P0 + 🟡 P1

- 每张图/表在正文中先引用再出现
- 图题在下，表题在上
- 标题含编号 + 描述文字
- 所有坐标轴标注含单位
- 配色色盲安全（推荐 Viridis / Okabe-Ito，禁止 jet/rainbow）
- **中文期刊三线表**：顶线粗、表头底线细、末行底线粗，无竖线
- 每张图不看正文也能理解（自包含图题）

### Check 5: 统计报告 🟡 P1

- 显著性水平报告（p 值、置信区间）
- 引用结果时注明统计检验名称
- 效应量报告，不只是 p 值
- 所有实验注明样本量
- "显著"一词仅在有统计证据时使用
- 所有图含误差棒/置信区间

### Check 6: 缩写与术语 🟢 P2

- 每个缩写在首次使用时定义
- 全文缩写使用一致
- 摘要中无未定义缩写
- 术语一致性：同一概念始终同名

## 输出格式

**报告模式（默认）**：
1. **Summary Scorecard** — 每项 PASS / FAIL / WARN
2. **Detailed Findings** — 带行号引用
3. **Prioritized Action Items** — ERROR → WARN → INFO

**交互模式**：逐项发现问题时立即报告，标记位置和修复建议。

## 质量门禁

- 🔴 P0 = 0（必须清零才能投稿）
- 🟡 P1 ≤ 3 项 / 或已记录为已知限制
- 🟢 P2 记录即可，不阻塞
