# Laravel Bug & Style Review 🛡️

一套面向 AI 大模型（Claude / GPT / Cursor）的企业级 Laravel 代码审查技能包（Skill Pack）。

## 💡 解决什么痛点？

传统 AI 写代码或审查代码时，经常忽略金融级安全底线（如：支付回调伪造、Mock 网关漏拦截、API 版本错位）。本项目提供了一套结构化的 `Skill` 规则，让 AI 秒变资深安全架构师。

## 🚀 核心能力

- **支付回调审计**：强制校验签名、金额、幂等与并发锁。
- **Mock 网关防御**：自动拦截生产环境的测试网关。
- **API 契约对齐**：杜绝前后端路径版本不一致。
- **Laravel 规范**：覆盖 SQL 注入、N+1、授权缺失等常见问题。

## 📖 如何使用

将 `skills/laravel-bug-style-review/SKILL.md` 喂给你的 AI Agent（Cursor, Claude 等），或在系统 Prompt 中引入 `references/bug-checklist.md`，即可开启严苛审查。

## 📄 许可

MIT License
