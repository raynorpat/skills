---
name: linear-ticket
description: >-
  Refine rough engineering thoughts, bug reports, or feature ideas into
  structured, actionable issue tickets and create them directly via the
  self-hosted Linear MCP server at https://api.plan.raynornet.xyz/mcp. Use when
  the user asks to create a ticket, file an issue, or turn rough ideas into a
  tracked Linear issue.
---

# Linear Ticket

## What I do

Refine rough engineering thoughts into structured, actionable issue tickets with commit-pinned code permalinks and create them directly in the self-hosted Linear instance.

## Important: Use Self-Hosted Linear MCP

**This skill creates ACTUAL issue tickets using the `linear` MCP server (`https://api.plan.raynornet.xyz/mcp`, Itsaplan).** Do not just write local markdown files — use `create_issue` from the `linear` MCP server to create real tickets.

Before creating:
1. Use `list_teams` to find the appropriate team (pass its key, name, or id).
2. Use `list_projects` to find the relevant project (if any).
3. Use `list_issues` with a `query` to check for an existing issue so you don't file a duplicate.
4. Optionally use `list_issue_labels` to match existing labels.
5. Use `create_issue` with `team`, `title`, and the formatted ticket content as `description` (plus optional `project`, `labels`, `priority`, `state`, `assignee`, `cycle`, `parent`).
6. Confirm creation by reporting the created ticket identifier (e.g., `ENG-42`) and URL back to the user.

If the `linear` MCP server is not currently available in your tool list, check that `https://api.plan.raynornet.xyz/mcp` (with `Authorization: Bearer <API_KEY>`) is configured in your agent's MCP config:

| Client | Skill Locations (Global / Project) | MCP Config (Global / Project) |
| :--- | :--- | :--- |
| **Antigravity** | `~/.agents/skills/linear-ticket/SKILL.md` / `.agents/skills/linear-ticket/SKILL.md` | `~/.gemini/config/mcp_config.json` |
| **Claude Code** | `~/.claude/skills/linear-ticket/SKILL.md` / `.claude/skills/linear-ticket/SKILL.md` | `~/.claude.json` / `.mcp.json` |
| **OpenCode** | `~/.config/opencode/skills/linear-ticket/SKILL.md` (or `~/.agents/skills/`) / `.opencode/skills/linear-ticket/SKILL.md` | `~/.config/opencode/opencode.json` / `./opencode.json` |
| **Codex** | `~/.agents/skills/linear-ticket/SKILL.md` / `.agents/skills/linear-ticket/SKILL.md` | `~/.codex/config.toml` / `.codex/config.toml` |

## Process

1. **Parse Intent** - Identify core objective and constraints.
2. **Search Codebase** - Find relevant files, patterns, existing implementations, related tests, and reusable utilities.
3. **Get Source Permalinks** - Run `git remote get-url origin` and `git rev-parse HEAD` to build commit-pinned permalinks.
4. **Structure & Output** - Format the ticket using the template below.
5. **Create via Linear MCP** - Use the self-hosted Linear MCP server (`https://api.plan.raynornet.xyz/mcp`) to create the actual ticket.
6. **Flag Gaps** - Call out ambiguities, edge cases, missing considerations, and open questions.

## Source Permalinks

**All file and function references must be clickable commit-pinned permalinks.** Don't use raw paths.

Derive the base repository URL from `git remote get-url origin` (converting SSH URLs like `git@host:org/repo.git` to `https://host/org/repo`) and pin to `git rev-parse HEAD`:

- GitHub / Gitea / Forgejo: `[filename.ts](https://<host>/<org>/<repo>/blob/{commit_sha}/path/to/file.ts#L{line})`
- GitLab: `[filename.ts](https://<host>/<org>/<repo>/-/blob/{commit_sha}/path/to/file.ts#L{line})`

Examples:
- File: [`updateParams.ts`](https://github.com/org/repo/blob/abc123/shared/api/updateParams.ts)
- Function: [`useMyHook`](https://github.com/org/repo/blob/abc123/vite/src/hooks/useMyHook.ts#L42)
- Line range: [`EditHeader`](https://github.com/org/repo/blob/abc123/vite/src/EditHeader.tsx#L47-L70)

To find line numbers, search the file (e.g., `rg -n "export function useMyHook" path/to/file.ts` or `Select-String -Path path/to/file.ts -Pattern "export function useMyHook"`).

**Gotcha**: Use paths relative to the git root, NOT the full filesystem path. Run `git rev-parse --show-toplevel` to find the git root.

## Ticket Format

```markdown
## Summary
[One line - what needs to be done]

## Context
[Why this is needed - 2-3 sentences max]

## Plan

### Phase 1: [Phase Name]

**Why**: [Explain WHY this phase is needed and point to relevant files in the codebase]

1. [Step with specific file/function permalink]
2. [Step]

> **Design Challenge** (optional): [If there are design decisions to explore, add as a blockquote challenge within the phase - NOT as a separate phase]

---

### Phase 2: [Phase Name]

**Why**: [Context for this phase]

3. [Step]
4. [Step]

---

**Testing**
- [ ] [Test case]

**Questions**
- [ ] [Any clarifications needed before starting]
```

Note: Don't include a separate "Implementation Notes" section — all file/function references should be inlined with permalinks in the relevant phase.

## Guidelines

- **Be concise** - No fluff. Every word earns its place.
- **Use commit-pinned permalinks** - All file/function references must be clickable links, not raw paths.
- **Don't assume** - List unknowns as questions.
- **Follow patterns** - Find how similar things are done and suggest reuse.
- **Think full lifecycle** - Cover create, update, delete, and error states.
- **Each phase needs a Why** - Explain the reasoning and point to relevant codebase files.
- **No redundant phases** - Consolidate similar work into single phases.
- **Design discussions are footnotes** - Put design challenges as blockquotes within implementation phases, not as separate phases.
- **Inline references** - Don't have a separate "Implementation Notes" section; link files and functions where they're mentioned.
