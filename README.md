# ThesisProject_skills

面向 **Spring Boot + Vue 毕设/课设** 的 Claude Code Skills 集合。  
安装到本机 `~/.claude/skills/` 后，用自然语言或 `/skill-name` 触发。

## Skills

| 目录 | 名称 | 用途 |
|------|------|------|
| [`grad-deliverables/`](./grad-deliverables) | 上交文档包 | 功能模块图、组件关系图、ER/时序、详细设计报告补全、测试报告 → 输出到「项目需要上交的文档」 |
| [`project-resume/`](./project-resume) | 跨会话续作 | 读/写 `CURRENT_PROGRESS.md`，执行队列中的下一步，结束时给出下句开场白 |
| [`sb-vue-role-module/`](./sb-vue-role-module) | 多角色业务模块 | 个人中心 CRUD、后台用户管理/启用禁用、Excel 导出、站内信小红点、角色资源归属 |

## 安装

### 方式 A：整仓克隆到 skills 目录

```bash
# Windows Git Bash 示例
git clone https://github.com/2997247424zj-arch/ThesisProject_skills.git /tmp/ThesisProject_skills
cp -r /tmp/ThesisProject_skills/grad-deliverables       /tmp/ThesisProject_skills/project-resume       /tmp/ThesisProject_skills/sb-vue-role-module       ~/.claude/skills/
```

### 方式 B：只拷某一个

```bash
cp -r grad-deliverables ~/.claude/skills/
```

每个 skill 只需目录内有 `SKILL.md`（YAML frontmatter + 正文）。

## 使用示例

```text
/project-resume
/project-resume checkpoint

/sb-vue-role-module 个人中心 --roles=farmer,buyer,expert,bank
/sb-vue-role-module 用户管理

/grad-deliverables 组件关系图
/grad-deliverables 全套
```

也可直接说中文触发词，例如：「继续上次」「生成组件关系图并放到项目需要上交的文档」「给农户买家加个人中心」。

## 约定

- 角色码统一 **英文小写**（`farmer` / `buyer` / `expert` / `bank` / `admin`）
- 画图不依赖 Visio MCP：优先 Mermaid / draw.io / PNG
- DOCX 排版可与本机 `doc` skill（python-docx）组合使用
- 长任务用 `project-resume` 做唯一进度源：`CURRENT_PROGRESS.md`

## 目录结构

```text
ThesisProject_skills/
├── README.md
├── grad-deliverables/SKILL.md
├── project-resume/SKILL.md
└── sb-vue-role-module/SKILL.md
```

## License

MIT（与各 `SKILL.md` frontmatter 一致）
