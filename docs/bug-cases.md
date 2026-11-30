# Bug 案例库（Bug Case Register）

> 版本：v1.0 ｜ 创建日期：2026-12-01 ｜ 维护人：xiaxia9615
> 本文档记录使用 laravel-bug-style-review 技能审查发现的真实 Bug 案例，作为技能有效性验证与规则迭代依据。

## 1. 文档目的

- 验证技能审查规则的实际检出效果
- 积累真实案例用于规则补充与误报调优
- 为新接入项目提供常见 Bug 参考

## 2. 案例模板

```
### BC-XXXX：[Bug 标题]
- 发现日期：YYYY-MM-DD
- 审查项目：项目名称
- 严重性：critical / high / medium / low
- 检查规则：对应 bug-checklist.md 中的检查项
- 状态：已修复 / 待修复 / 已豁免

#### 问题描述
[简述 Bug 现象与影响]

#### 根因分析
[代码层面的根因]

#### 修复方案
[实际修复内容与 commit hash]

#### 技能规则反馈
- 检出方式：LLM 语义审查 / 确定性工具 / 手动对比
- 是否在 bug-checklist 覆盖范围内：是 / 否（需补充规则）
- 误报风险：低 / 中 / 高
```

## 3. 案例登记表

### BC-0001：fmtTime 无法解析 datetime 字符串
- 发现日期：2026-12-01
- 审查项目：xiaoxia 商业平台（/var/www/app）
- 严重性：high
- 检查规则：API 版本一致 → 前后端数据格式契约
- 状态：已修复（73db761）

#### 问题描述
订单列表页的创建时间字段显示为空。后端 `toDetailPayload` 返回 `add_time` 格式为 datetime 字符串（`'2026-11-28 08:29:59'`），前端 `fmtTime` 函数仅支持 Unix 时间戳（纯数字），`Number('2026-11-28 08:29:59')` 得到 `NaN`，返回空串。

#### 根因分析
前后端时间格式约定不一致：后端使用 `toDateTimeString()` 返回 datetime 字符串，前端 `fmtTime` 假设输入为 Unix 时间戳（秒），通过 `Number(value) * 1000` 构造 Date 对象。

#### 修复方案
`fmtTime` 增加对 datetime 字符串的兼容：`Number()` 解析失败时，用 `new Date(value.replace(' ', 'T'))` 解析 ISO 格式。

#### 技能规则反馈
- 检出方式：LLM 语义审查（对比后端 toDetailPayload 返回格式与前端 fmtTime 解析逻辑）
- 是否在 bug-checklist 覆盖范围内：否（建议在 API 版本一致检查项中补充『前后端数据格式契约』子项）
- 误报风险：低

---

### BC-0002：PATH_MAP 路由映射错误导致订单列表数据格式不匹配
- 发现日期：2026-12-01
- 审查项目：xiaoxia 商业平台（/var/www/app）
- 严重性：high
- 检查规则：API 版本一致 → 路径映射层
- 状态：已修复（68c89c6）

#### 问题描述
前端 `/order/index` 通过 PATH_MAP 映射到 `/v1/orders`（OrderController::index），该方法返回原始 Order 模型分页数据，字段结构与前端 `toOrderItem` 期望的 `toDetailPayload` 格式完全不匹配，导致订单列表数据解析异常。

#### 根因分析
PATH_MAP 中 `/order/index`、`/order/detail`、`/order/delete` 三个路径映射到错误的后端端点。后端有两套订单接口：`/v1/orders`（RESTful，返回原始模型）和 `/v1/order/*`（兼容接口，返回 toDetailPayload 格式），前端需要后者但映射到了前者。

#### 修复方案
- `/order/index`: `/v1/orders` → `/v1/order/index`
- `/order/detail`: `/v1/orders` → `/v1/order/detail`
- 新增 `/order/delete`: `/v1/order/delete`

#### 技能规则反馈
- 检出方式：LLM 语义审查（对比前端 PATH_MAP 与后端 route:list）
- 是否在 bug-checklist 覆盖范围内：是（路径映射层检查项）
- 误报风险：低

---

### BC-0003：apiShow 引用不存在的数据库字段导致 500
- 发现日期：2026-12-01
- 审查项目：xiaoxia 商业平台（/var/www/app）
- 严重性：critical
- 检查规则：N+1 查询 / 数据库字段一致性
- 状态：已修复（8e20dca）

