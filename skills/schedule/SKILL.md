---
name: schedule
description: |
  创建定时任务和一次性提醒。用于自动化周期性任务：每天检查、定时运行、到时提醒。
  触发词："每天"、"每小时"、"定时"、"提醒我"、"明天"、"schedule"、"cron"、"周期"。
  环境：使用 CronCreate（定时）/ CronDelete（取消）/ CronList（查看）。
---

# Schedule — 定时任务管理

创建和管理自动执行的定时任务。提炼当前会话的工作流程为可重复执行的定时指令。

## 环境说明

使用内置 CronCreate / CronDelete / CronList 工具（替代原 Cowork 的 scheduled-tasks MCP）。

## 创建新任务

### 1. 分析当前会话

回顾会话历史，识别用户执行或请求的核心任务，提炼为单一、可重复的目标。

### 2. 撰写提示（prompt）

提示必须完全自包含——后续运行不会有当前会话的上下文，绝不引用"上面的对话"、"刚才"等。

包含内容：
- 清晰的目标陈述（要完成什么）
- 具体执行步骤
- 相关文件路径、URL、仓库、工具名
- 预期输出或成功标准
- 用户表达过的约束和偏好

用第二人称祈使句写（"检查收件箱…"、"运行测试套件…"），简洁但完整到另一个会话能冷启动执行。

### 3. 选择调度

通过 CronCreate 的 `cron` 参数传标准 5 字段 cron 表达式（本地时间）：

| 需求 | cron | 类型 |
|------|------|------|
| 每天 9am | `0 9 * * *` | recurring |
| 每周一早 10am | `0 10 * * 1` | recurring |
| 每 5 分钟 | `*/5 * * * *` | recurring |
| 1 小时后提醒 | `* * * * *` + `recurring: false` | one-shot |
| 明天下午 2:30 | `30 14 <dom> <month> *` + `recurring: false` | one-shot |

**注意**：避免用 :00 和 :30 分钟标记（减少全局峰值）。用 `57 8 * * *` 而不是 `0 9 * * *`。

### 4. 持久化

- 默认 `durable: false`（会话级，重启消失）——用于一次性提醒
- 用户明确要"一直运行"时设 `durable: true`（写入 disk，跨会话存活）
- 定时任务 7 天后自动过期

## 修改已有任务

用 CronList 查看 → CronDelete 删除旧 → CronCreate 重新创建。

## 监控

用 CronList 查看所有活跃任务（含 durable 和 session-only）。
