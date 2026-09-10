# Bug 类检查清单

| 检查项 | 检查内容 | 严重性 |
|:---|:---|:---|
| 授权缺失 | 是否按 auth()->id() 限定？是否用 Policy/Gate？ | critical |
| 批量赋值 | 是否用 $request->all() 直传 create()？ | critical |
| SQL 注入 | whereRaw/selectRaw 是否有字符串拼接？ | critical |
| XSS | Blade 中是否有 {!! !!}？ | critical |
| N+1 查询 | 循环中是否访问未预加载的关联？ | critical |
| 密码与加密 | 是否用 Hash::make()？是否有 MD5/SHA1？ | critical |
| 队列幂等性 | Job 是否有 #[Tries]？ | high |
| 事务与竞态 | 多步写操作是否在事务中？ | high |
| 迁移安全 | 新增列是否有默认值？ | high |
| 动态模型属性 | 是否动态赋值非数据库字段？ | medium |
