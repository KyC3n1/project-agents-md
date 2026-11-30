# project-agents-md

An [Agent Skills](https://github.com/agentskills/agentskills) skill that inspects a real codebase, generates or completes a root `AGENTS.md` brief, and only changes code after the user confirms a plan.

Once a valid `AGENTS.md` exists, later everyday code changes should follow that file (including any agent conventions the user added). You do not need to run this skill again unless the brief is missing, outdated, or you explicitly want it refreshed. If this skill and the project's `AGENTS.md` disagree, follow `AGENTS.md`.

Chinese name: 项目说明书开工.

---

这是一份 [Agent Skills](https://github.com/agentskills/agentskills) 格式的技能：让 AI 根据当前仓库的真实代码，生成或补全根目录的 `AGENTS.md` 项目说明书，再按「先出计划、你确认后再改代码」的节奏开工。

说明书一旦写好并且仍然有效，以后的日常改代码应以 `AGENTS.md` 为准（包括你在里面补充的 AI 行为规范），不必再调用本技能。只有说明书缺失、过时，或你明确要求更新时，才需要再走一遍。若本技能与项目的 `AGENTS.md` 有出入，以 `AGENTS.md` 为准。

## Install

```bash
npx skills add KyC3n1/project-agents-md
```

Or with GitHub CLI:

```bash
gh skill install KyC3n1/project-agents-md --agent cursor
```

You can also copy `skills/project-agents-md/` into a user-level skills directory, for example:

```bash
cp -R skills/project-agents-md ~/.cursor/skills/project-agents-md
```

After installing, invoke `project-agents-md` in chat with `/` or `@`, and tell the assistant which repository you are in and what you want to change.

安装后，在对话里用 `/` 或 `@` 唤起 `project-agents-md`，并告诉助手是哪个仓库、这次要改什么。

## What it does

1. Read an existing `AGENTS.md` first. If it is complete and still matches the code, do not rewrite it. If sections are missing or outdated, update only those parts, and keep any conventions the user wrote.
2. If there is no brief yet, generate one from the README, start scripts, dependency manifests, test commands, and directory layout.
3. Leave a dedicated **Agent conventions** section in `AGENTS.md`. You can add your own rules there (coding style, commit conventions, files not to touch, and similar). Do not invent conventions for the user; only record rules they stated, or conventions already enforced in the repo (for example existing lint rules). Leaving the section short is fine. Later edits must follow these rules, and updates to the brief must not overwrite them.
4. Then clarify the request, write a plan, and wait for confirmation before changing product code. Stay inside the confirmed plan; do not refactor or edit unrelated files along the way.
5. Accept the work by actually running the steps in the brief. If you cannot run them, say so instead of implying they passed. Record a change back into that project's `AGENTS.md` only when it will stay useful (a recurring pitfall, a changed command, or a new user-stated rule). Do not rewrite the whole brief after an everyday small change.

The brief stays project-specific: what the project is, how to start it, how the directories work, what not to touch, how to accept the work, troubleshooting, and agent conventions. Secrets, passwords, and tokens must not be written into the brief.

## 它会怎么做

1. 先读仓库里已有的 `AGENTS.md`。完整且与代码一致时不重写；缺章节或已过时则只补对应部分，并保留你自己写的规范。
2. 若还没有说明书，就根据 README、启动脚本、依赖清单、测试命令和目录结构生成一份。
3. 说明书里会保留 **AI 行为规范** 一节。你可以在这里补充编码习惯、提交约定、哪些文件不能动等规则。不要替你编造规范，只记录你明确说过的，或仓库里已经在执行的约定（例如现有 lint 规则）；这一节很短也可以。之后改代码必须遵守，更新说明书时也不能覆盖它们。
4. 再澄清需求、写出改动计划，等你确认后才改业务代码。严格按已确认的计划改，不要顺便重构或改无关文件。
5. 按说明书里的步骤真正跑一遍来验收；如果跑不了，就如实说明，不要暗示已经通过。只有会长期有效的内容（还会再遇到的坑、已变化的命令，或你新定的规则）才补回该项目的 `AGENTS.md`，日常小改不要顺手重写整份说明书。

## Repository layout

```text
skills/project-agents-md/SKILL.md
README.md
LICENSE
```

## License

[MIT](./LICENSE)
