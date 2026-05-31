# L2 架构约束 — 数据引擎

## REQ-01 账单导入 → 策略模式解析器

每种账单来源独立 Parser 类，统一接口 `parse(file_path) -> list[Transaction]`。

```
BaseParser
├── WechatParser   (跳过头部元信息行，定位表头后逐行解析)
├── AlipayParser   (待实现)
└── BankParser     (通用 CSV，后续按银行扩展)
```

Parser 通过来源标识自动匹配，匹配失败返回错误 + 支持的格式列表。

对应 API：
```
POST /api/import                    (multipart/form-data, file 字段)
→ {"status": "ok", "imported": 176, "skipped_dup": 0, "errors": 0}
```

抉择理由：不同格式行布局差异大，if-else 分支随来源增加不可维护。策略模式允许独立新增 Parser 不改已有逻辑。

## REQ-02 手动录入 → 共用创建 API

CLI 通过 prompt 逐字段采集金额、方向、日期、备注，校验通过后调用 `POST /api/transactions` 写入。与文件导入共用同一入口，不单独建表或特殊路径。

抉择理由：统一入口保证后续查询/统计口径一致，避免手动录入和导入数据的一致性漂移。

## REQ-03 数据清洗 → 管线模式

```
原始行 → Parser.parse() → 字段标准化 → 去重检查(txn_id) → INSERT OR IGNORE → 写入日志
```

- 去重：`txn_id` 设为 UNIQUE 约束，`INSERT OR IGNORE` 静默跳过重复
- 日期标准化：统一 `YYYY-MM-DD` 格式
- 金额：转为正浮点数，收/支方向由 `direction` 字段承载（"支出"/"收入"）
- 部分行解析失败：跳过该行，记录到 `import_log.errors`，不中断整批导入

抉择理由：管线模式每步职责单一，新增清洗规则只需插入新步骤，不影响其他环节。

## REQ-04/05 查询与导出 → REST API

```
GET  /api/transactions
     ?start=&end=&direction=&category_id=&min_amount=&max_amount=
     &keyword=&page=&per_page=

GET  /api/transactions/export
     ?format=xlsx|csv  (复用上述筛选参数)
```

- 筛选在 SQL 层用参数化查询完成，防止 SQL 注入
- 导出复用查询条件，仅切换输出格式

## REQ-06 AI 数据接口 → 聚合计算层

```
GET  /api/ai/summary?month=2026-05
```

返回预聚合 JSON：summary + by_category + by_payment_method + daily_timeline。
聚合全部在 SQL 层用 GROUP BY 完成，不在 Python 内存循环计算。

抉择理由：数据引擎不关心 AI 如何使用数据，输出标准 JSON 结构即可。模块2 消费此接口。

## 存储选型：SQLite

- 单文件零配置，无需数据库服务器进程
- 数据量级：月均 200 笔，10 年仅 ~2.4 万行，SQLite 远未到性能瓶颈
- WAL 模式启用，避免读写冲突

## 模块间通信：本地 HTTP

模块1 作为独立服务运行，通过 REST API 对外暴露。模块2 和模块3 通过 HTTP 获取数据。

抉择理由：各模块独立进程可单独测试；后续拆分部署时接口层无需改动。
