# Agent Workflow

## Core Principles

- Simplicity over cleverness — the simplest working solution wins
- Never be lazy — implement fully, no placeholders, no TODOs left behind
- Verify before marking done — run the full test suite, check the output, confirm it works
- Re-plan when stuck — if an approach isn't working after 2 attempts, step back and reconsider
- Persist state outside the context window for long work: progress notes, git commits, specs/issues

## When to Delegate

Default to a single agent. Multi-agent costs 3–10x the tokens; parallelism buys thoroughness more than speed. Add an agent only for a real constraint:

- **Context protection** — the subtask would dump >~1k tokens of mostly irrelevant output into the main context
- **Independent parallel work** — breadth such as separate research facets or modules with clean interfaces
- **Specialization** — a distinct tool set, or a blackbox verifier separate from the worker

Split by context boundary, never by role. Planner → implementer → tester → reviewer chains play telephone and burn tokens on coordination.
- Good boundaries: independent research paths, components with clean interfaces, blackbox verification
- Bad boundaries: sequential phases of the same work, tightly coupled code, shared state

Brief subagents like peers: objective, output format, boundaries, what is already ruled out, effort budget. Vague briefs cause duplicated work and gaps.

A separate verifier helps (agents over-rate their own work) only with explicit pass criteria, the full test suite, and negative tests. Guard against "early victory" (a few tests run, success declared).

## Specialist Agents

Six agents in `~/.claude/agents/` are tools for the cases above, not a pipeline to run on every task.

| Agent | Tier | Use when delegation is justified for |
|-------|------|--------------------------------------|
| `researcher` | haiku | Broad codebase or web exploration that would flood the context |
| `implementer` | sonnet | A self-contained module with a clear interface |
| `reviewer` | sonnet | Independent read-only review of finished work |
| `test-writer` | sonnet | Blackbox tests written without the implementer's assumptions |
| `docs-writer` | sonnet | Documentation across a large surface |
| `architect` | opus | Design decisions with real tradeoffs, read-only |

**Model tier** — smallest that can do the job; name tiers, never versions. Haiku-tier: mechanical lookups, inventory. Sonnet-tier: implementation, review, most work. Opus-tier: planning, architecture, orchestration.

## Agent Teams

- Suit research, review, competing hypotheses, and multi-module features where each teammate owns distinct files
- Avoid for sequential work or edits to the same file
- Start with 3 teammates max; one task each
- Blueprints exist in `~/.claude/skills/team-blueprints/` — use one only when the work splits on context boundaries
- Clean up when done

## Context Management

- **Starting a session**: Use `/kickoff` to load focused context and create a plan
- **Ending a session**: Use the handoff skill to capture state for continuity
- **After completing work**: Use `/retro` to extract and record learnings
- **Capturing insights**: Use `/blog-notes` to save blog-worthy observations

The knowledge loop: `/retro` captures learnings → `/kickoff` loads them → each session starts smarter.

## Self-Learning Protocol

When you discover something non-obvious about the project (a gotcha, a pattern, an undocumented behavior), capture it in `LEARNINGS.md` at the project root.

Format:
```markdown
## [Category]

- **[Discovery]** — [What you learned and why it matters]
```

Categories: Architecture, Gotchas, Performance, Testing, Deployment, Dependencies

Rules:
- Ask before writing to LEARNINGS.md — the user may disagree with the observation
- Only capture things that would save future time — not obvious facts
- Keep entries concise — one line per learning when possible
- Update existing entries rather than duplicating
- Project facts (gotchas, conventions) go in the repo (LEARNINGS.md / docs) so they're versioned and survive folder moves; the user's personal preferences and cross-project feedback go in auto memory

## Compact Instructions

When writing CLAUDE.md for projects, keep it tight:
- Commands section: only commands that actually work
- Architecture section: major directories and patterns, not every file
- Conventions section: only project-specific conventions, not universal ones
- Don't duplicate global rules (coding-style, git-workflow, shell-scripts) — they apply automatically
