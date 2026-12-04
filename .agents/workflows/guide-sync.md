---
description: Proposes creation or delta updates for a single `_docs/guides/*.md` product/help guide based on UI/CLI/API code, related modules, or a task diff. Manual invocation only; requires human approval.
---

## Documentation Workflow

Apply **Documentation Workflow Skill** rules (§13). `_docs/guides/*.md` are durable, human-facing product and help references: clear, jargon-free, **zero internal code references** (no class names, SQL tables, or file paths), suitable for direct in-app help embedding. Never run automatically.

### /guide-sync <guide-slug> [TASK-<HANDLE>-NNN | surface]

#### 1. Scope & Sources

- `guide-slug` (required): Lowercase hyphenated slug (e.g., `admin-candidates`, `cli-sync`). If `_docs/guides/<guide-slug>.md` does not exist, create it directly from `_docs/_templates/GUIDE-template.md` (no overwrite risk).
- `TASK-<HANDLE>-NNN | surface` (optional):
  - If a `TASK` ID is provided, inspect its diff and linked journal.
  - If a `surface` (e.g., route `/admin/candidates` or CLI command) is provided, inspect the corresponding template/view/controller/command files.
  - If omitted on an existing guide, inspect `surface` and `related_modules` from its frontmatter or ask the user what changed (never infer silently from a dirty working tree).

Read in order:
1. `_docs/guides/<guide-slug>.md` (if exists)
2. `_docs/_templates/GUIDE-template.md`
3. Linked `_docs/modules/*.md` listed in `related_modules`
4. Relevant UI/CLI/API source files or task diff / linked journal

#### 2. Content & Policy Rules

1. **Zero Code Leakage**: Never mention internal file paths, class/function names, SQL table/column names, or internal config keys in the guide body. Describe only what the user/admin/operator sees, inputs, triggers, and observes.
2. **Audience & Language Alignment**: Respect frontmatter `audience` (`end-user | admin | operator | integrator`) and `lang` (defaulting to the project's guide language or user prompt language).
3. **Staleness Check**: Compare `guide.updated` against `updated` of every module in `related_modules` (and `stale_after`, default 90 days since last `verified`). If any linked module is newer than the guide, flag `needs-review` before proposing updates.
4. **Per-Section Handling**:
   - **Overview / When to use**: Keep concise (1–3 sentences + bullets).
   - **Interface & Step-by-Step Usage**: Update steps, fields, buttons, and options to match current behavior.
   - **States, Statuses & Error Handling**: Document user-visible statuses, empty states, and actionable error recovery.
   - **Related Guides**: Use OKF bundle-relative links (`/guides/<other>.md`).

#### 3. Execution & Approval Rules

1. **Proposal only (existing files)**: For an existing guide, present the section-level diff in chat and never edit `_docs/guides/<guide-slug>.md` before explicit user confirmation. If the file does not exist yet, it may be created directly without waiting for approval.
2. **Verification (`verified`)**:
   - Applying a delta keeps existing `verified` frontmatter unchanged and sets `updated: <YYYY-MM-DD>`.
   - Only a full manual review of the whole guide appends `{ by: "human:<username>", at: "<ISO8601>" }`. Never self-verify.
3. **Apply on approval**: Write confirmed changes to `_docs/guides/<guide-slug>.md` and update `_docs/guides/index.md` under `# Active`, `# Draft`, or `# Deprecated`.
4. **Output**: "`guides/<guide-slug>.md` updated: [N] sections proposed, [N] approved (status: <status>)."

#### Related Files

- Template: `_docs/_templates/GUIDE-template.md`
- Index: `_docs/guides/index.md`
- Modules: `_docs/modules/*.md` (linked via `related_modules`)
