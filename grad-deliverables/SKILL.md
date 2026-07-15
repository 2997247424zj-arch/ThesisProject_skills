---
name: grad-deliverables
description: >
  Produce graduation/course deliverables for Chinese Spring Boot + Vue projects:
  module structure diagrams, component/ER/sequence diagrams, detailed design
  report sections, test reports, and drop them into the project's
  「项目需要上交的文档」 folder. Use when the user says 上交文档, 详细设计,
  组件关系图, 功能模块结构图, 测试报告, 需要上交, ER/时序/架构图, or asks
  to fill missing sections of a design/spec DOCX from the live codebase.
argument-hint: "[模块图|组件关系图|ER|时序|详细设计|测试报告|全套]"
license: MIT
---

# grad-deliverables

Turn the **running codebase** into **交得上去的文档包**. Code is the source of truth; templates are fill-in targets, not fiction generators.

## When to run

- User asks for any 上交物: 功能模块结构图 / 组件关系图 / 类图 / ER / 时序 / 架构图 / 详细设计报告 / 测试报告 / 需求规格补全
- User points at a DOCX/DOC template and says "补缺失" / "按这个写"
- User names an output dir like `项目需要上交的文档`

Do **not** run for pure feature coding with no document request.

## Locate paths (do this first)

From the workspace / git root, resolve:

| Role | Candidates (first hit wins) |
|------|-----------------------------|
| Source root | `项目源码/` or cwd if it already has `项目前端`+`项目后端` |
| Frontend | `项目前端/`, `frontend/`, `*/src/views` |
| Backend | `项目后端/`, `backend/`, `*/src/main/java` |
| Deliverables out | sibling `项目需要上交的文档/`, else `output/doc/`, else create `项目需要上交的文档/` next to source root |
| Templates | same deliverables dir, or user-attached `.doc`/`.docx` |
| Scratch | `tmp/docs/` under source root (never dump intermediates into 上交 dir) |

Windows: Python = `"/c/Program Files/python/python"`. Paths with Chinese chars → scripts UTF-8 + `sys.stdout.reconfigure(encoding="utf-8")`.

## Args → work list

Parse `$ARGUMENTS` (Chinese aliases OK):

| Arg tokens | Produce |
|------------|---------|
| `模块图` / `功能模块` | 功能模块结构图 |
| `组件` / `组件关系` | 前端组件关系图 (+ 可选后端包图) |
| `ER` / `数据库` | ER 图 from entities / SQL / mapper |
| `时序` | 1–3 key user flows as sequence diagrams |
| `架构` | 系统分层/部署简图 |
| `详细设计` | Fill 详细设计报告 gaps from code |
| `测试报告` | Smoke test notes + screenshots if app runnable |
| `全套` / empty | 模块图 + 组件关系 + ER + 时序 + 详细设计要点清单 |

Default when arg empty and user said only "上交文档": treat as `全套` but **skip** rewriting a DOCX the user did not name.

## Workflow

### 1. Inventory (read-only, fast)

- List top-level modules: backend packages under `module/` / `controller/`, frontend `views/` + `router`.
- Extract roles from enums / `routeRoles` / security config (normalize to lowercase English: `farmer|buyer|expert|bank|admin|...`).
- Extract main entities (Java `@TableName` / entity classes, or SQL).
- Note existing docs in deliverables dir — **do not overwrite** a user-authored file without reading it first; write `*-补全.docx` or update only clearly empty sections.

### 2. Diagrams (prefer simple durable formats)

**Do not** depend on Visio MCP (removed). Prefer in order:

1. **Mermaid** source in `tmp/docs/*.mmd` + render to PNG if `mmdc` / available renderer exists
2. **draw.io XML** (`.drawio`) if user explicitly wants editable diagrams
3. **ASCII/Mermaid embedded in Markdown** as last resort, still copy a PNG/PDF into 上交 dir when possible

Diagram content rules:

- Labels in **Chinese** if the project UI/docs are Chinese; keep code identifiers in English in parentheses when useful.
- Only modules/classes that **exist in repo**. No invented "微服务网关" if it's a monolith.
- 功能模块图: tree by role × feature (管理端 / 农户 / 买家 / …).
- 组件关系图: Vue views/components + key stores/api modules; arrows = import or route parent.
- ER: entities + FK-ish relations from fields (`xxxId`) / mapper joins; mark guessed relations as dashed.
- 时序: pick real endpoints from controllers (login, place order, apply finance, etc.).

### 3. DOCX / 详细设计

- If user attaches or path-points a template: use the `doc` skill (`python-docx`) to open it, list missing/placeholder sections, fill from inventory.
- Style: match template fonts/headings; don't restyle the whole book.
- Every filled claim should be traceable to a file path (put `源码依据: path` in an appendix or comment run if the template allows).
- Never paste huge code dumps into the report — tables of 模块/接口/类名 enough.

### 4. 测试报告 (only if requested or `全套` and app can start)

- Prefer existing project verify memory / `npm run dev` + backend health.
- Record: environment, roles tested, pass/fail, screenshot paths under `tmp/` then copy finals into 上交 dir.
- If services aren't up: write a **静态走查** section from code paths, label it clearly — don't fake runtime results.

### 5. Drop & report

Copy finals into deliverables dir with stable names, e.g.:

```
功能模块结构图.png
组件关系图.png
ER图.png
时序-下单.png
详细设计报告-补全.docx   # only if template work was done
```

End with a short checklist:

```
### 产出
- path1
- path2

### 依据摘要
- 角色: …
- 后端模块: …
- 前端视图: …

### 未做 / 需你确认
- …
```

## What NOT to do

- Don't reinstall or call Visio MCP.
- Don't invent business modules that aren't in code to make the diagram "look complete".
- Don't overwrite `*-周靖小组-*.doc(x)` originals blindly — read first; prefer side-by-side 补全 file or section-level edit.
- Don't start a 20-page essay when user only asked for one diagram.
- Don't put scratch mermaid/scripts into 上交 dir.

## Compose with other skills

- DOCX layout fidelity → invoke `doc`
- PDF → `pdf`
- Live UI proof for 测试报告 → project verify memory / `screenshot` / puppeteer
- After documenting new APIs that were also coded in-session → optional `api-contract-sync`
