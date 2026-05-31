# L1 用户需求 — App 系统聚合

## REQ-01 Web 服务启动
一键启动应用，自动打开浏览器进入仪表盘。端口可配，默认 8080。

**验收条件**：执行 `python main.py`，浏览器访问 `http://localhost:8080` 显示仪表盘首页，所有模块功能可正常使用。

## REQ-02 CLI 命令
提供精简 CLI，所有命令对应 Web 上的功能，本质调用同一套 API。

```
python cli.py serve               # 启动 Web 服务
python cli.py import <file>       # 导入账单文件
python cli.py category list       # 列出所有分类
python cli.py category add ...    # 添加自定义分类
```

**验收条件**：执行 `cli.py import data/xxx.xlsx` 返回导入结果摘要，与 Web 上传结果一致。

## REQ-03 首次启动初始化
首次运行自动创建 SQLite 数据库、建表、插入 10 个预设消费类别。

**验收条件**：删除数据库文件后重新启动，数据库自动重建，预设类别已就位，仪表盘正常显示（无数据状态）。
