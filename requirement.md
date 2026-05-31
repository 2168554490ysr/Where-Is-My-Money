# Where Is My Money — 项目需求总览

AI 驱动的个人理财助手。自动导入账单、AI 归类消费、深度分析习惯、给出省钱建议。

## 技术形态

- **MVP**：Python FastAPI 后端 + Web 仪表盘 + SQLite，本地运行
- **未来**：可扩展移动端

## 数据来源

微信支付（主）、支付宝、银行账单、手动录入。自动解析去重，统一存储。

## 模块总览

| 模块 | 路径 | 职责 |
|------|------|------|
| 数据引擎 | `modules/data-engine/` | 账单导入解析、数据清洗、交易查询、AI 摘要输出 |
| 分类与分析引擎 | `modules/analysis-engine/` | AI 消费归类、类别管理、DeepSeek 分析（趋势/异常/建议/习惯/预算） |
| Web 仪表盘 | `modules/web-dashboard/` | 前端 SPA：概览、图表、报告、交易明细、预算、导入录入、类别管理 |
| App 聚合 | `app/` | 模块编排、路由挂载、配置管理、CLI 入口、首次初始化 |

## 文档索引

- 模块 L1 需求：`modules/<name>/docs/L1-requirements.md`
- 模块 L2 架构：`modules/<name>/docs/L2-architecture.md`
- 系统 L1/L2：`app/docs/`

## 开发约束

见 `CLAUDE.md`
