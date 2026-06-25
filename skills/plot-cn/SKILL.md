---
name: plot-cn
description: |
  中文学术论文图表精确模板。Microsoft YaHei 字体 9pt，语义调色板 COLORS，SVG+PNG 双输出。学习自电工杯一等奖代码。
  触发词："中文图"、"中文论文图"、"中文字体图"、"期刊图（中文）"、"南方电网技术图"、"画中文图表"。
  NOT for: 英文论文图（用 nature-figure）、流程图（用 figura 的 patches 模式）、全流程管理（用 figura 的 4 步管线）。
---

# Plot-CN — 中文学术论文图表精确模板

适用于中文核心期刊（南方电网技术等）的数据图。以下模板来自经过验证的论文代码，逐文件通用。

## 环境说明

- **Python**：`D:\DailyTool\StudyTool\python\python.exe`，Bash 直接运行 Python 脚本
- **字体**：需 Windows 已安装 Microsoft YaHei（默认已装）
- **输出**：PNG + SVG 双输出
- **写脚本**：Write 工具写 .py 到工作目录，Bash 执行

## 必选模板（每张图前 45 行完全相同）

```python
import matplotlib; matplotlib.use('Agg')
import matplotlib.pyplot as plt
import matplotlib as mpl
import numpy as np, os

COLORS = {
    "blue": "#2563EB", "green": "#16A34A", "red": "#DC2626",
    "purple": "#9333EA", "orange": "#EA580C", "teal": "#0D9488",
    "gray": "#6B7280", "dark": "#111827", "light_bg": "#F3F4F6",
    "yellow_bg": "#FEF9C3", "green_bg": "#DCFCE7",
}

mpl.rcParams.update({
    "font.family": "Microsoft YaHei",
    "font.size": 9,
    "axes.unicode_minus": False,
    "figure.dpi": 150,
    "savefig.dpi": 300,
    "savefig.bbox": "tight",
    "axes.spines.top": False,
    "axes.spines.right": False,
    "axes.linewidth": 0.8,
    "xtick.direction": "out",
    "ytick.direction": "out",
})

def save(fig, png_path, svg_path):
    fig.savefig(png_path, dpi=300, facecolor='white')
    fig.savefig(svg_path, format='svg', facecolor='white')
    plt.close(fig)
```

## 尺寸对照

| 图类型 | figsize |
|--------|---------|
| 架构图 | (12, 8) |
| 热力图(3列) | (14, 4.5) |
| 极坐标(2列) | (10, 5) |
| 热力图(单) | (7, 5.5) |
| 流程图 | (9, 7) |
| 折线图(单) | (8, 4.5) |
| 双面板 | (13, 5) |
| 时间序列 | (14, 5) |

## 关键规则

1. **色板**：必须用 `COLORS["blue"]` 等语义名，禁止裸 hex
2. **居中**：bar 文字用 `bar.get_x() + bar.get_width() / 2.0`
3. **标注**：`textcoords="offset points"` + `xytext=(0, 10)`
4. **网格**：`ax.grid(True, alpha=0.3)` 不做额外样式
5. **脊柱**：仅去 top+right，left/bottom 保留默认
6. **图例**：`frameon=False`, `fontsize=8-10`
7. **标题**：`fontsize=12, fontweight='bold', pad=12`
8. **双输出**：每张图必须出 PNG+SVG