#### 问题描述
Admin 订单详情接口 `GET /api/v1/admin/orders/{id}` 返回 500 Server Error。Laravel 日志显示 `SQLSTATE[42S22]: Column not found: 1054 Unknown column 'mobile'`。

#### 根因分析
`AdminOrderController::apiShow` 中 `->with(['user:id,name,email,mobile'])` 引用了 `mobile` 字段，但 users 表实际字段名为 `phone`。

#### 修复方案
- `with` 参数：`mobile` → `phone`
- 返回数据：`user_mobile` → `user_phone`
- 前端同步：`admin.ts` 接口字段 + `order-detail-dialog.tsx` 引用

#### 技能规则反馈
- 检出方式：实际 curl 测试（非技能审查直接检出，技能审查时未覆盖数据库 schema 一致性）
- 是否在 bug-checklist 覆盖范围内：否（建议新增『数据库字段一致性』检查项）
- 误报风险：低

---

### BC-0004：apiShip 发货状态限制过严导致功能不可用
- 发现日期：2026-12-01
- 审查项目：xiaoxia 商业平台（/var/www/app）
- 严重性：high
- 检查规则：业务逻辑正确性
- 状态：已修复（8e20dca）

#### 问题描述
发货接口仅允许 `pending_shipment` 状态订单发货，但数据库中所有实物订单状态为 `paid`，无 `pending_shipment` 订单，导致发货功能实际无法使用。

#### 根因分析
业务流程中已支付（`paid`）的实物订单需要人工发货，发货后状态变为 `completed`。但代码仅允许 `pending_shipment` 状态发货，缺少 `paid` 状态。

#### 修复方案
扩展可发货状态为 `Paid` + `PendingShipment`，同时用 try-catch 包裹 RuntimeException 返回 JSON 400 而非 500。

#### 技能规则反馈
- 检出方式：实际 curl 测试（非技能审查直接检出）
- 是否在 bug-checklist 覆盖范围内：否（建议新增『状态机完整性』检查项）
- 误报风险：低

---

### BC-0005：comments 路由认证策略与前端不一致导致 401
- 发现日期：2026-12-01
- 审查项目：xiaoxia 商业平台（/var/www/app）
- 严重性：high
- 检查规则：API 版本一致 → 认证策略一致性
- 状态：已修复（8e20dca）

#### 问题描述
评论接口 `GET /api/v1/comments/index` 返回 401。后端路由在 `uid.auth` 中间件组内，前端 `fetchComments` 带 `auth: true`，但商品详情页未登录用户也需要查看评论。

#### 根因分析
评论作为商品详情的附属信息，应为公开可读接口。后端错误地放在需登录路由组内。

#### 修复方案
- 后端：`comments/index` 路由从 `uid.auth` 组移到公开路由组
- 前端：移除 `fetchComments` 的 `auth: true`
- 测试：`CommentTest` 更新为验证游客可访问

#### 技能规则反馈
- 检出方式：用户报告 + 手动排查
- 是否在 bug-checklist 覆盖范围内：部分（建议在授权缺失检查项中补充『公开接口误加认证』子项）
- 误报风险：低

## 4. 规则迭代建议

基于本次审查发现的 5 个案例，建议对 bug-checklist.md 补充以下检查项：

| 建议检查项 | 检查内容 | 严重性 | 来源案例 |
|:---|:---|:---|:---|
| 数据库字段一致性 | with()/select() 引用的字段是否在对应表中存在？ | critical | BC-0003 |
| 状态机完整性 | 业务状态流转是否覆盖所有合法前置状态？ | high | BC-0004 |
| 前后端数据格式契约 | 时间戳/日期/金额等字段的格式在前后端是否一致？ | high | BC-0001 |
| 公开接口误加认证 | 商品详情附属数据（评论/评价）是否需要登录？ | high | BC-0005 |
| PATH_MAP 完整性 | 前端所有 request 调用路径是否都在 PATH_MAP 中有映射？ | high | BC-0002 |

## 5. 度量指标

| 指标 | 本次数据 | 说明 |
|:---|:---|:---|
| 审查文件数 | 8 | 本次变更涉及的文件数 |
| 发现 Bug 数 | 5 | critical=1, high=3, medium=0, low=1 |
| 技能直接检出 | 2 | BC-0001, BC-0002 |
| 测试检出 | 2 | BC-0003, BC-0004 |
| 用户报告 | 1 | BC-0005 |
| 误报数 | 0 | — |
| 规则补充建议 | 5 项 | 见第 4 节 |