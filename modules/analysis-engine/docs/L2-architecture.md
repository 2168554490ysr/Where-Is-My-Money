# L2 架构约束 — 分类与分析引擎

## REQ-01/02 类别管理 → 邻接表模型

```
categories: id | name | parent_id | is_preset | created_at
```

- `is_preset=1` 的 10 个大类不可删除，用户自定义类别 `is_preset=0`
- 子类删除规则：若有交易引用则提示用户先迁移分类，无引用时直接删除
- 查询子类用递归 CTE，SQLite 3.8.3+ 原生支持

抉择理由：邻接表比嵌套集简单直观，分类层级不深（≤3 层），CTE 递归性能足够。

## REQ-03/04 AI 归类 → 两段式调用 + few-shot 反馈闭环

```
新交易批次 → DeepSeek 归类 Prompt
              ├── confidence ≥ 0.7 → 自动写入 category_id
              └── confidence < 0.7 → 加入"待确认队列"
                                       ↓
                              用户回答 → 存入 few_shot_examples
                              (特征: counterparty + product_desc → 正确分类)
                                       ↓
                              后续同类交易注入 few-shot，不再提问
```

- few-shot 库：`few_shot_examples` 表，每分类上限 20 条，超出淘汰最旧
- 归类 Prompt 温度设 0.1，确保分类判断一致性
- 调用超时 30s + 重试 1 次，失败降级为"待确认"

抉择理由：few-shot 注入比 fine-tuning 轻量且可解释；阈值 0.7 在漏分和误分之间取平衡——宁可多问也不误分。

## REQ-05 消费报告 → 模板化生成 + 缓存

```
GET /api/reports/monthly?month=2026-05
  → 检查缓存（同月 30 天内不重新生成）
  → 未命中：调用 DeepSeek，传入摘要 JSON + 上一周期对比
  → 返回结构化报告，写入缓存
```

报告输出格式：Markdown，含分类占比分析 + 趋势描述 + 环比变化 + 建议占位。

抉择理由：30 天缓存避免重复调用 API 浪费成本；Markdown 格式前端可直接渲染。

## REQ-06 异常预警 → 双层判断

```
Layer 1 - 规则层：环比/同比变化 > 50% → 自动标记疑似异常
Layer 2 - AI 层：标记后送 DeepSeek 判定 → 排除合理场景（搬家、旅行等）→ 确认异常
```

用户可配置异常阈值，默认 50%。AI 判定为正常的项目记录但抑制告警。

抉择理由：规则层快速筛选、零成本；AI 层减少误报。双层设计平衡成本和准确性。

## REQ-07/08 建议与洞察 → 深度分析 Prompt

输入数据包：
- 2+ 月摘要数据（by_category 对比）
- 消费画像（周末/工作日比例、时段偏好、高频商户 Top10）
- 单笔 >= 200 元的大额交易列表

输出：结构化洞察 + ≥3 条建议，每条含预估月省金额。

抉择理由：提供上下文丰富的输入比简单喂数据能产生更具体的建议。画像数据让 AI 理解"这个人怎么花钱"而非仅看数字。

## REQ-09 预算管理 → 实时进度 + 预估预警

```
budgets: id | category_id | amount | period(月) | created_at
```

- 前端进度 = `SUM(transactions.amount) / budgets.amount`
- 颜色阈值：<70% 绿 / 70-89% 黄 / ≥90% 红
- AI 预估预警：基于当月日均消费速度推算月底预估支出，超过预算提前 1 周推送提醒

## DeepSeek 调用通用策略

- 归类 Prompt：temperature=0.1，低创造性保证一致
- 分析 Prompt：temperature=0.7，允许表达多样性
- 所有调用 timeout=30s + 1 次重试
- API Key 从环境变量 `DEEPSEEK_API_KEY` 读取，不写入代码或仓库
- 每次调用记录日志（耗时、token 消耗、成功/失败），用于成本追踪
