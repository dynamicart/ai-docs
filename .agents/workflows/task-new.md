---
description: Creates a new TASK file in `_docs/tasks/` from template, brief, or journal, and updates tracking.
---

## Documentation Workflow

Apply **Documentation Workflow Skill** rules and `_docs/_templates/TASK-template.md`.

### /task-new [title]

Creates a new TASK file without asking back.

#### 1. Execution Steps

1. Read `_docs/_templates/TASK-template.md`.
2. Resolve `<handle>` and next `TASK-<HANDLE>-NNN` per **Documentation Workflow Skill** §2 (scaffold `_docs/tasks/<handle>/` if missing). Path: `_docs/tasks/<handle>/TASK-<HANDLE>-NNN_slug.md`.
3. Set frontmatter: `type: Task`, `id: TASK-<HANDLE>-NNN`, `assignee: "<handle>"`, `status: "planning"`, `date: <YYYY-MM-DD>`, `title: [title]`, `generated: { by: "agent:<agent-id>", at: "<ISO8601>" }`.
4. Draft concise Goal and Context from session context (avoid verbose prose; keep `Decisions` in template format).
5. **Auto-link Planning References** (bundle-relative links, never wikilinks):
   - If brief exists (`_docs/tasks/<handle>/briefs/BRIEF-<HANDLE>-NNN.md`): link in `Planning Reference`, align Goal & Acceptance Criteria.
   - If plan exists (`_docs/tasks/<handle>/plans/PLAN-<HANDLE>-NNN.md`): link in `Planning Reference`, copy High-Level Milestones into `Approach / Plan` checklist (keep file/method details for `Key Changes`).
6. Update `_docs/tasks/<handle>/index.md` (add under "Active"; if `<handle>/` was newly created, also add `<handle>/` under Subdirectories in `_docs/tasks/index.md`) and append `_docs/log.md` entry.
7. Run `/board-sync` to refresh `_docs/BOARD.md`.
8. Output created filename.

### /task-new from-brief [brief-file]

1. Read brief file (e.g. `_docs/tasks/<handle>/briefs/BRIEF-<HANDLE>-NNN.md` or user path).
2. Extract title, goal, context, acceptance criteria.
3. Reuse existing brief `task_id` or assign next `TASK-<HANDLE>-NNN` and update brief frontmatter.
4. Link brief in `Planning Reference`. If matching plan exists, link it and import milestones into `Approach / Plan`.
5. Complete standard steps 6–8 above.

### /task-new from-journal [journal-file]

1. Read referenced JOURNAL file.
2. Populate Goal and Plan from journal's next steps/decisions.
3. Link journal in `journals` frontmatter and `Planning Reference`.
4. Complete standard steps 6–8 above.
