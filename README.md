# Harness Project Plan

**English** · [简体中文](README.zh-CN.md) · [Apache-2.0](LICENSE)

**When a requirement changes, which “done” tasks still count?**

Harness Project Plan (HPP) is a lightweight skill for AI coding agents. It connects your original requests to an approved plan, the work performed, and the checks that passed. A new agent can open the project and see exactly where to resume.

[Try the demo](#try-the-demo) · [Install](#install) · [Prompts](#prompts) · [JSON interface](#json-interface)

## Why we built it

An agent edits a file and reports success. The session ends before anyone tests it. Tomorrow, a different agent finds the file and a checked box. **Was the result verified? Against which version of the requirement?**

On longer projects, the answer often sits across several conversations, commits, and test runs. HPP keeps the request, the decision, and the result connected in the project directory. You can follow those links without pasting an entire chat into the next session.

## My harness already has a planner. What does HPP add?

Keep using your harness to reason, edit, and run tools. Built-in features vary. Some tools already offer [plan mode](https://developers.openai.com/codex/app/features/) or [cross-session memory](https://code.claude.com/docs/en/memory). HPP gives any compatible agent the same project records and rules for deciding when work is complete.

| Question | What HPP keeps alongside your harness |
| --- | --- |
| What did we agree to? | Captured user wording, a requirement ID, the approved plan version, and its approval source |
| What does “done” mean? | In V2, submitting a file and passing its check are separate events. A stage also has its own acceptance check. |
| What changed? | A recorded correction points to affected tasks and downstream checks. Their previous results remain available for review. |
| Where do I resume? | The next available task, its dependencies, watched files, acceptance criteria, and last failure |
| Can another agent take over? | Six Markdown entry points and a local JSON interface that travel with the project |

For a small edit you can verify in one sitting, your built-in checklist may be enough. HPP is useful when work spans sessions, requirements evolve, or someone else needs to verify the result.

## Architecture

```mermaid
flowchart TD
    U["User · goals, business rules, corrections"]
    A["Harness + LLM · clarify, plan, edit, review"]
    U --> A
    subgraph HPP["Harness Project Plan · local Python CLI"]
        P["Plan · capture requests, link tasks, approve a version"]
        V["Track work · submit files, check results, review changes"]
        N["Resume · next task, evidence, blockers"]
    end
    A -->|Record intent| P
    P -->|Tasks and checks| V
    A -->|Create or update| F["Project files and tests"]
    F -->|File fingerprints and check results| V
    P --> DB[("Project SQLite · inputs, versions, events, evidence")]
    V --> DB
    DB --> N
    DB --> M["Markdown · plan, work list, recent log"]
    M --> B["Current or next agent"]
    N -->|JSON task card| B
    B -->|Continue or revise| A
```

The agent interprets requests and does the work. HPP tracks declared relationships and checks the listed files. SQLite keeps the history locally. Markdown gives people and agents a short way in. The host must invoke the tools explicitly. HPP does not intercept conversations or start new model sessions.

## Try the demo

Run this from the extracted repository with Python 3 and its standard library, including SQLite.

```sh
python -X utf8 scripts/demo.py
```

The demo uses a temporary directory and starts a new process for each operation. Follow one requirement through four turns.

| Event | What the next agent sees |
| --- | --- |
| The user requests project ID `P01`. The agent writes `P00`. | Task `T1` was submitted. Verification failed. |
| A new process fixes the file and passes the test. | `finish` returns `3`. Stage check `G1` still needs to read the file independently. |
| The independent check passes. | `REVIEW_GOAL` prompts the agent to compare the result with the original request. |
| The user changes the ID to `P02`. The agent updates requirement `R1`. | `impact R1` identifies `T1` and `G1`. Both need another check. The approved version still says `P01`. |

The demo ends with **PASS** because it caught the change. Delivery of `P02` is still pending. Independent tasks can continue while the affected work awaits a revised plan.

## Install

Choose **one** route. No database server or background service is required.

**Reusable skill.** Download the [repository ZIP](https://github.com/QuanXiang-Coder/Harness-Project-Plan/archive/HEAD.zip). Put the folder that directly contains `SKILL.md` in your harness's supported skills directory and name it `harness-project-plan`. Reload skills if required. If your agent accepts attachments, send it the ZIP and this request instead.

> Install this ZIP as a user-level skill. Preserve existing skills and project data. Verify the installed entry point with `scripts/flow.py --json describe`. Tell me the path and whether the skill is discoverable. Leave my business project untouched.

**One project.** From your business project root, replace the first path with the extracted skill's path. For an existing installation, check the local version first. `init` fills gaps and preserves existing files.

```sh
python -X utf8 "/path/to/harness-project-plan/scripts/flow.py" --json init
python -X utf8 harness-project-plan/scripts/flow.py --json doctor
python -X utf8 harness-project-plan/scripts/flow.py --json audit
```

A fresh project reports `NO_BASELINE` until a plan is approved. The database is created on the first saved input, journal entry, or plan approval.

## Prompts

| Situation | Paste into your agent |
| --- | --- |
| Create a plan | Use $harness-project-plan. Read my requests and inspect existing work. Ask one important unresolved question at a time. Draft stages, tasks, dependencies, and acceptance checks. Stop before implementation. |
| Resume work | Use $harness-project-plan to resume the approved plan. Compare the handoff with the actual files. Verify submitted work first, then continue the next independent task. |
| Review only | Use $harness-project-plan to compare my original requests with delivered work. List missed requirements, stale evidence, and unverified outcomes. Leave files and task state unchanged. |

If your tool cannot discover skills, point it to `harness-project-plan/HARNESS.md` in the business project.

## Project data

- **README, HARNESS, MEMO** explain where to start, how to verify work, and which decisions still apply.
- **PLAN, WORK_LIST, LOG** summarize the approved plan, task status, and 15 recent journal entries.
- **state/flow.db** holds captured user messages, short reply summaries, actions, and verification history. Redact sensitive content before recording it. Keep private records out of public releases.

## JSON interface

```sh
python -X utf8 scripts/flow.py --json describe
python -X utf8 scripts/flow.py --json describe submit
```

Run these in the skill directory to discover arguments and side effects. The `hpp/1` response includes the operation, exit code, data, warning, and error. Review commands before approving a plan. `check` executes the approved command. `confirm` records an independent human review.

Detailed guides are in Simplified Chinese. [Workflow](docs/guide.md) · [Protocol](docs/protocol.md) · [Example](docs/example.md) · [Plan template](templates/PROJECT_V2.md) · [Prompt library](docs/prompts.md)

---

Created by [ZhongHaikun / 钟海琨 (@QuanXiang-Coder)](https://github.com/QuanXiang-Coder) · [Project](https://github.com/QuanXiang-Coder/Harness-Project-Plan) · [Authors](AUTHORS.md) · [Notice](NOTICE)

Copyright © 2026 ZhongHaikun. Licensed under the [Apache License 2.0](LICENSE).
