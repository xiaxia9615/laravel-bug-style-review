---
name: laravel-bug-style-review
description: [laravel] [code-review] [security] 审查 Laravel 13 代码中的运行时 Bug、安全漏洞与写法规范。当 CI 触发代码审查或用户要求检查 Laravel 代码时使用。
---

# Laravel 13 Bug 与写法审查

## 目标
对 Laravel 13 代码变更进行自动审查，重点检查运行时 Bug、安全漏洞和写法规范。不修改代码，只输出结构化、可门禁、低误报的审查报告。

## 审查流程

### 1. 获取变更范围
优先 git diff --merge-base origin/main HEAD。

### 2. 探测工具链
检查 pint、phpstan、larascan、composer 是否可用。

### 3. 运行可用的确定性检查
仅对可用工具执行命令，缺失的跳过。

### 4. 执行 LLM 语义审查
按 references/bug-checklist.md、references/style-checklist.md 逐项检查。

### 5. 输出结果
合并确定性和 LLM 审查结果，输出 Markdown 报告和 JSON。

### 6. 报告落盘与通知
按 CI / 本地 / 定时三种场景处理。

## 门禁模式

| 条件 | 模式 | critical | high | medium | low |
|:---|:---|:---|:---|:---|:---|
| 工具齐全 | strict | 阻断 | 阻断 | 警告 | 建议 |
| 工具缺失 | advisory | 警告 | 警告 | 警告 | 建议 |

## 约束
- 不修改代码
- 不编造行号
- 不重复静态工具已报问题
- 不确定时不阻断
