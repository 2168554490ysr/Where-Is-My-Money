# L2 架构约束 — Web 仪表盘

模块范围：前端 SPA（HTML + JS + CSS），纯浏览器端运行，通过 HTTP 消费后端 API。本模块不负责启动 HTTP 服务器或编排其他模块——这些属于 app 层。

## REQ-02 消费概览仪表盘 → 卡片式布局 + 数据预聚合

首页 4 张概览卡片（总支出、总收入、净流入、预算使用率）调用 `/api/ai/summary?month=current` 一次获取全部数据，无需多次请求。

数据在前端缓存 5 分钟（sessionStorage），避免切换页面时重复请求。

抉择理由：数据预聚合在服务端完成，前端只负责渲染，减少往返次数。

## REQ-03/04 趋势与分类图表 → ECharts

- 折线图：日消费趋势，可选 7 日移动均线叠加
- 饼图：分类占比
- 柱状图：分类金额排名
- 所有图表响应式，窗口 resize 时自动重绘

图表数据接口：
```
GET /api/charts/trend?granularity=day|week&month=2026-05
GET /api/charts/category-breakdown?month=2026-05
```

抉择理由：ECharts 内置响应式、动画过渡和丰富的图表类型，比 Chart.js 更适合数据密集型仪表盘。

## REQ-05 AI 分析报告页 → 异步生成 + 轮询

```
POST /api/reports/generate → {task_id}
GET  /api/reports/status/{task_id} → {status: pending|done, result: ...}
```

前端轮询间隔 2 秒，最多等待 60 秒后提示超时。报告 Markdown 用 marked.js 渲染为 HTML，样式用 CSS 变量统一。

抉择理由：AI 报告生成耗时可能 > 10 秒，异步 + 轮询避免 HTTP 连接超时，用户体验更好。

## REQ-06 交易明细 → 服务端分页

列表走服务端分页（per_page=50），筛选条件变化时重置到第 1 页。分类修改通过行内下拉选择实现：
```
PATCH /api/transactions/{id}  {category_id: 3}
```
修改后局部刷新该行，不重新加载整个列表。

抉择理由：数据量增长后客户端分页会内存膨胀，服务端分页从第一天就避免了迁移成本。

## REQ-07 预算管理 → 独立设置页

预算 CRUD 通过 `/api/budgets` 系列接口完成。进度条颜色按百分比实时计算，不依赖服务端状态判断。

## REQ-01/08 技术选型

**无框架 SPA**：
- 原生 ES Modules，无需 Webpack/Vite 构建
- Hash Router：`#/dashboard` `#/report` `#/transactions` `#/settings`
- 每个视图对应一个 JS 模块，按需初始化

抉择理由：MVP 阶段不引入前端框架及其工具链。模块化原生 JS 在 4 个视图的低复杂度场景中完全够用，后续若要迁移框架，API 层和 HTML 结构无需大改。

**CSS 方案**：
- CSS Variables 统一主题（`--color-primary`, `--color-bg`, `--color-card`, `--shadow` 等）
- Flexbox + Grid 布局，不引入 CSS 框架
- 桌面优先（最小 1024px），移动端后续处理

**配色倾向**：
- 深色侧边栏 + 浅灰内容区
- 卡片：白底 + 圆角 8px + 微妙阴影
- ECharts 使用自定义柔和配色，避免高饱和默认色

**字体**：系统原生字体栈，数字用等宽（`font-family: "SF Mono", "Cascadia Code", monospace`）

## REQ-09 账单导入 → 文件上传 + 结果卡片

前端通过拖拽区域或点击选择文件，`POST /api/import`（multipart/form-data），后端返回：

```json
{"status": "ok", "imported": 176, "skipped_dup": 0, "errors": 0, "errors_detail": []}
```

前端渲染结果卡片展示成功/跳过/失败计数，如有错误行展开查看详情。

抉择理由：拖拽+点击双通道降低使用门槛；返回详细计数让用户核实导入结果，而非黑盒操作。

## REQ-10 手动记账 → 快捷录入表单

表单字段布局：金额（autofocus，大字号）| 方向（支出默认）| 分类（搜索式下拉，输入即过滤）| 日期（默认今天）| 对方 | 备注。回车提交后表单清空，焦点回到金额，支持连续录入。

`POST /api/transactions` 写入，返回 201 + 新交易 ID。

抉择理由：金额优先 + 智能默认值 + 回车提交，最小化录入摩擦。搜索式下拉解决类别多了以后找不动的痛点。

## REQ-11 类别管理 → 树形列表

设置页用树形缩进列表渲染分类层级。预设类别（is_preset=true）灰色底色不可删除不可改名。自定义类别显示编辑/删除按钮。新增子类时自动继承父类 ID。

`GET /api/categories/tree` 返回嵌套结构，前端递归渲染。

抉择理由：树形展示层级关系比下拉列表更直观；预设类别保护防止用户误删系统分类导致归类失效。
