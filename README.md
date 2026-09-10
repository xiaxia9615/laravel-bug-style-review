# Laravel Bug & Style Review

<div align="center">

![License](https://img.shields.io/badge/license-MIT-blue)
![Laravel](https://img.shields.io/badge/Laravel-13+-red)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

**AI 驱动的 Laravel 代码审查技能包 — 自动发现 Bug、安全漏洞与写法问题**

[快速开始](#快速开始) • [文档](#文档) • [贡献](./CONTRIBUTING.md) • [报告误报](https://github.com/xiaxia9615/laravel-bug-style-review/issues/new/choose)

</div>

## 简介

**Laravel Bug & Style Review** 是一个开源的 AI 代码审查技能包。它不是一个 CLI 工具，而是一套**结构化的审查指令**（Skill），配合任意 LLM（Claude、GPT 等）即可对 Laravel 代码变更进行自动审查。

### 它能做什么

| 能力 | 说明 |
|:---|:---|
| 🔴 **安全漏洞** | SQL 注入、XSS、SHA1 密码、硬编码凭据、批量赋值 |
| 🟠 **逻辑 Bug** | N+1 查询、缺少事务、队列幂等性、授权缺失 |
| 🟡 **写法规范** | Pint 风格、类型安全、注释噪声、命名一致性 |
| 🔧 **自动修复** | 高置信度问题附带修复代码示例 |
| 🚦 **CI 门禁** | strict / advisory 双模式，输出 JSON 供 CI 解析阻断 |
| 📊 **趋势追踪** | 定时扫描，周对比 + 月报，问题数趋势可视化 |

## 快速开始

### 前置要求

- PHP 8.2+ / Laravel 13+ 项目
- 一个 LLM API Key（Anthropic / OpenAI / 其他）
- （可选）`pint`、`phpstan`、`larascan` — 工具齐全时启用 strict 模式

### 方式一：作为 GitHub Actions 使用

```yaml
name: Laravel Code Review
on: [pull_request]
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Run Laravel Review
        uses: xiaxia9615/laravel-bug-style-review@v1
        env:
          LLM_API_KEY: ${{ secrets.LLM_API_KEY }}
方式二：手动集成
将 skills/ 目录放入你的项目：

your-project/
├── skills/
│   └── laravel-bug-style-review/
│       ├── SKILL.md
│       └── references/
│           ├── bug-checklist.md
│           ├── style-checklist.md
│           └── auto-fix.md
输出示例
门禁决策 JSON（CI 可解析）
{
  "gate": {
    "decision": "fail",
    "mode": "advisory",
    "blocking": false,
    "summary": { "critical": 3, "high": 6, "medium": 2, "low": 0 },
    "fail_reasons": ["密码安全 — UserController.php:26"]
  }
}
