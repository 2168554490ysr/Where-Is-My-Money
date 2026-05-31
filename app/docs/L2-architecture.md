# L2 架构约束 — App 系统聚合

App 层负责模块编排、路由聚合、配置注入、启动流程。不做任何业务逻辑。

## REQ-01 Web 服务启动 → FastAPI 实例化 + 路由挂载

```
main.py
  → 创建 FastAPI 实例
  → 注册模块1路由  (prefix: /api/*)
  → 注册模块2路由  (prefix: /api/*)
  → 挂载模块3静态文件 (/* → SPA)
  → uvicorn.run(app, port=config.PORT)
```

抉择理由：FastAPI 原生支持 `mount()` 挂载静态文件，MVP 阶段无需反向代理。模块路由通过各自独立的 `APIRouter` 注册，保持模块间路由定义隔离。

## REQ-02 CLI 命令 → 转调 API

CLI 不直连数据库，不绕过业务逻辑。每个 CLI 命令构造 HTTP 请求调用本地 API：

```
cli.py import <file>      → POST http://localhost:{PORT}/api/import
cli.py category list      → GET  http://localhost:{PORT}/api/categories/tree
cli.py category add ...   → POST http://localhost:{PORT}/api/categories
```

CLI 检查服务是否已启动，未启动则提示先运行 `serve`。

抉择理由：CLI 作为薄壳保证所有操作走同一路径（API），避免 CLI 和 Web 行为不一致的经典问题。

## REQ-03 首次启动初始化 → 懒初始化

启动时检查 SQLite 文件是否存在：
- 不存在 → 执行 `init.sql`（建表 + 插入 10 个预设类别）
- 存在 → 跳过

不使用 ORM migration，MVP 阶段用原生 DDL 脚本。表结构变更时手动递增 `schema_version`。

抉择理由：懒初始化比显式 `init` 命令对用户更友好（零操作启动）。DDL 脚本可读可审计，比 ORM auto-migration 透明。

## 模块注册模式

每个模块暴露一个 `create_router() -> APIRouter` 工厂函数，app 层导入并注册：

```python
from modules.data_engine.api import create_router as data_router
from modules.analysis_engine.api import create_router as analysis_router

app.include_router(data_router(db), prefix="/api")
app.include_router(analysis_router(db, llm_client), prefix="/api")
app.mount("/", StaticFiles(directory="modules/web_dashboard/assets"), name="static")
```

模块间依赖（如模块2 需要访问模块1 的数据）通过共享 DB 实例注入，不通过 HTTP 互相调用。

抉择理由：共享 DB 实例避免本地进程内 HTTP 调用的额外开销和循环依赖风险。模块间数据流是单向的（数据引擎 → 分析引擎 → 仪表盘），不存在写冲突。

## 配置管理

```python
# config.py - 唯一配置入口
PORT = int(os.getenv("WIM_PORT", "8080"))
DB_PATH = os.getenv("WIM_DB_PATH", "data/wim.db")
DEEPSEEK_API_KEY = os.getenv("DEEPSEEK_API_KEY", "")
DEEPSEEK_BASE_URL = os.getenv("DEEPSEEK_BASE_URL", "https://api.deepseek.com")
```

所有配置通过环境变量注入，`config.py` 作为唯一读取点。不提供 yaml/toml 配置文件，MVP 阶段环境变量足够。

抉择理由：环境变量是 12-factor app 标准做法；单一配置文件避免配置散落各处；后续如需更复杂的配置再引入 dotenv 或 yaml。
