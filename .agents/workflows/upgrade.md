---
description: Upgrades AI Docs in an existing project: refreshes native bridge in-place, syncs wrappers, verifies directory structure, and runs /agent-sync.
---

## /upgrade

Idempotent and safe: never touches user tasks, journals, ADRs, or project code.

### 1. Identify Agent & Native File

Identify current agent and its auto-loaded instructions file:
- **Claude Code**: `CLAUDE.md` (supports `@path` imports)
- **Gemini CLI**: `GEMINI.md` (supports `@path` imports)
- **Codex / OpenCode / AGENTS.md tools**: `AGENTS.md`
- **Cursor**: `.cursor/rules/ai-docs.mdc` (`alwaysApply: true` frontmatter)
- **Windsurf**: `.windsurf/rules/ai-docs.md` (`trigger: always_on` frontmatter)
- **GitHub Copilot**: `.github/copilot-instructions.md`
- **Other**: Check tool conventions or ask user.

### 2. Ensure Developer Handle

Check `.agents/.local-handle`, bridge `Developer handle:`, or `git config --local ai-docs.handle`:
- **Missing**: Run `install.md` Step 2 (prompt nick/handle, collision check, persist to gitignored `.agents/.local-handle`, scaffold `_docs/tasks/<handle>/`).
- **Present**: Ensure `.agents/.local-handle` (gitignored) contains `<handle>`.

### 3. In-Place Bridge Update

Read the native instructions file:
1. Locate markers: `<!-- AI_DOCS_BRIDGE_START -->` ... `<!-- AI_DOCS_BRIDGE_END -->`.
2. Get latest bridge template from `.agents/workflows/install.md` (Step 4).
3. If bridge exists:
   - Preserve existing `Installed for:` agents and append `<agent-id>`.
   - Set `Developer handle: <handle>`.
   - Replace **strictly the content between the markers**. Never touch content outside.
4. If bridge is missing: append the bridge block (with `Developer handle: <handle>`) to the end of the file.

### 4. Sync Command & Skill Wrappers

If the agent supports native folders (e.g. Claude Code `.claude/`):
- **Commands**: For each `.agents/workflows/*.md`, create/refresh a thin wrapper with `<!-- AI_DOCS_WRAPPER -->` (see `install.md` Step 5). Remove wrappers with this marker if source workflow was deleted.
- **Skills**: For each `.agents/skills/*/SKILL.md`, create/refresh thin wrapper carrying `<!-- AI_DOCS_WRAPPER -->`. Remove orphaned wrappers.

### 5. Verify & Bootstrap Directories

Ensure standard folders exist under `_docs/` (create with `.gitkeep` and `index.md` if missing):
- `_docs/tasks/<handle>/` (`index.md`, `briefs/`, `plans/`)
- `_docs/modules/`
- `_docs/guides/`
- `_docs/arch/`
- `_docs/spec/`
- `_docs/journal/`

Ensure `_docs/tasks/index.md` registers `<handle>/` under a `# Subdirectories` heading (preserving any existing `briefs/` and `plans/` links if present).

### 6. Refresh Shared Brain (`agent.md`)

If `agent.md` exists, run `.agents/workflows/agent-sync.md` to refresh content above the `<!-- AGENT_SYNC_BOUNDARY -->` marker.

### 7. Report

Output summary:
- Developer handle: `<handle>` (verified or newly onboarded).
- Native bridge updated in `<file>`.
- Wrappers: [N] refreshed, [N] added, [N] removed.
- Directories: verified [N] folders.
- `agent.md` synced.
