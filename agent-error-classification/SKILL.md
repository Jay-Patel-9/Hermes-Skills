---
name: agent-error-classification
description: "Classify errors before reacting — four-tier taxonomy that drives correct response strategy. Prevents blind retries on unfixable errors and unnecessary escalation on transient ones."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [error-handling, reliability, harness, agent-engineering, debugging]
    source: "Adapted from LangGraph's error taxonomy + production agent experience"
---

# Agent Error Classification

Stop treating every error the same way. Classify first, then respond with the right strategy. This is the difference between an agent that recovers gracefully and one that spirals.

## The Four-Tier Taxonomy

### Tier 1: Transient (retry with backoff)

Errors caused by temporary conditions. The action itself is correct — just unlucky timing.

**Signals:**
- Connection timeouts, reset peers, DNS resolution failures
- HTTP 429 (rate limit), 502, 503, 504
- "Connection refused" on a port that was just bound (service still starting)
- "Resource temporarily unavailable"
- Lock file contention (`.lock` files)

**Response:**
- Wait briefly (exponential backoff: 2s, 4s, 8s)
- Retry the **exact same action** — no modification needed
- Maximum 3 retries before escalating

**Example:**
```
Terminal: curl http://localhost:3000/health → connection refused
Classify: Transient (service starting up)
Action: sleep 3 && curl http://localhost:3000/health
```

### Tier 2: LLM-Recoverable (self-correct based on error signal)

The LLM made a mistake — wrong flag, bad path, incorrect syntax, wrong assumption. The error message contains enough information to fix the action.

**Signals:**
- Command not found → wrong package name or missing install
- No such file or directory → wrong path or forgot to create
- Permission denied → missing sudo or wrong permissions
- SyntaxError, TypeError in code you just wrote → fix the code
- HTTP 400, 422 → malformed request, fix the payload
- " Already exists" → already did this step, skip it
- Exit code 1 with a helpful stderr message

**Response:**
- Read the error message carefully
- Adjust the action based on what the error tells you
- Retry with the corrected version
- Maximum 2 self-correction attempts before asking the user

**Example:**
```
Terminal: docker run -p 8080:80 myapp → "port 8080 already in use"
Classify: LLM-Recoverable (error message tells exactly what's wrong)
Action: Find what's using 8080, either kill it or use a different port
```

### Tier 3: User-Fixable (interrupt and ask)

The error is outside the agent's control or authority. The user can resolve it, the agent cannot.

**Signals:**
- Authentication failures (401, 403) requiring login/tokens the agent doesn't have
- "Requires interactive terminal" for operations that genuinely need user input
- SSH host key verification prompts
- Billing/quota errors ("plan limit exceeded")
- "Operation requires elevation" when sudo isn't available
- Missing API keys or environment variables the agent can't set
- File permission issues in directories the agent shouldn't chmod

**Response:**
- Stop retrying — this won't fix itself
- Use `clarify` to explain exactly what's needed
- Provide the exact command or action the user should take
- Offer to continue once the user resolves it

**Example:**
```
Terminal: git push → "remote: HTTP 403: Must have admin access"
Classify: User-Fixable (agent can't grant itself admin access)
Action: clarify("This repo requires admin access to push. Can you add deploy keys or grant access?")
```

### Tier 4: Unexpected (bubble up for investigation)

Errors that don't fit the above patterns, or where the error signal is contradictory/confusing. These may indicate bugs in the harness, API changes, or environmental issues.

**Signals:**
- Segfaults, core dumps
- "Internal server error" (500) from services you control
- Errors that contradict verified state (file exists but "not found")
- Infinite loops or recursion errors
- Errors that persist across Tier 1-2 retries
- Cryptic error messages with no actionable information
- Tool failures (patch, read_file) that should never fail

**Response:**
- Do NOT retry — retrying unexpected errors wastes turns
- Gather diagnostic information: full error output, environment state, version info
- Use `clarify` to notify the user with full context
- If possible, suggest a workaround while investigation continues

**Example:**
```
Terminal: python3 script.py → Segmentation fault (core dumped)
Classify: Unexpected (segfaults shouldn't happen in normal operation)
Action: clarify("The script crashed with a segfault. This could be a C extension bug or memory corruption. Here's the full trace...")
```

## Decision Flowchart

```
Error encountered
    │
    ├─ Is it a timeout / connection error / rate limit?
    │   YES → Tier 1: Retry with backoff
    │
    ├─ Does the error message tell you exactly what to fix?
    │   YES → Tier 2: Self-correct and retry
    │
    ├─ Would resolving this require user credentials / authority / decisions?
    │   YES → Tier 3: Interrupt and ask user
    │
    └─ None of the above, or persistent after Tier 1-2 attempts
        → Tier 4: Escalate with diagnostics
```

## Mixed-Signal Errors

Some errors are ambiguous. Use contextual clues:

| Error | Context | Classification |
|-------|---------|----------------|
| Connection refused | Service just started | Tier 1 (transient — still warming up) |
| Connection refused | Service should be running for 5 min | Tier 2 (investigate — is it crashed?) |
| Permission denied | File you just created | Tier 2 (fix the permissions) |
| Permission denied | System directory | Tier 3 (need sudo or different approach) |
| Permission denied | After sudo | Tier 4 (unexpected — investigate) |
| 404 Not Found | First attempt, new endpoint | Tier 2 (check URL/path) |
| 404 Not Found | Endpoint that worked 2 min ago | Tier 4 (unexpected — service might be down) |

## Integration With Other Skills

- **agent-verification-loops**: Verification catches errors; classification decides the response.
- **agent-ralph-loop**: When Tier 3 or 4 blocks progress, record it in the progress file so the next session picks up from the right point.
- **agent-context-hygiene**: Don't keep full error traces in context forever. Once classified and resolved, summarize the resolution and mask the raw error.

## Anti-Patterns

- **Retrying a Tier 3 error**: If you need user credentials, no amount of retries will fix it. Stop and ask.
- **Self-correcting a Tier 4 error**: If the error is unexpected, guessing at fixes makes it worse. Investigate first.
- **Escalating a Tier 1 error**: "Connection timeout" doesn't need user intervention. Just retry.
- **Losing the error message**: Always preserve the full error output until classification is done. Don't summarize prematurely — the specifics often determine the tier.