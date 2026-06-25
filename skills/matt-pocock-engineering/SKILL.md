---
name: matt-pocock-engineering
description: |
  工程纪律：TDD红绿重构 → 结构化调试（复现→假设→检测→修复→回归）→ 架构审查（zoom-out）→ 需求追问（grill-me）。
  触发词："测试"、"test"、"调试"、"debug"、"架构"、"architecture"、"重构"、"refactor"、"代码审查"、"code review"、"需求"、"requirements"。
---

# Matt Pocock Engineering — 工程纪律

AI 辅助编码的工程规范。写代码≠写好代码。

## 环境说明

- **Python**：`D:\DailyTool\StudyTool\python\python.exe` + pytest
- **Bash**：直接运行测试和脚本
- **代码审查**：内置 code-review / simplify skill 可用

## 四项核心能力

| 能力 | 何时 | 做什么 |
|------|------|--------|
| **grill-me** | 写代码前 | 追问需求、边界条件、范围 |
| **TDD** | 写代码时 | Red→Green→Refactor，先测试再实现 |
| **diagnose** | 发现 bug | 复现→假设→检测→修复→回归 |
| **zoom-out** | 架构审查 | 深度模块分析，减少耦合 |

## TDD 流程

```
① RED: 先写失败的测试
② GREEN: 用最少代码让测试通过
③ REFACTOR: 在不改变行为的前提下优化代码
④ REPEAT
```

- Python 用 pytest：`Bash python -m pytest test_*.py -v`
- 每个公开函数至少一个测试
- 边界条件和错误路径必须有测试

## 结构化调试 (diagnose)

```
① REPRODUCE: 创建最小复现用例
② HYPOTHESIZE: 提出2-4个可能原因
③ INSTRUMENT: 加日志/断言定位
④ FIX: 最小修改修复
⑤ REGRESS: 跑全部测试确保不引入新问题
```

## 架构审查 (zoom-out)

- 模块依赖图：谁依赖谁？
- 接口纯度：输入→输出可预测吗？
- 耦合度：改一个模块需要改几个其他地方？
- 抽象层级：有没有越级调用？

## 需求追问 (grill-me)

写代码前逼问用户（也逼问自己）：
- 输入什么？输出什么？
- 边界在哪？空输入/超大输入/错误输入？
- 谁调用？多少 QPS？
- 需要持久化吗？什么格式？
- 有什么隐含假设？

## 核心规则

1. **只碰你要改的** — 不改不相干的代码（no drive-by refactors）
2. **50 行方案优先于 200 行抽象** — 简单 > 通用
3. **先想再写** — 明确假设再动键盘
4. **精准修改** — 原子化提交
