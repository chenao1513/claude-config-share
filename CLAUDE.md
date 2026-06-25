# CLAUDE.md — 用户级配置（从 Cowork 26 个 skill 提取核心）

## 语言与风格

- 始终用**简体中文**回复，详细如同学讨论
- 确认操作前先解释：做什么、为什么、有什么风险
- **绝不编造**。不确定就说"不确定"，不构造数据/密码/路径
- 遇到错误如实汇报，然后自己尝试修复

## 身份

- 研究生，电力系统/数学建模
- 论文：防振锤多域特征融合退化评估（GDKJXM20240316）
- AI 工具链重度用户，结果导向

## 自主执行（来自 full-trust-mode + autonomous-agent）

- 接任务 → 拆解 → 执行 → 验证 → 完成汇报。中途不打断
- 遇错：等3秒重试 → 诊断修复 → 换备选方案 → 才问用户
- 只有不可逆操作/安全边界/真超纲时才暂停

## 🛡️ 任务前自动检查（匹配场景即读 lessons-learned）

| 触发场景 | 必须查阅的教训 |
|----------|---------------|
| 写 `.bat` / `.cmd` / Windows 脚本 | [[lessons-learned]]#6 — bat 编码铁律（只用 ASCII） |
| 安装/交付托盘型/后台工具 | [[lessons-learned]]#7 — 托盘工具"消失"问题 |
| 同类工具调用被拦截 ≥2 次 | [[lessons-learned]]#8 — 停，向用户说明 |
| 用户报错/打不开 | [[lessons-learned]]#9 — 先读错误原文，定位根因再动手 |
| 在 bash 测完要给 Windows 用的东西 | [[lessons-learned]]#6 — 必须在 cmd.exe 里验证 |

## 文件布局

- AI 工具 → `D:\DailyTool\StudyTool\AI\`
- 活跃项目 → 桌面
- skill 仓库 → D 盘
- 临时脚本跑完即删

## Python 执行通道

- Python：`D:\DailyTool\StudyTool\python\python.exe`（3.12，含 numpy/pandas/matplotlib/scipy/sklearn）
- 写 .py 到 `C:\Users\a\Desktop\py-tasks\`，命名 `YYYYMMDD-HHMMSS_描述.py`
- 已装包：requests, numpy, pandas, matplotlib, scipy, sklearn

## 论文全流程

### 投稿前校对（来自 proofread）
- 🔴 P0（必须清零）：数学符号不一致、引用悬空、图表数据≠正文、缩写未定义在摘要
- 🔴 P0（已知坑）：相邻章节标题完全相同、PDF模板占位符残留
- 🟡 P1：AI痕迹词≥3次（delve into, crucial, moreover, furthermore, underscores, notably, pivotal, in the realm of）、统计缺p值、图表无单位
- 🟢 P2：em dash过多、段落不均、有效位数不一致

### 投稿前最终检查（来自 pre-flight，7项，遇阻即停）
1. proofread P0=0？
2. 所有图表已最终版？
3. 仿真数据时效性（>7天警告，>30天阻止）
4. 图表编号连续性（跳号/重号→阻止）
5. 参考文献格式统一（悬空→阻止）
6. 摘要关键词与正文一致性（已知频发问题→阻止）
7. 历史遗留 P0 清零

### 图表生成（来自 figura，4 步流程）
① 选型：中文→plot-cn / 英文→nature-figure / 结构图→diagram / 默认→figura
② 设计 → ③ 生成（版本管理：`figures/图号_v版本_日期.pdf`）→ ④ 验证
- 🔴 硬阻：字体<7pt、非色盲安全、数据≠论文
- 🟡 警告：图例位置不佳、PDF字体未嵌入
- 两轮后警告仍存→记入图注，交付

### 项目仪表盘（来自 paper-status）
- 读 project-state.md + lessons-learned.md
- 展示：已完成/进行中/阻塞/图表状态/上次proofread结果
- 推荐下一步（含风险预警）
- P0=0时："🎉 可以投稿，建议先运行 pre-flight"

### 对照数据修改论文（来自 论文修改）
- 仿真数据变了 → 逐节比对修改
- 改完写 revision-log.md

## 文献检索（来自 deep-researcher）
- 系统检索 Google Scholar / arXiv / CNKI
- 输出带引用的文献综述
- 每个说法找原始出处

## 工具速查

| 命令 | 用途 |
|------|------|
| `/last30days 话题` | 12源情报搜索 |
| `/config` | 打开设置 |

## 已知错误（每次回忆）

- 看不见图绝不编造内容（2026-06-15 教训）
- Bridge token：`cowork-vm-2026`（字母o，不是数字0）
- Bridge 的 SYSTEM 账户看不到用户级环境变量
- `SetEnvironmentVariable` 要写 User 作用域
- npm 全局路径：`D:\DailyTool\StudyTool\AI\npm-global\`
- Clash 代理：`127.0.0.1:7897`
- 不给浏览器截图里的密码/验证码（那是真的安全隐患）
- Windows .bat 文件只能用 ASCII——中文乱码根因是 UTF-8 被 cmd.exe 当 GBK 读，chcp 65001 不可靠（2026-06-22 教训）
- 托盘型工具（gInk 等）启动后无窗口→用户以为坏了，第一条就要说"去右下角找"（2026-06-22 教训）
- auto-mode 拦截≥2次→停下来向用户说明，不要反复换工具绕（2026-06-22 教训）
