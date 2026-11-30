---
name: project-agents-md
description: "Use when starting AI-assisted work in a repository, opening a new project, or switching to a repo that has no (or an incomplete) AGENTS.md. Inspect the real codebase, generate or complete a root AGENTS.md, then follow plan-first and change-after-confirm. Do not use for ordinary code changes once a valid AGENTS.md already exists, or for Q&A that does not change the repo."
license: MIT
---

# Project brief kickoff

Prepare a root `AGENTS.md` for the current repository, then handle the user's request with the shared development loop. Do not invent a second workflow.

## When to use this skill — and when not to

Use this skill when:

- The repository has no `AGENTS.md`, or the brief is incomplete, outdated, or inconsistent with the real code
- The user is starting a new project, or switching to a repo that still needs a brief
- The user explicitly asks to generate or refresh `AGENTS.md`

Once a complete, still-accurate `AGENTS.md` is in place at the repo root, do **not** invoke this skill again for ordinary code changes. On later edits, read and follow that file, including any agent conventions the user added. Come back to this skill only if the brief is missing or stale, or the user asks to update it.

After the brief is in place, `AGENTS.md` is the source of truth for everyday work. This skill only generates or refreshes the brief. If this skill and the project's `AGENTS.md` disagree, follow `AGENTS.md`, including the user's conventions.

## Read first, then decide whether to rewrite

- If a complete `AGENTS.md` already exists at the repo root (including the required sections below), read it and do not rewrite it.
- If it exists but is missing sections, has outdated commands, or no longer matches the code, update only the parts that need it and keep what is still correct.
- Preserve any user-written agent conventions and other custom corrections verbatim. Never overwrite or delete them.
- If the repo already has `CLAUDE.md`, `.github/copilot-instructions.md`, or similar files, you may use them as references, but `AGENTS.md` at the repo root is the brief for this workflow. Do not copy their contents into a second, parallel process.

## Generate or complete AGENTS.md

Write only from the current repository's real files. Do not copy content from another project, and do not invent unverified start commands, ports, environment variable values, or deploy status.

Read first: the README, start scripts, dependency manifests (such as `package.json`, `pyproject.toml`, `requirements.txt`), test commands, `.env.example` (record variable names only), the directory layout, and existing CI or deploy scripts. If you have not actually run the app locally or checked the live site, write "not verified in this pass" instead of stating that it works.

Write `AGENTS.md` in the project's primary working language and place it at the repository root. Keep the structure fixed and fill in project-specific content:

1. **What this project is**: One-sentence purpose, stack and versions, and the main way it runs.
2. **How to start**: Copy-pasteable commands from the repo root (create or activate the environment, install dependencies, start the app, run tests). Put commands first. Use real commands, not vague prose.
3. **How the directories work**: Key directories and their roles. List only what you need when changing code; do not inventory every file.
4. **What not to touch**: Hard constraints, such as never committing secrets, not changing unrelated modules, not bypassing checks, and not breaking other sites on a shared host when deploying. Record environment variable names only — never secret values, passwords, hashes, or contents of `.env`.
5. **How to accept the work**: Concrete steps that must be done after a change (start the app, key pages or APIs, test commands, expected results).
6. **Troubleshooting**: Startup failures, API errors, environment variable names, and where logs live. Include only problems this project actually has; do not invent entries.
7. **Agent conventions**: A dedicated section the user can extend with rules the AI must follow in this project, such as coding style, commit conventions, files or directories not to touch, and review preferences. When creating a new brief, keep this section even if it is short, and note that the user may add rules here. Do not invent conventions on the user's behalf. Only record rules the user explicitly stated, or conventions already enforced in the repo (for example existing lint or format rules). Leaving the section short or nearly empty is fine. When updating an existing brief, preserve all user-written conventions verbatim; never overwrite or drop them. Later code changes must follow those rules.
8. **Exceptions (optional)**: Add one item only when this project has a truly unique process, such as a special deploy path. Do not turn that into a second workflow.

At the top, you may add one or two sentences reminding the reader to clarify goals and boundaries, write a plan and wait for confirmation, then change code; after acceptance, record new pitfalls back into this file. Once the brief is in place and still valid, later everyday code changes should follow this file — this skill does not need to be invoked again.

After writing it, put `AGENTS.md` at the repository root (commit or open a pull request using the assistant's usual repo workflow). Do not leave it only in the chat.

## Then handle the request

After the brief is ready, work on the user's request:

1. Clarify goals and boundaries (what to change, what not to change, and what counts as done).
2. Write a change plan and wait for the user to confirm it. Do not change product code before confirmation.
3. Follow only the confirmed plan. Change only the files it covers. Do not refactor, reformat, or edit unrelated files along the way.
4. Actually run the acceptance steps in the brief, locally or in the way the repo already specifies. Do not claim the work is done until those steps have been run. If you cannot run them, say so clearly instead of implying they passed.
5. Record a change back into this project's `AGENTS.md` only when it will stay useful: a new pitfall that is likely to recur, a command that changed, or a rule the user just set. Do not rewrite the whole brief as a side effect of an everyday small change. Do not write a second workflow, and do not alter conventions the user already wrote.

If the user has not given a specific request yet, stop after generating or completing the brief, tell them where it is and how to use it, and wait.

## Notes

- Never write secrets, passwords, tokens, or password hashes into `AGENTS.md`.
- Do not copy the shared loop into every project brief at length. Keep the brief thin and project-specific.
- After the brief is in place, everyday code changes follow `AGENTS.md`. This skill is not a required step on every later edit. If this skill and `AGENTS.md` disagree, follow `AGENTS.md`.
