---
name: project-resume
description: >
  Cross-session resume protocol for long Spring Boot + Vue (and similar) work.
  Reads/writes CURRENT_PROGRESS.md, checks git + dev servers, executes only the
  next queued step, and ends with a paste-ready opener for the next chat. Use
  when the user says 继续, 继续上次, 接着做, 上次操作, 读 CURRENT_PROGRESS,
  总结进度新开对话, checkpoint, or starts a session clearly mid-feature.
argument-hint: "[resume|checkpoint|status|next]"
license: MIT
---

# project-resume

Your job is to make "继续" mean **one deterministic next action**, not a full re-exploration of the repo.

## Modes (`$ARGUMENTS`)

| Arg | Behavior |
|-----|----------|
| empty / `resume` / `继续` | Load state → do **exactly one** next step (or a tight bundle if steps are trivial) → write progress |
| `checkpoint` / `存档` | Do **not** implement features; only refresh `CURRENT_PROGRESS.md` + give next-chat opener |
| `status` / `进度` | Report only: done / in-progress / blocked / next |
| `next` | Same as resume but stop after planning if the next step is irreversible |

Default: `resume`.

## State file

Path priority:

1. `CURRENT_PROGRESS.md` in workspace root (often `项目源码/CURRENT_PROGRESS.md`)
2. Parent project folder if cwd is a subpackage
3. If missing on `resume`: create it after a **fast** scan (do not spend the whole turn on archaeology)

### Required sections (keep this schema stable)

```markdown
# CURRENT_PROGRESS

## Meta
- project: <name>
- updated: <ISO local time>
- branch: <git branch or unknown>
- focus: <one-line current goal>

## Done
- [x] …

## In progress
- [ ] …   <!-- at most 1–2 items -->

## Next (ordered)
1. …
2. …
3. …

## Blockers
- …

## Env notes
- frontend: path, port, start cmd, role localStorage keys if any
- backend: path, port, start cmd, profile
- accounts / test roles: …

## Decisions (do not re-litigate)
- …

## Next chat opener
> 阅读 CURRENT_PROGRESS.md，从 Next #1 继续：…
```

Rewrite in place; don't create `CURRENT_PROGRESS2.md`.

## Resume workflow

### 1. Load (parallel, cheap)

- `Read` `CURRENT_PROGRESS.md` if present
- `git status -sb` + recent `git log -5 --oneline` (if git)
- Quick port/process check only if Env notes claim servers should be up (e.g. listen on 5173/5174/8080) — don't boot stacks unless Next requires it
- If Agri-Link / similar: honor project memory for screenshot/role seeding when verification is the next step

### 2. Reconcile

- If working tree contradicts Done (e.g. files missing): move item back to Next, one-line note in Blockers
- If In progress is stale empty work: close it or redefine
- **Never** restart a finished multi-stage plan from step 1 because the user said 继续

### 3. Execute

- Take **Next #1** only (or #1+#2 if both are <~2 min mechanical fixes)
- Implement directly (global rule: act, don't only suggest)
- After code changes that touch API surfaces, optionally run `api-contract-sync` when 联调 risk is obvious
- Don't expand scope into "顺便重构"

### 4. Write back (always before ending a resume turn)

Update Done / In progress / Next / Blockers / `updated` / **Next chat opener**.

Opener must be copy-pasteable and include:

- path hint (`阅读 CURRENT_PROGRESS.md`)
- concrete Next #1 text
- any env assumption (`前后端已启动` only if you verified)

## Checkpoint-only workflow

When user is about to `/new` or says 总结进度:

1. Diff mental model vs git
2. Refresh full schema above
3. Reply with: short status (10 lines max) + the `Next chat opener` block
4. No feature coding

## What NOT to do

- Don't ignore an existing `CURRENT_PROGRESS.md` and re-survey the whole monorepo
- Don't mark work Done without evidence (file exists / command ran / screenshot path)
- Don't put secrets (tokens, DB passwords) into the progress file
- Don't create parallel trackers (`TODO.md` + `PROGRESS.md` + `STATUS.md`) — one file
- Don't run destructive git (`reset --hard`, force push) as part of resume

## Compose

- Visual verify step in Next → project frontend verify memory / `screenshot`
- Module scaffolding as Next → `sb-vue-role-module`
- Deliverable generation as Next → `grad-deliverables`
