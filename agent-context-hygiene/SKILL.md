---
name: agent-context-hygiene
description: "Proactive context window management — observation masking, just-in-time retrieval, and tool scoping to prevent context rot. Based on research showing 30%+ performance degradation when key content sits mid-window."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [context-management, performance, harness, agent-engineering, token-efficiency]
    source: "Synthesized from 'Anatomy of an Agent Harness' + Lost in the Middle research + production experience"
---

# Agent Context Hygiene

Your context window is a scarce resource. The "Lost in the Middle" research (Stanford, 2023) showed **30%+ performance degradation** when key content sits in the middle of a long context. Even million-token windows suffer from instruction-following degradation as context grows.

Context hygiene is not about compression (that's reactive, triggered at limits). It's about **proactive discipline** — keeping the context lean and high-signal from the start.

## The Five Hygiene Rules

### Rule 1: Read Smaller Chunks (Just-in-Time Retrieval)

Don't load full files into context. Use the minimum retrieval that answers your question.

| Don't | Do |
|-------|----|
| `read_file` entire 2000-line file | `read_file` with offset/limit for the relevant section |
| `cat` a whole directory listing | `search_files` with a pattern to find specific files |
| `grep` without context flags | `search_files` with `context: 3` for surrounding lines |
| Loading a full JSON response | Parse and extract just the fields you need |

**The principle**: every token that enters context should earn its keep. If you loaded 2000 lines to read 20, 1980 tokens are pollution.

### Rule 2: Use search_files, Not Browse

When looking for something specific, search for it. Don't browse.

**Bad:**
```
terminal: ls -la /etc/nginx/
read_file: /etc/nginx/nginx.conf (full file)
read_file: /etc/nginx/sites-enabled/default (full file)
```

**Good:**
```
search_files: pattern="server_name.*example" path="/etc/nginx" target="content"
```

One tool call instead of three. Less context consumed. More targeted result.

### Rule 3: Verify, Then Summarize

After verifying a change, summarize the verification result instead of keeping the full output.

**Bad** (keeps 50 lines of docker logs in context):
```
terminal: docker logs myapp --tail 50
[...50 lines of output stored in context...]
```

**Good** (captures the signal, drops the noise):
```
terminal: docker logs myapp --tail 50 2>&1 | tail -5
→ "Server started on port 3000"  ← this is all I need
```

### Rule 4: Scope Tools to the Current Task

The article cites Vercel removing 80% of tools and getting better results. More tools in context = worse tool selection.

**When auditing**: load only cyber-specialist skills. Disable image_gen, spotify, homeassistant.
**When coding**: load only software-development tools. Disable discord, feishu, social-media.
**When researching**: load only web + research tools. Disable terminal, file (unless needed).

In Hermes, use `toolsets` parameter when delegating, or `/toolsets` in chat to slim down.

### Rule 5: Position Important Content at the Edges

The "Lost in the Middle" finding: LLMs retrieve information from the **beginning** and **end** of context much better than the middle.

- **System prompt** (beginning) → always high-signal, well-positioned
- **Current task** (end) → naturally at the attention peak
- **Middle context** → where old tool outputs go to die

**Practical implications:**
- Don't hoard tool outputs from 10+ turns ago — they're in the attention dead zone
- When context is getting long, earlier results should be summarized, not kept verbatim
- If you need to reference a result from turn 5 during turn 20, re-fetch it rather than hoping the LLM remembers it from mid-context

## Observation Masking

Inspired by JetBrains' Junie: hide old tool outputs while keeping tool calls visible.

In practice, you can't literally mask context mid-conversation (Hermes doesn't support that yet). But you can achieve the same effect by discipline:

1. **Never `cat` what you don't need**: If you're checking one line, read one line.
2. **Crop terminal output**: `| tail -5`, `| head -3`, `| grep -c` — get the signal, not the stream.
3. **Summarize after verification**: Once you've verified a change, the verification output is no longer needed. The next time you reference it, say "verified: change landed correctly" not the 20-line diff.

## The ACON Principle

The ACON research showed **26-54% token reduction while preserving 95%+ accuracy** by prioritizing reasoning traces over raw tool outputs.

Translation: the agent's reasoning and decisions matter more than the raw data that fed them. When context is tight:
- Keep: your analysis, decisions, architecture choices
- Drop: command output, file contents you've already processed, search results you've already acted on

## Context Budget Awareness

For every tool call, mentally estimate: "how many tokens will this add to my context?"

| Action | Token cost | Signal density |
|--------|-----------|---------------|
| `search_files` with specific pattern | Low | High |
| `read_file` with offset/limit | Low | High |
| `read_file` entire 500-line file | Medium | Low (mostly noise) |
| `terminal` with piped output | Low | High |
| `terminal` raw output (e.g., docker logs) | High | Low |
| `browser_snapshot` | Medium | High |
| `browser_snapshot full=true` | High | Medium |

When you're deep in a session and context is getting long, switch to the most token-efficient retrieval methods. Prefer `search_files` over `read_file`. Prefer `terminal | grep` over raw `terminal`.

## Integration With Other Skills

- **agent-verification-loops**: Verification adds tokens. After verification, summarize the result — don't keep the full verification output.
- **agent-error-classification**: Full error traces are expensive. Once classified, summarize: "Tier 2 error: wrong port, corrected to 8443" instead of the 30-line stack trace.
- **agent-ralph-loop**: PROGRESS.md is a compressed representation of context. When context rolls over, PROGRESS.md survives with the high-signal summary.

## Anti-Patterns

- **Loading "just to check"**: If you're not sure whether you need a file, use `search_files` to check for patterns first. Don't `read_file` the whole thing on a hunch.
- **Keeping debug output**: Verbose logging, debug mode output, and help text are useful for one turn. After that, they're pollution. Summarize what you learned and move on.
- **Redundant retrieval**: If you already read a file 5 turns ago and haven't changed it, don't re-read it. Reference what you learned. Only re-read if the file may have changed.
- **Over-compression**: Don't compress so aggressively that you lose the ability to verify. A result like "verified: works" is too compressed if you can't explain *what* works. Balance brevity with reproducibility.