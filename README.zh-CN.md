# Harness Project Plan

[English](README.md) · **简体中文** · [Apache-2.0](LICENSE)

**需求改了，昨天打过的勾，今天还有哪些算数？**

Harness Project Plan（HPP）是一款给 AI 编程助手使用的轻量项目管理 Skill。它把用户原话、批准的计划、实际改动和验收证据关联起来。换个会话或换个 AI，接手者也能查到上次做到了哪一步、哪里没通过、下一步该做什么。

[运行演示](#运行演示) · [安装](#安装) · [常用提示词](#常用提示词) · [接口说明](#接口说明)

## 为什么做这个项目

上一个 AI 改完了文件，正准备跑测试，会话就中断了。第二天，新接手的 AI 看到了文件，也看到了清单上的勾。**谁验过？验的是哪一版需求？后来用户补充的例外条件算进去了吗？**

项目持续几周后，答案可能散落在不同会话、代码提交和测试输出里。每次交接都要重新解释背景，既费时间，也容易漏掉用户纠正过的细节。

HPP 把这些线索留在项目里。日常从几份简短的 Markdown 入手，需要核对时，按编号找回用户原话、计划版本和验证结果。

## Harness 已经有计划和待办，为什么还要装 HPP？

你可以继续用熟悉的 Harness 讨论方案、修改文件、调用工具。不同产品的内置能力各有差异，有些已经支持[计划模式](https://developers.openai.com/codex/app/features/)或[跨会话记忆](https://code.claude.com/docs/en/memory)。HPP 额外提供一套**随项目保存、不同执行工具都能读取的记录和验收规则**。

| 你关心的问题 | HPP 在现有工作流里增加了什么 |
| --- | --- |
| 当初到底怎么定的？ | 把用户原话关联到需求编号，再追溯到批准的计划版本和授权出处。 |
| AI 说做完了，依据是什么？ | V2 计划分开记录实现提交和校验结果。小任务通过后，还要对整个阶段做一次验收。 |
| 改了一条规则，哪些工作要重验？ | 沿已登记的需求和任务依赖找出受影响项，重新打开相关工作，保留旧版证据。 |
| 会话断了，从哪里继续？ | 给出下一项可执行任务、依赖、上次失败原因、复验文件和通过条件。 |
| 换一个 AI，还得重新讲一遍吗？ | 接手者可以读同一套 Markdown 和本地数据库，通过统一的 JSON 接口查询。 |

一次会话就能完成并验证的小改动，用自带清单通常就够了。**项目需要反复修改需求、跨会话推进，或者交给另一位执行者验收时，HPP 的价值最明显。**

## 整体架构

```mermaid
flowchart TD
    U["用户 · 目标、业务细则、补充与纠正"]
    A["Harness + LLM · 澄清、规划、实施、复盘"]
    U --> A
    subgraph HPP["Harness Project Plan · 本地 Python 接口"]
        P["制定计划 · 保存原话、关联任务、登记批准版本"]
        V["推进计划 · 提交成果、执行校验、复核变更"]
        N["恢复进度 · 下一动作、证据、阻塞条件"]
    end
    A -->|记录用户意图| P
    P -->|任务与验收标准| V
    A -->|实际修改| F["业务文件与测试"]
    F -->|文件指纹与校验结果| V
    P --> DB[("项目 SQLite · 原话、版本、事件与证据")]
    V --> DB
    DB --> N
    DB --> M["Markdown · 计划、清单与近期日志"]
    M --> B["当前或下一位 AI"]
    N -->|JSON 任务卡| B
    B -->|继续推进或修订计划| A
```

用户决定结果和边界，AI 理解需求并完成实际工作，HPP 根据已登记的关联和验收条件追踪进度。SQLite 保存明细，Markdown 提供阅读入口。记录和续做都需要执行工具主动调用，安装后不会自动监听聊天或在后台唤醒模型。

## 运行演示

解压后在安装包根目录运行。管理脚本使用现有可用的 Python 3 和标准库，包含 SQLite。

```sh
python -X utf8 scripts/demo.py
```

演示在临时目录创建项目，每次操作都启动新进程。只用一个文件，就能看出“已实现”和“已验收”的差别。

| 发生了什么 | 下一位 AI 能查到什么 |
| --- | --- |
| 用户要求写入编号 `P01`，AI 却写成了 `P00`。 | 任务 `T1` 已提交，内容校验失败。 |
| 新进程接手，修正编号，单项测试通过。 | `finish` 返回 `3`，还要完成阶段验收 `G1`，从另一个进程独立读取文件。 |
| 独立读取通过。 | `REVIEW_GOAL` 提醒执行者回到用户最初的目的，核对实际结果。 |
| 用户又说“编号改成 P02”，AI 更新需求 `R1`。 | `impact R1` 找到 `T1` 和 `G1`，两项都需要复验。批准版本仍保留 `P01`。 |

演示最后显示 **PASS**，说明系统正确识别了需求变化。此时 `P02` 仍待实施和复验。真实项目中，其他不受影响的任务可以继续推进。

## 安装

选择一种方式即可。无需单独部署数据库或常驻服务。

**方式一 · 多个项目复用一个 Skill**

下载[仓库 ZIP](https://github.com/QuanXiang-Coder/Harness-Project-Plan/archive/HEAD.zip)，将压缩包和[安装提示词](docs/install.md)一起发给能读取附件和操作文件的 AI。手动安装时，把直接包含 `SKILL.md` 的目录命名为 `harness-project-plan`，放到当前工具支持的技能目录，按需刷新技能列表。

**方式二 · 只接入当前项目**

在业务根目录运行以下命令。把第一行的路径替换成解压后的实际位置。已有管理目录时先核对版本，`init` 只补缺，不升级已有脚本。

```sh
python -X utf8 "/path/to/harness-project-plan/scripts/flow.py" --json init
python -X utf8 harness-project-plan/scripts/flow.py --json doctor
python -X utf8 harness-project-plan/scripts/flow.py --json audit
```

新项目尚未批准计划，看到 `NO_BASELINE` 属于正常情况。初始化时不创建数据库，首次保存输入、记录日志或批准计划时才会建库。

## 常用提示词

| 场景 | 复制给 AI |
| --- | --- |
| 制定计划 | 使用 $harness-project-plan。再次阅读我的所有输入和想法，再开始动手。先调查现状，每次只问一个影响结果的关键问题。整理阶段、任务、依赖和验收方法，先给我草案，暂不实施。 |
| 接手续做 | 使用 $harness-project-plan 接手已批准计划。对照实际文件恢复断点，已提交的先校验，失败的先查原因。继续推进可执行的独立任务，说明证据和阻塞。 |
| 只读审查 | 使用 $harness-project-plan 对照用户原话和实际成果，找出遗漏需求、失效证据和未验证结果。只读检查，不修改文件和任务状态。 |

不支持自动发现 Skill 的工具，可以直接读取业务项目下的 `harness-project-plan/HARNESS.md`。[查看全部场景提示词](docs/prompts.md)

## 项目里保存什么

- **README、HARNESS、MEMO** 说明从哪里接手、如何验证，以及哪些业务决定仍然生效。
- **PLAN、WORK_LIST、LOG** 展示当前计划、任务状态和最近 15 条工作日志。
- **state/flow.db** 保存已登记的用户原话、精简答复、实际操作和校验历史。敏感内容应在记录前脱敏，公开发布时排除项目私有记录。

## 接口说明

在 Skill 安装目录查询命令、参数和副作用。

```sh
python -X utf8 scripts/flow.py --json describe
python -X utf8 scripts/flow.py --json describe submit
```

`hpp/1` 统一返回操作名、退出码、数据、警告和错误。批准计划前请核对验收命令，`check` 会实际运行它。人工验收用 `confirm` 登记独立复核依据。

[项目工作手册](docs/guide.md) · [JSON 接口与 Python 示例](docs/protocol.md) · [完整演练](docs/example.md) · [计划模板](templates/PROJECT_V2.md) · [需求追溯与旧项目](docs/v2.md)

---

作者 [ZhongHaikun / 钟海琨 (@QuanXiang-Coder)](https://github.com/QuanXiang-Coder) · [项目主页](https://github.com/QuanXiang-Coder/Harness-Project-Plan) · [作者信息](AUTHORS.md) · [署名声明](NOTICE)

Copyright © 2026 ZhongHaikun · [Apache License 2.0](LICENSE)
