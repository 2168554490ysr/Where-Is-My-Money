# L1 用户需求 — 数据引擎

## REQ-01 账单导入
支持导入微信、支付宝、银行账单文件（xlsx/csv），自动识别来源格式并解析为统一交易记录。

**验收条件**：上传一份微信账单 xlsx，返回完整解析的交易记录，字段无缺失。

## REQ-02 手动录入
提供 CLI 命令交互式录入单笔交易（金额、类别、时间、备注）。

**验收条件**：执行录入命令，输入信息后该笔交易出现在交易列表中。

## REQ-03 数据清洗
导入时自动去重（相同交易单号）、统一金额格式、统一日期格式。

**验收条件**：重复导入同一账单文件，交易数量不增加；金额保留两位小数。

## REQ-04 交易查询
支持按日期范围、金额范围、收支类型、分类、关键词等多条件组合查询。

**验收条件**：按"5月 + 支出 + 金额>100"筛选，返回正确结果集。

## REQ-05 数据导出
支持导出查询结果为 xlsx 或 csv。

**验收条件**：筛选后导出，文件可被 Excel 正常打开且数据与屏幕显示一致。

## REQ-06 AI 数据接口
提供结构化 JSON 数据输出，供分析引擎直接消费。包含交易明细 + 按分类/时间维度的聚合摘要 + 统计概览。

**验收条件**：调用接口返回的 JSON 可直接拼入 DeepSeek prompt，无需二次转换。

## 数据模型

英文字段名（AI 友好）：

| 字段 | 类型 | 说明 |
|------|------|------|
| date | DATE | 交易日期 |
| direction | TEXT | 支出/收入 |
| amount | REAL | 金额（正数） |
| counterparty | TEXT | 交易对方/商户 |
| product_desc | TEXT | 商品描述 |
| source_category | TEXT | 账单原始分类 |
| category_id | INTEGER | 系统分类ID（外键） |
| payment_method | TEXT | 支付方式 |
| txn_id | TEXT | 交易单号（去重键） |
| data_source | TEXT | 数据来源：wechat/alipay/bank/manual |
| note | TEXT | 用户备注 |
| created_at | DATETIME | 记录创建时间 |

## AI 摘要输出结构

```json
{
  "period": {"from": "2026-05-01", "to": "2026-05-31"},
  "summary": {
    "total_income": 6996.30,
    "total_expense": 8923.29,
    "transaction_count": 176,
    "net_flow": -1926.99
  },
  "by_category": [
    {"category": "餐饮", "count": 52, "total": 2340.50, "pct": 26.2}
  ],
  "by_payment_method": ["..."],
  "daily_timeline": [
    {"date": "2026-05-01", "expense": 320.50, "income": 0}
  ]
}
```
