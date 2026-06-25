---
name: figura
description: |
  论文图表4步验证管线：SELECT选图类型 → DESIGN排版规划 → GENERATE真实工具出图 → VERIFY自动检查。用matplotlib/python-docx出图。
  触发词："论文图表"、"期刊图"、"出图"、"画论文图"、"figure for paper"、"学术图表"、"publication figure"。
  NOT for: 画流程图用matplotlib patches（不依赖PPT）、非论文用图（直接用matplotlib即可）。
---

# Figura — 论文图表 4 步验证管线

创建期刊级论文图表。4 步管线不可跳过。

## 环境说明

- **Python**：`D:\DailyTool\StudyTool\python\python.exe`（matplotlib + numpy + scipy），Bash 直接执行
- **文档**：python-docx 生成三线表
- **配色/样式脚本**：参考原 `D:\DailyTool\StudyTool\AI\figura\scripts\`（如有）
- **中文图表**：调用 plot-cn skill（Microsoft YaHei 字体模板）
- **英文图表**：调用 nature-figure skill（Nature 期刊标准）
- **架构图/流程图**：用 matplotlib patches 直接画（原 Cowork 环境通过 PPT，现直接用代码）

## 4-Step Pipeline

```
① SELECT → ② DESIGN → ③ GENERATE → ④ VERIFY
   选图类型      排版规划      真实工具出图      自动检查
```

### ① SELECT — 数据→图表类型匹配（MANDATORY）

在写任何代码之前，先分析数据特征，选择最佳图表类型：

| 数据特征 | 推荐图表 |
|----------|----------|
| 时间序列（如168h负荷） | 折线图/面积图 |
| 分类对比（如目的地分布） | 分组柱状图 |
| 双样本分布对比（如仿真vs验证距离） | ECDF叠加图 |
| 矩阵数据（如转移概率、相关系数） | 热力图 |
| 循环/角度数据（如出发时刻） | 极坐标图/玫瑰图 |
| 系统架构/方法流程 | matplotlib patches 框图/流程图 |
| 表格数据（参数、结果汇总） | python-docx 三线表 |

**每次生成前必须输出**："数据类型是X，选择Y图，因为Z。版面规划：单栏/双栏，预计尺寸。"

### ② DESIGN — 排版细节规划（MANDATORY）

- **尺寸**：单栏 3.3×2.2in，双栏 6.8×2.6in
- **字体**：中文 Microsoft YaHei 9pt（调用 plot-cn），英文 Arial/DejaVu Sans 8-10pt（调用 nature-figure）
- **配色**：Okabe-Ito 色盲安全调色板，禁止 jet/rainbow
- **线条**：1.0-1.5pt，标记 4pt
- **脊柱**：上右去掉，网格 α=0.3
- **图例**：框内优先，无边框
- **输出**：PDF（矢量）+ PNG（300DPI 预览）+ SVG（可选）

### ③ GENERATE — 用真实工具出图

**架构图/流程图** → matplotlib patches 直接绘制（无需 PPT）
**数据图** → matplotlib + 对应模板（plot-cn/nature-figure）
**表格** → python-docx 三线表

### ④ VERIFY — 自动检查（MANDATORY，每次出图后执行）

- [ ] 字体是否可读（打印尺寸下 ≥7pt）
- [ ] 颜色是否色盲安全（非 jet/rainbow）
- [ ] 图例是否遮挡数据
- [ ] 坐标轴标签是否完整
- [ ] 中文是否正常显示（无豆腐块）
- [ ] 与论文正文数据是否一致
- 🔴 如任何一项不通过 → 修复 → 重新验证 → 最多 2 轮
- 🟡 2 轮后仍有警告 → 记入图注，交付

## 版本管理

图表文件命名：`figures/图号_v版本_日期.pdf`
