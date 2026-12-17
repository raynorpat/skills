---
name: linear-ticket
description: >-
  Refine rough engineering thoughts, bug reports, or feature ideas into
  structured, actionable issue tickets, and create, update, or close them
  directly via the self-hosted Linear MCP server at
  https://api.plan.raynornet.xyz/mcp. Use when the user asks to create a
  ticket, file an issue, update progress/comments, or close a Linear issue.
---

# Linear Ticket

## What I do

Refine rough engineering thoughts into structured, actionable issue tickets with commit-pinned code permalinks, and create, update, or close issues directly in the self-hosted Linear instance.

## Important: Use Self-Hosted Linear MCP

**This skill creates ACTUAL issue tickets using the `linear` MCP server (`https://api.plan.raynornet.xyz/mcp`, Itsaplan).** Do not just write local markdown files — use `create_issue` from the `linear` MCP server to create real tickets.

Before creating:
1. Use `list_teams` to find the appropriate team (pass its key, name, or id).
2. Use `list_projects` to find any existing project this work belongs to or touches.
3. Use `list_issues` with a `query` (or filtered by team/project) to check for duplicates **and** to find any larger parent/umbrella issue this should live under.
4. Optionally use `list_issue_labels` to match existing labels.
5. Use `create_issue` with `team`, `title`, and the formatted ticket content as `description`, setting `project` and/or `parent` when it belongs to an existing project or larger issue (plus optional `labels`, `priority`, `state`, `assignee`, `cycle`).
6. Confirm creation by reporting the created ticket identifier (e.g., `ENG-42`), any linked project/parent, and URL back to the user.

If the `linear` MCP server is not currently available in your tool list, check that `https://api.plan.raynornet.xyz/mcp` (with `Authorization: Bearer <API_KEY>`) is configured in your agent's MCP config:

| Client | Skill Locations (Global / Project) | MCP Config (Global / Project) |
| :--- | :--- | :--- |
| **Antigravity** | `~/.agents/skills/linear-ticket/SKILL.md` / `.agents/skills/linear-ticket/SKILL.md` | `~/.gemini/config/mcp_config.json` |
| **Claude Code** | `~/.claude/skills/linear-ticket/SKILL.md` / `.claude/skills/linear-ticket/SKILL.md` | `~/.claude.json` / `.mcp.json` |
| **OpenCode** | `~/.config/opencode/skills/linear-ticket/SKILL.md` (or `~/.agents/skills/`) / `.opencode/skills/linear-ticket/SKILL.md` | `~/.config/opencode/opencode.json` / `./opencode.json` |
| **Codex** | `~/.agents/skills/linear-ticket/SKILL.md` / `.agents/skills/linear-ticket/SKILL.md` | `~/.codex/config.toml` / `.codex/config.toml` |

## Process

1. **Parse Intent** - Identify core objective, scope, and constraints.
2. **Gather Context** - Search the codebase (files, patterns, tests, reusable utilities) *or*, for non-code/generic engineering work, check relevant configs, runbooks, and existing Itsaplan docs (`list_documents` / `get_document`).
3. **Get Source Permalinks** - If working in a git repo, run `git remote get-url origin` and `git rev-parse HEAD` to build commit-pinned permalinks. For non-repo work (infra, ops, hardware, networking, research), link relevant docs, dashboards, config paths, or Itsaplan documents instead.
4. **Structure & Output** - Format the ticket using the template below.
5. **Create via Linear MCP** - Use the self-hosted Linear MCP server (`https://api.plan.raynornet.xyz/mcp`) to create the actual ticket.
6. **Flag Gaps** - Call out ambiguities, edge cases, missing considerations, and open questions.

## Linking to Existing Projects & Issues

Don't leave related work orphaned. Before calling `create_issue`, check whether the new ticket belongs inside an existing initiative:

- **Existing project**: Run `list_projects` (and `get_project` if you need to check scope/milestones). If the new issue is part of or directly touches an active project, pass `project` to `create_issue` so it rolls up under that project.
- **Parent / umbrella issue**: Run `list_issues` (by `query`, `team`, or `project`) to see if a larger tracking/epic issue already covers this area. If the new ticket is a slice or follow-up of that larger issue, pass `parent` (e.g., `"ENG-42"`) to `create_issue` to make it a sub-issue.
- **Related sibling issues**: If another issue touches the same area but isn't a parent, reference its identifier (e.g., `ENG-31`) in the ticket's **Context** section instead of forcing a parent relationship.
- **Splitting large work**: If the request spans multiple independent deliverables or workstreams, propose creating a project (`create_project`) or an umbrella parent issue with focused sub-issues instead of one monolithic ticket.
- **When unsure**: If multiple projects or parent issues could fit, ask the user before linking rather than guessing.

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

**Acceptance Criteria**
- [ ] [Verifiable outcome that defines "done"]

**Testing / Verification**
- [ ] [Test case or verification check]

**Questions**
- [ ] [Any clarifications needed before starting]
```

Notes:
- Don't include a separate "Implementation Notes" section — inline all file/function permalinks in the relevant phase.
- **Bugs & incidents**: Include **Expected vs. Actual**, **Repro steps**, and key logs/error messages in **Context** before the plan.
- **Infra, schema, or production-impacting changes**: Call out **Risk / Rollback** briefly (blast radius and how to revert) in **Context** or the affected phase.

## Updating & Closing Issues

When updating progress, commenting, or closing an existing issue via `get_issue`, `list_comments`, `update_issue`, and `create_comment`:

1. **Read before touching** - Call `get_issue` (and `list_comments` when discussion matters) so you have full context and don't repeat what's already been said.
2. **Use status types when moving state** - Team status names vary, so prefer status types with `update_issue` (`backlog`, `unstarted`, `started`, `completed`, `canceled`):
   - Starting work: `state: "started"`
   - Finished: `state: "completed"`
   - Won't do / duplicate / abandoned: `state: "canceled"`
3. **Only touch what changed** - `update_issue` updates only the fields you pass; don't overwrite unrelated fields or modify issues outside the current request.
4. **Write comments like a human teammate**:
   - Keep it to 1–3 plain, conversational sentences focused on the **outcome**, **decision**, or **what's still left** — not a commit log.
   - Skip raw file paths, code snippets, bulleted lists of edits, and robotic phrasing (no *"I have successfully completed..."*, *"Summary of changes:"*, or *"Key improvements:"*).
   - **Closing as done**: If everything in the ticket is done and nothing needs explaining, moving it to `completed` is enough — only add a short note if there's useful context, a caveat, or a follow-up the team should know about. If part of the issue was deferred, leave a brief note stating what's left and why.
   - **Closing as canceled / duplicate**: Move to `canceled` and leave a one-line reason (e.g., *"Closing as a duplicate of ENG-38."* or *"Holding off on this for now since we're replacing the billing flow next sprint."*).

Examples of good human-like comments:
- *"Got the retry logic wired up and verified against staging. Left rate-limit backoff for a separate pass since the upstream limits aren't finalized yet."*
- *"Blocked on the new webhook secret from ops — pausing this until that's provisioned."*
- *"Closing as a duplicate of ENG-19."*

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
- **Don't inflate priority** - Use Itsaplan's scale honestly (`1` urgent = outage/blocker, `2` high = near-term important, `3` medium = normal, `4` low = nice-to-have, `0`/omit when unsure).
