---
trigger: always_on
---

## AI-Driven Code & Docs Style Guide

Rules for project coding, code documentation, and maintenance routines. Goal: sustainability and AI-based searchability.

### 1. Coding & Inline Documentation

- **Style:** K&R (Kernighan & Ritchie) style.
- **Modularity:** Strive for modularity and reusability where appropriate.
- **"Why, not What":** Code describes what it does; comments explain why (business logic, constraints, workarounds).
- **File Header:** Mandatory on new or significantly modified files:
  ```
  /**
   * @file [Filename]
   * @description [1-sentence summary of the function]
   * @context [Module name, callers]
   */
  ```
- **Function Documentation:** Use standard blocks for complex functions (`@param`, `@returns`, `@throws`).
- **Visuals:** Use Mermaid.js diagrams where text or system flow is complex.
- **Decisions:** Record major architectural decisions as ADR-NNN in `_docs/DECISIONS-LOG.md`.

### 2. Knowledge Bundle & OKF Conformance

- `_docs/` is an OKF v0.2 knowledge bundle (`tasks/`, `journal/`, `arch/`, `modules/`, `guides/`, `spec/`).
- **Links:** Use bundle-relative markdown links (`[Title](/tasks/TASK-NNN_slug.md)`), never `[[wikilinks]]`.
- **Frontmatter:** Every concept frontmatter must include a `type` field (`Task`, `Journal`, `Module`, etc.).
- **Conciseness & Audience Density:**
  - *Agent-first* (`modules/*.md`, `arch/*.md`, `Agent Summary`): telegraphic style, compact lists/tables, zero filler; link reference files instead of long tutorial code blocks.
  - *Human + agent* (`PLAN`, `TASK`, `Journal`): crisp, direct prose without cross-section repetition.
  - *User / Product-facing* (`guides/*.md`): clear, jargon-free, code-free prose suitable for end-users/admins and direct in-app help embedding.
  - *Raw inputs* (`BRIEF`): preserve original user specification/SQL verbatim.
- Detailed schemas, validation, and file rules live in the **Documentation Workflow Skill** (`.agents/skills/documentation/SKILL.md`).

### 3. End-of-Task Maintenance Routine

At the end of a task, offer appropriate closing actions:
- `/task-close` to archive the task and update board/log.
- `/journal-distill` to capture and close the session.
- `/project-sync` if project status moved (tasks, decisions, recent changes).
- `/arch-sync` if architectural specs, stack, routes, or schemas changed.
- `/agent-sync` only if stable facts changed (tech stack, layout, global conventions).

#### Exploration-Cost Trigger (`/module-sync`)
If understanding a code unit required disproportionate discovery effort that will be needed in future tasks, propose `/module-sync <module-name>` at the end of the task:
- **Proposal only:** Never run `/module-sync` automatically; it requires human invocation.
- **Seed sentence:** Name the module and explain in one sentence the expensive invariant or convention worth persisting.
- **Not for one-offs:** Do not propose it for a throwaway lookup, nor if an existing `arch/*.md` or `modules/*.md` file already covers it — check first.
- **No module file yet:** Say so; `/module-sync` will offer to create one from `MODULE-template.md`.
- **Once per module:** One proposal per module, at the end of the task — not mid-work, and not repeated for the same module in the same session.

#### User-Facing Change Trigger (`/guide-sync`)
If the task modified UI screens, user/admin workflows, public CLI/API behavior, or user-visible statuses/messages, propose `/guide-sync <guide-slug>` at the end of the task:
- **Proposal only:** Never run `/guide-sync` automatically; it requires human invocation.
- **Seed sentence:** Name the guide (or target `surface`) and state in one sentence what user-visible behavior changed.
- **Skip internal-only work:** Do not propose it for pure refactors, internal bugfixes, or test/infra changes with no user-visible impact.
