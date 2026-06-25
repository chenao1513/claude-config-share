---
name: nature-figure
description: |
  Nature 期刊级科学图表：matplotlib 多面板图，Nature 标准配色/字体/SVG 输出。GridSpec 多面板布局，热力图/ECDF/散点图等。
  触发词："Nature图"、"英文期刊图"、"科学图表"、"scientific figure"、"nature style"、"多面板图"、"ECDF图"、"热力图"。
  NOT for: 中文期刊图（用 plot-cn）、流程图（用 figura 的 patches 模式）、全流程管理（用 figura 的 4 步管线）。
---

# Nature Figure — Nature 期刊级科学图表

Nature 期刊审美的数据图，使用 matplotlib 制作多面板图表。

## 环境说明

- **Python**：`D:\DailyTool\StudyTool\python\python.exe`，Bash 直接运行
- **输出**：SVG（矢量可编辑）+ PDF + PNG（300 DPI）
- **写脚本**：Write 工具写 .py，Bash 执行

## 核心原则

- 每张图服务于一个核心结论（claim），不是孤立的漂亮图
- 先确定"图的结论 → 证据链 → 面板规划"，再写代码
- 默认 Python 后端（matplotlib/seaborn）

## 设计规范

- 字体：Arial/DejaVu Sans, 8pt（标签）~10pt（标题）
- 配色：低饱和度 NMI pastel 系列，绿色=增益，红色=下降
- 白底，无顶框右框（spines top/right off）
- 输出 SVG 矢量（可编辑文字），300dpi PNG bitmaps

## 常用面板类型

- ECDF 对比图
- 分组柱状图/堆叠柱状图
- 折线图（多系列，误差带）
- 热力图（annot=True 标注数值）
- 极坐标玫瑰图（von Mises 分布）
- 散点图/气泡图
- GridSpec 多面板布局（如 a/b/c 子图）

## 导出格式

```python
plt.savefig('figure.svg', format='svg', dpi=300, bbox_inches='tight')
plt.savefig('figure.pdf', format='pdf', bbox_inches='tight')
plt.savefig('figure.png', dpi=300, bbox_inches='tight')
```
