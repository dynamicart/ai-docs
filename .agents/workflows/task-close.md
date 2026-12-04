---
description: Closes a TASK file, verifies with user, updates tracking/board, and offers relevant sync commands.
---

## Documentation Workflow

Apply **Documentation Workflow Skill** closing rules.

### /task-close [TASK-<HANDLE>-NNN | TASK-NNN]

Close the active task.

#### 1. Execution Steps

1. **Locate Task**: Identify active `_docs/tasks/<handle>/TASK-<HANDLE>-NNN_slug.md` (or legacy `_docs/tasks/TASK-NNN_slug.md`).
2. **Update Content**:
   - Set frontmatter: `status: "done"`, `completed: <YYYY-MM-DD>`.
   - Complete `Result`, `Implementation` (crisp `Key Changes`, no duplication with `Approach / Plan`), and telegraphic `Agent summary`.
3. **Decisions (ADR)**: If an architectural/stack/trade-off decision was made, update `_docs/DECISIONS-LOG.md` (`accepted` | `deprecated` | `superseded`).
4. **Human Verification Gate**: Ask user for explicit confirmation before finalizing close.
   - On confirmation, append to frontmatter: `verified: [{ by: "human:<username>", at: "<ISO8601>" }]`.
   - Never self-verify on agent authority.
5. **Bookkeeping**:
   - Move task entry in `_docs/tasks/<handle>/index.md` (or `_docs/tasks/index.md` for legacy tasks) from "Active" to "Done".
   - Append to `_docs/log.md`: `**Close**: TASK-<HANDLE>-NNN closed.` (with bundle-relative link).
   - Run `/board-sync` to update `_docs/BOARD.md`.
6. **Follow-up & Maintenance Offers**:
   - If open questions remain, propose a follow-up task.
   - Offer `/project-sync` to refresh `PROJECT-OVERVIEW.md` and `_docs/index.md` (never write dynamic status to `agent.md`).
   - Offer `/agent-sync` only if *stable* facts changed (stack, directory layout, conventions).
   - If understanding a code unit required disproportionate discovery effort, propose `/module-sync <module-name>` with a 1-sentence seed.
   - If the task changed user-facing UI, workflows, CLI/API behavior, or visible statuses, propose `/guide-sync <guide-slug>` with a 1-sentence seed.

### /task-close with-journal [TASK-NNN]

1. Run `/journal-distill`.
2. Link the generated JOURNAL in the TASK file.
3. Execute standard `/task-close` steps above.
