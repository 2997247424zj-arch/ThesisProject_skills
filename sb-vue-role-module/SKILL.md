---
name: sb-vue-role-module
description: >
  Scaffold or complete a multi-role business module on Spring Boot + Vue 3
  (personal center CRUD, admin user management, enable/disable accounts, Excel
  export, in-app notifications, role-owned resources). Enforces lowercase English
  role codes, route guards, ownership checks, and frontend-backend path parity.
  Use when the user asks for 个人中心, 角色模块, 多角色 CRUD, 用户管理, 启用禁用,
  数据导出, 消息通知/小红点, or "给 farmer/buyer/expert/bank 加xxx".
argument-hint: "[个人中心|用户管理|导出|站内信|自定义模块名] [--roles=a,b,c]"
license: MIT
---

# sb-vue-role-module

Ship a **vertical slice** (DB/entity → API → Vue page → router/menu → guard) that matches this repo's existing patterns. Optimize for course/毕设 multi-role apps, not greenfield microservices.

## Parse request

From `$ARGUMENTS` + user text:

| Intent keywords | Module preset |
|-----------------|---------------|
| 个人中心 / profile / me | `profile` — current user view/edit + password optional |
| 用户管理 / 账户 / 启用 / 禁用 | `admin-users` — admin CRUD + status toggle |
| 导出 / Excel | `export` — attach to list API with same filters |
| 消息 / 通知 / 小红点 | `notify` — publish + list + read state |
| 自己的资源 / 我的农产品/订单… | `owned-resource` — role-scoped list/edit |
| other Chinese name | custom slice; still follow conventions below |

`--roles=farmer,buyer,expert,bank` filters which roles get UI entry. If omitted, detect from code.

## Discovery (always, before writing)

Parallel scan:

1. **Roles source of truth** — enum / DB dict / `routeRoles` / Spring Security roles. Normalize display Chinese → **code = lowercase english** (`FARMER`/`farmer`/`农户` → store & compare as `farmer`).
2. **Auth pattern** — JWT header name, session store (e.g. Pinia `session`), localStorage keys.
3. **API style** — `/api/...` prefix, unified `Result<T>` wrapper fields (`code/msg/data` vs `code/message/data`), pagination shape.
4. **Frontend paths** — `src/views`, `src/api`, `src/router`, `src/stores`, layout/sidebar menu component.
5. **Backend paths** — `controller` / `service` / `mapper` / `entity` package layout; MyBatis vs JPA.
6. **Existing near-duplicates** — if `ProfileController` or `ProfileView` exists, **extend** it; don't create `Profile2`.

If discovery shows a hard conflict (two role systems), stop and fix consistency first (small dedicated commit/step), then continue.

## Conventions (non-negotiable)

1. **Role codes**: English lowercase in API + frontend route meta + DB value. Map Chinese only at UI label layer.
2. **Ownership**: any `/api/.../{id}` mutating route checks `resource.ownerId == currentUserId` (or admin). No IDOR.
3. **Validation**: `@Valid` on `@RequestBody`; frontend required fields mirror DTO.
4. **Password / secrets**: never return password hash in profile DTO (`@JsonIgnore` or dedicated VO).
5. **Enable/disable**: status change takes effect on **next authorized request** (document if JWT is stateless and needs re-login).
6. **Names**: follow local naming (`*Controller`, `*ServiceImpl`, `*Mapper`, `*View.vue`, `src/api/*.ts`) — mirror neighbors, don't invent a new layer.
7. **Menu + router together**: a page without router entry or menu is not done.

## Implementation order (one vertical slice)

```
entity/DTO → mapper/repo → service → controller → api ts → view → router/menu → guard → smoke
```

### Backend checklist per preset

**profile**

- `GET /api/user/me` (or project equivalent) returns safe profile VO
- `PUT /api/user/me` updates allowed fields only
- Optional `PUT /api/user/me/password` with old password check

**admin-users**

- Page query with filters; `PUT` status enable/disable
- Block self-disable / last-admin demotion if applicable
- Don't expose password hashes in list

**export**

- Same filters as list endpoint; stream `xlsx` or write temp file
- Cap rows; admin-only unless specified

**notify**

- Table: receiver, title, content, read flag, createdAt
- Admin/editor create → fanout or targeted
- `GET` unread count for 小红点; `PUT` mark read

**owned-resource**

- List defaults to current user scope; admin may pass `userId`
- Create sets owner from token, not from client body

### Frontend checklist

- API module functions typed loosely to local `Result` helper
- View: table/form pattern copied from nearest existing admin/list page (reuse components)
- Router `meta.roles = ['farmer', ...]` consistent with guard
- Sidebar entry visible only for allowed roles
- Empty/error/loading states match existing app chrome
- Images from backend → use project standard image component if one exists (e.g. `AppImage.vue`)

## Verify before declaring done

1. Grep new paths on both sides — or run skill `api-contract-sync`
2. Role guard: open route as wrong role → redirect/403 path works
3. Ownership: user A cannot mutate user B's id
4. If servers already running: one happy-path call (curl or UI) for GET+PUT
5. Touch `CURRENT_PROGRESS.md` only if user is mid long-run / `project-resume` is in play — don't force it

## Output to user

Short, structured:

```
### 变更
- backend: …
- frontend: …

### 路由 / 接口
- GET …
- PUT …

### 角色
- …

### 未覆盖
- …
```

No full-file dumps.

## What NOT to do

- Don't introduce a new UI framework or state library
- Don't add Redis/MQ for 小红点 unless project already has it — DB flag is enough
- Don't "顺便" rewrite auth
- Don't use Chinese pinyin as role codes (`nonghu`) when English codes already exist
- Don't create per-role copy-paste controllers when one controller + ownership/role check suffices
- Don't skip menu/router wiring

## Compose

- After endpoints settle → `api-contract-sync`
- After Java service/controller edits → `spring-boot-review` before commit
- After Vue views/stores → `vue3-review`
- Long multi-role rollout across sessions → `project-resume` checkpoints between roles
