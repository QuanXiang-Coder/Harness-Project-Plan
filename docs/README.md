# Harness Project Plan 文档导航

| 我要做什么 | 阅读入口 |
|---|---|
| 从压缩包安装，或接入单个项目 | [安装与验证](install.md) |
| 复制安装、规划、续做、审查和交接提示词 | [标准提示词表](prompts.md) |
| 确定用户授权、工作顺序和结束条件 | [项目工作手册](guide.md) |
| 从真实调用理解失败、重试和复验 | [完整示例](example.md) |
| 接入执行器、读取 JSON 返回值 | [接口协议](protocol.md) |
| 了解任务状态及可执行条件 | [执行流程](flow.md) |
| 维护需求、阶段与任务依赖 | [V2 计划说明](v2.md) · [模板](../templates/PROJECT_V2.md) |
| 检查 SQLite 落盘位置、数据关系与历史证据 | [数据库架构及字段字典](database.md) · [建表 SQL](../database/schema.sql) · [空库](../database/empty.db) |

## 验证分发包

在解压后直接包含 SKILL.md 的目录执行以下命令。演示只使用临时目录。完整测试需要开发环境已安装 pytest。

~~~sh
python -X utf8 scripts/flow.py --json describe
python -X utf8 scripts/demo.py
python -X utf8 -m pytest -q
~~~

演示最后的 PASS 表示系统识别了需求更改，新的业务要求仍待实施。安装包中的空库不会因运行演示而写入业务数据。
