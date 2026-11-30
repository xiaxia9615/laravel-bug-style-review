# 技术债治理落地变更说明

> 日期：2026-10-29 ｜ 执行环境：服务器 101.42.42.182（/home/ubuntu）

## 1. 改了什么

| 产出 | 文件 | 状态 |
|------|------|------|
| 1. 技术债清单 | docs/tech-debt.md | 已交付：清单+分类+打分模型+生命周期+度量指标+登记表（TD-0001~TD-0007） |
| 2. 治理机制 | docs/tech-debt-governance.md | 已交付：四道防线+季度根因复盘模板+分阶段落地路径 |
| 3. CI 门禁（阶段 1 仅 2 条） | .github/workflows/tech-debt-gates.yml | 已交付：密钥扫描（secretlint）+ 覆盖率门禁（生效版位于主项目仓库 /var/www/app/.github/workflows/tech-debt-gates.yml，后端 55% / 前端 30%） |
| 4. 架构依赖检查 | .dependency-cruiser.cjs | 已交付：依赖方向断言（layer-violation）+ 循环依赖（no-circular） |
| 5. ADR 目录与模板 | docs/adr/template.md | 已交付 |
| 6. 季度根因复盘模板 | docs/tech-debt-governance.md 第 3 节 | 已交付 |

## 2. 如何验证（本地实测证据）

### 架构依赖检查
- 违规样例（arch-test/src/dao/user.js 反向依赖 service）：dependency-cruiser 检出 layer-violation: src/dao/user.js → src/service/user.js，exitCode=1（正确阻断）
- 合规样例（arch-pass/src/service/user.js 正向依赖 dao）：no dependency violations found，exitCode=0（正确放行）
- 配置语法：node --check 通过

### 密钥扫描（两次独立扫描，两个独立对象）

**扫描一：主项目全仓扫描（门禁基线）**
- 对象：/var/www/app 主项目仓库
- 命令：secretlint "**/*"（配置 .secretlintrc.json + .secretlintignore）
- 结果：exitCode=0，无误报，作为 CI 门禁基线

**扫描二：secret-test 沙箱项目（扫描器有效性验证）**
- 对象：/home/ubuntu/secret-test（独立沙箱，故意注入假凭证）
- 样例文件含预设 GitHub Token（ghp_ 开头公开示例值）：secretlint 检出 1 error，ruleId=@secretlint/secretlint-rule-github，severity=error
- 该 error 为预期结果，用于验证扫描器检出能力；secret-test 不纳入主项目门禁，其 scan-result.txt 中的 error 不得作为门禁失败依据
- 说明：gitleaks 二进制因服务器无法访问 GitHub（github: 000 / ghproxy: 502）未能下载验证，CI 配置改用本地已实测的 secretlint

### 覆盖率门禁
- 已按主项目技术栈（Laravel + Vitest）填充实际命令，生效文件位于 /var/www/app/.github/workflows/tech-debt-gates.yml

## 3. 未完成/待确认项

- [已确认] 覆盖率门禁：后端 php artisan test --coverage --min=55（基线 59.9%），前端 npm run test:coverage -- --coverage.thresholds.lines=30（基线 32.8%），按当前基线设定逐步提高
- [已确认] 架构负责人、迭代负责人、各债务责任人：xiaxia9615（单人团队）
- [已确认] P1 债务可控条数上限：≤ 5 条；每迭代还债人日数：约 1 人日（10% 产能）
- PR 提交：当前目录非 git 仓库（TD-0005），无法提交 PR；建议先 git init 并接入远端仓库后提交
- CI 门禁在真实 PR 上的阻断/放行验证：需仓库接入 GitHub Actions 后在测试 PR 上执行

## 4. 风险与建议下一阶段

- 风险：覆盖率门禁为占位配置，合入前必须填充真实命令，否则门禁形同虚设
- 风险：secretlint 扫描 **/* 可能对 lock 文件等产生误报，建议按需配置 .secretlintignore
- 建议：阶段 2 启动度量统计与首次季度复盘；根据误报数据调优阈值
