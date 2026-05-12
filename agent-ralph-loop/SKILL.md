---
name: agent-ralph-loop
description: "Multi-session continuity using filesystem-as-state — the pattern Anthropic uses for long-running Claude Code tasks. Create structured progress files so any session can pick up exactly where the last one left off, even across context window resets."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [persistence, multi-session, state-management, harness, agent-engineering, workflow]
    source: "Adapted from Anthropic's 'Ralph Loop' pattern (2026) + Hermes session/memory architecture"
---

# Agent Ralph Loop

Named after Anthropic's internal pattern for long-running Claude Code tasks. The Ralph Loop solves the hardest problem in multi-session agent work: **when context rolls over or a session ends, the next session starts from zero unless you left breadcrumbs.**

The filesystem is the continuity layer. Use it explicitly.

## The Core Pattern

```
┌─────────────────────────────────────────────────────┐
│                    RALPH LOOP                         │
│                                                      │
│  Session 1 (Initializer)                             │
│  ┌─────────────────────────────────┐                 │
│  │ 1. Understand the task           │                 │
│  │ 2. Create PROGRESS.md            │                 │
│  │ 3. Set up environment            │                 │
│  │ 4. Create initial commit         │                 │
│  │ 5. Work until context limit      │                 │
│  │ 6. Update PROGRESS.md           │──────────┐      │
│  └─────────────────────────────────┘           │      │
│                                                │      │
│  Session 2+ (Continuation)                     │      │
│  ┌─────────────────────────────────┐           │      │
│  │ 1. Read PROGRESS.md         ◄───┘      │
│  │ 2. Read git log (if applicable)   │             │
│  │ 3. Pick highest-priority task     │             │
│  │ 4. Work until context limit       │             │
│  │ 5. Update PROGRESS.md            │──────┐      │
│  └─────────────────────────────────┘      │      │
│                                            │      │
│  Session N (Completion)                     │      │
│  ┌─────────────────────────────────┐      │      │
│  │ 1. Read PROGRESS.md         ◄───┘      │      │
│  │ 2. Verify remaining items done  │             │
│  │ 3. Clean up & report           │             │
│  └─────────────────────────────────┘             │
└─────────────────────────────────────────────────────┘
```

## PROGRESS.md Format

Create this file at the start of any task that will take more than 5 tool calls. Place it in the project root or working directory.

```markdown
# Progress: [Task Name]

## Objective
[One sentence describing what we're building/fixing/doing]

## Status: IN-PROGRESS | BLOCKED | COMPLETE

## Architecture Decisions
- [Decision and why — these persist across sessions]

## Completed
- [x] Step 1 (verified: evidence of completion)
- [x] Step 2 (verified: evidence of completion)

## In Progress
- [ ] Step 3 (current focus, details on where we left off)

## Remaining (Priority Order)
- [ ] Step 4
- [ ] Step 5

## Blocked
- [Item] → [ blocker reason | awaiting: what's needed ]

## Failed Approaches (don't repeat)
- [Approach that didn't work and why]

## Key Files
- `path/to/file.py` — [role in the task]
- `path/to/config.yaml` — [what it controls]

## Verification Results
- [x] Step 1 verified: [how you verified]
- [x] Step 2 verified: [how you verified]
- [ ] Step 3: not yet verified
```

## When to Use the Ralph Loop

**Use it for:**
- Tasks requiring 10+ tool calls
- Tasks spanning multiple files or systems
- Deployment and configuration work
- Security audits and penetration tests
- Anything where losing context = starting over
- CTF challenges with multiple setup steps

**Don't use it for:**
- Simple lookups or single-file edits
- Tasks that complete in under 5 tool calls
- One-shot queries ("what does this error mean?")

## The Three Session Types

### Initializer Session (First Contact)

1. **Understand the task** — clarify scope, constraints, success criteria
2. **Create PROGRESS.md** — even if you think you'll finish in one session. You might not.
3. **Set up the environment** — install deps, create directories, initial git commit
4. **Work through the first few items** — complete and verify them
5. **Update PROGRESS.md** — mark completed items, note current state, record any failed approaches
6. **Save key findings to memory** — for cross-task facts that should persist beyond this project

### Continuation Session (The Workhorse)

1. **Read PROGRESS.md first** — before any other action. This is your orientation.
2. **Read git log** (if applicable) — `git log --oneline -10` to see what changed since you were last here
3. **Pick the highest-priority incomplete item** — don't skip ahead, don't repeat completed work
4. **Work until context limit or completion** — verify each step
5. **Update PROGRESS.md before session ends** — this is non-negotiable. If you're running low on context, update PROGRESS.md immediately.

### Completion Session (Wrap-Up)

1. **Read PROGRESS.md** — verify all items marked complete are actually complete
2. **Run final verification** — end-to-end test of the full flow
3. **Clean up** — remove PROGRESS.md if the task is truly done, or save it as documentation
4. **Report** — summarize what was done, what was verified, any caveats

## Integration With Hermes

Hermes has built-in persistence mechanisms. The Ralph Loop complements them:

| Mechanism | Scope | Persistence | Best For |
|-----------|-------|-------------|----------|
| PROGRESS.md | Current task | File ( survives everything ) | Multi-session task state |
| Memory tool | Cross-task facts | Hermes memory store | Stable facts ( preferences, env details ) |
| Session search | Past conversations | Hermes sessions | "What did we do about X?" |
| Git commits | Code changes | Repository | Code state across sessions |
| Skills | Reusable procedures | ~/.hermes/skills/ | Proven workflows |

**Don't duplicate**: If a fact belongs in memory ( e.g., "user prefers concise responses" ), put it in memory, not PROGRESS.md. PROGRESS.md is for task-specific state.

## Anti-Patterns

- **No PROGRESS.md for complex tasks**: "I'll remember what I did" — no, you won't. Not across sessions. Not across context rollovers.
- **Stale PROGRESS.md**: If you update it at the start but never during the session, the next session picks up from stale state. Update it after every completed step.
- **Too much detail**: PROGRESS.md should be scannable in 30 seconds. Full command outputs and stack traces go in logs, not progress files.
- **Treating PROGRESS.md as read-only**: It's a living document. Add failed approaches, block changes, re-prioritize. The next session (which might be you, context-reset) will thank you.
- **Forgetting git exists**: If the project uses git, `git log --oneline` is the ultimate objective truth about what happened between sessions. Use it.