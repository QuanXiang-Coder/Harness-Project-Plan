# Harness Project Plan

**Plan with purpose. Execute with evidence. Continue with context.**

A lightweight skill for AI agents that tracks project plans, original requests and verification results in local SQLite. Six Markdown documents help the next session pick up where the last one stopped.

由 [ZhongHaikun / 钟海琨 (@QuanXiang-Coder)](https://github.com/QuanXiang-Coder) 创建 · [项目主页](https://github.com/QuanXiang-Coder/Harness-Project-Plan) · [Apache-2.0](LICENSE)

## 从一次中断继续工作

假设上一轮 AI 已经写完代码，还没跑验收。新会话读到项目的工作清单后，可以回查用户原话，确认提交时的文件有没有变化，再从未完成的校验继续。用户改动需求时，按关联关系找出需要复验的任务，保留原来的证据。

- **首次使用**　下载仓库 ZIP，将压缩包与[安装提示词](docs/install.md)一起交给支持文件和命令操作的 AI。手工安装时将包含 SKILL.md 的文件夹命名为 `harness-project-plan`，放入工具支持的技能目录。
- **日常使用**　从[标准提示词表](docs/prompts.md)复制一句。新项目选 01，接手续做选 05，只读审查选 12。
- **先试再用**　解压后在本目录运行 `python -X utf8 scripts/demo.py`。演练使用临时目录，覆盖失败修正、跨进程恢复和需求变更。

## 项目与数据

把这个目录作为独立 Skill 安装。包内只有工具、模板和说明。项目状态只留在业务根下的 harness-project-plan。首次写入前无数据库。阅读和规划无需 Python。调用管理脚本时优先复用现有 Python 3 和标准库（含 sqlite3），业务项目沿用自身环境。

## 按角色进入

| 我要做什么 | 先读 |
|---|---|
| AI 首次接手、制定计划、继续工作或纠偏 | [项目工作手册](docs/guide.md) |
| 给 LLM 或 Harness 写工具调用 | [hpp/1 接口契约与 Python 示例](docs/protocol.md) |
| 跟着做一遍，理解失败和恢复 | [从原话到交接的完整示范](docs/example.md) |
| 核对模板字段、需求追溯和旧项目 | [V2 操作说明](docs/v2.md) |

## 给下一位 AI 的启动指令

> 使用 $harness-project-plan，业务根是〈绝对路径〉。再次阅读我的所有输入和想法，再开始动手。先确认本轮是只读审查、规划还是已授权实施。读取项目 README 和 HARNESS，按 docs/guide.md 恢复批准版本和真实进度。缺少记录就说明缺口。通过 flow.py --json describe 查用法。每项实际实现后提交并校验，失败修正后复验，发现用户纠正先核对影响。收尾记录原话、简答、实际工作和证据，留下下一动作。

不支持 Skill 发现的工具，可在项目工作说明中引用 harness-project-plan/HARNESS.md。执行器须能读文件和调用 Python，聊天模型只有文本时只做分析或交接，不虚报已执行。

## 先练习，再接入

在安装目录运行以下命令。demo.py 在临时目录自测，不改变当前项目。

~~~powershell
python -X utf8 scripts/flow.py --json describe
python -X utf8 scripts/demo.py
~~~

在业务根第一次接入时运行以下命令。已有项目先检查原有计划和程序版本，init 不覆盖旧脚本。

~~~powershell
python -X utf8 "$HOME/.agents/skills/harness-project-plan/scripts/flow.py" --json init
python -X utf8 harness-project-plan/scripts/flow.py --json doctor
python -X utf8 harness-project-plan/scripts/flow.py --json audit
~~~

新项目预期 doctor 缺项为空，audit 报 NO_BASELINE。首次批准前不会有任务可推进。原始数据只在本地保存，不把 state、生成快照、实际日志或凭据装进分发包。升级旧项目先停写并备份完整管理目录，在副本验证，保留手工编辑和原有 ID。

## 署名与许可 · Attribution and license

Copyright © 2026 [ZhongHaikun / 钟海琨 (@QuanXiang-Coder)](https://github.com/QuanXiang-Coder). Licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) and [AUTHORS.md](AUTHORS.md).

如果这个项目对你有帮助，欢迎在介绍、文章或衍生项目中引用 [Harness Project Plan](https://github.com/QuanXiang-Coder/Harness-Project-Plan) 和原作者 [ZhongHaikun / 钟海琨 (@QuanXiang-Coder)](https://github.com/QuanXiang-Coder)。
