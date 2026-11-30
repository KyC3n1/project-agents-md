# project-agents-md

中文名：项目说明书开工

这是一份 [Agent Skills](https://github.com/agentskills/agentskills) 格式的技能：让 AI 根据当前仓库的真实代码，生成或补全根目录的 `AGENTS.md` 项目说明书，再按「先出计划、你确认后再改代码」的节奏开工。

This is an Agent Skill that inspects a real codebase, generates or completes a root `AGENTS.md` brief, and only changes code after the user confirms a plan.

## 安装

```bash
npx skills add KyC3n1/project-agents-md
```

或使用 GitHub CLI：

```bash
gh skill install KyC3n1/project-agents-md --agent cursor
```

也可以把 `skills/project-agents-md/` 复制到用户级技能目录，例如：

```bash
cp -R skills/project-agents-md ~/.cursor/skills/project-agents-md
```

安装后，在对话里用 `/` 或 `@` 唤起 `project-agents-md`，并告诉助手是哪个仓库、这次要改什么。

## 它会怎么做

1. 先读仓库里已有的 `AGENTS.md`。完整且与代码一致时不重写；缺章节或已过时则只补对应部分。
2. 若还没有说明书，就根据 README、启动脚本、依赖清单、测试命令和目录结构生成一份。
3. 再澄清需求、写出改动计划，等你确认后才改业务代码。
4. 按说明书里的步骤验收，并把新踩到的坑补回该项目的 `AGENTS.md`。

说明书只写项目特有信息：项目是做什么的、怎么启动、目录怎么走、不能动什么、怎么验收、常见问题。密钥、密码和 token 不会写入说明书。

## 仓库结构

```text
skills/project-agents-md/SKILL.md
README.md
LICENSE
```

## 许可证

[MIT](./LICENSE)
