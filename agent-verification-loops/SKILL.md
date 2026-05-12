---
name: agent-verification-loops
description: "Systematic verification after every agent action — the single highest-impact harness improvement. Separates toy demos from production agents. Based on the principle that 99% per-step success = only 90.4% end-to-end success over 10 steps."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [verification, testing, quality, reliability, harness, agent-engineering]
    source: "Synthesized from 'The Anatomy of an Agent Harness' (Akshay, 2026) + production experience"
---

# Agent Verification Loops

The most impactful harness improvement you can make. Verification separates toy demos from production agents — Boris Cherny (Claude Code creator) noted it improves quality by **2-3x**.

## The Compounding Error Problem

A 10-step process with 99% per-step success = **90.4% end-to-end success**. At 95% per-step (more realistic for LLM tool calls over 10 steps), end-to-end drops to **59.9%**. Errors compound fast. Every unverified step is a bet that compounds against you.

## The Three Verification Modes

### Mode 1: Computational Verification (deterministic ground truth)

Fast, cheap, and certain. Use whenever possible.

| Action | Verification |
|--------|---------------|
| Patched a file | `read_file` the affected lines back — confirm the change landed correctly |
| Wrote a config file | Parse/validate it (e.g., `python3 -c "import yaml; yaml.safe_load(open('config.yaml'))"`) |
| Installed a package | Run it with `--version` |
| Deployed a service | Health check: `curl localhost:PORT/health` |
| Created a Docker container | `docker ps` + `docker logs` — confirm it started and didn't crash |
| Modified firewall rules | Test the actual port accessibility, not just that the command succeeded |
| Changed permissions | `stat` or `ls -la` the target — confirm mode/owner changed |
| Git operations | `git status`, `git log --oneline -1` — confirm the right thing happened |

### Mode 2: Visual Verification (ground truth via screenshot/observation)

For UI and infrastructure work where "it ran without errors" isn't enough.

| Action | Verification |
|--------|---------------|
| Web app deployed | `browser_navigate` + `browser_vision` — see the actual page |
| Infrastructure change | Check the actual running config, not just the definition file |
| Security finding | Re-test the exploit path end-to-end, don't just note the config弱点 |
| CTF challenge setup | Test from network IP, not just localhost |

### Mode 3: Inferential Verification (LLM-as-judge)

For semantic quality where no deterministic check exists. Adds latency but catches issues computation misses.

| Action | Verification |
|--------|---------------|
| Rewrote documentation | Re-read and check: does it still answer the original question? |
| Refactored code | Run tests + review: is behavior preserved? |
| Wrote a security report | Cross-reference: does every finding have evidence? Are impact ratings justified? |
| Generated a plan | Trace through: does step N logically follow from steps 1..N-1? |

## The Verification Checklist

After every tool call that changes state (patch, write_file, terminal command), ask:

```
1. Did it succeed?    → Check exit code / output / return value
2. Did it do what I    → Read back the result, don't assume
   intended?
3. Are there side     → Check related state (other files, running
   effects?             processes, dependent services)
```

If the answer to any of these is uncertain, **verify before proceeding**. One verification turn now saves 3-5 debugging turns later.

## Pattern: Verify-Then-Proceed

**Bad (common default):**
```
Agent: [patches config.yaml]
Agent: [restarts service]
Agent: "Done! The service should be running now."
```

**Good (verification loop):**
```
Agent: [patches config.yaml]
Agent: [reads back the patched lines to confirm change]
Agent: [restarts service]
Agent: [checks service status + health endpoint]
Agent: "Done. Service is running on port 8443, health check returns 200."
```

The difference: one has evidence, the other has hope.

## Pattern: Deployment Verification

For anything that needs to survive restarts and work from outside:

1. **Local check**: Does it work on localhost?
2. **Network check**: Does it work from the network IP?
3. **Persistence check**: Does it survive `docker-compose down && docker-compose up -d`?
4. **Service check**: Does it survive a system reboot or service restart?

Skipping any of these is the #1 cause of "works on my machine" deployments.

## Anti-Patterns

- **Trust without verify**: "The patch applied successfully" ≠ "the change is correct". Always read back.
- **Verify once, trust forever**: Services drift. A verification that passed 10 minutes ago may not pass now. Re-verify if state may have changed.
- **Verifying the wrong thing**: Checking that `docker run` exited 0 but not checking `docker ps`. Checking `curl -I` but not checking the response body. Verify the **outcome**, not just the **command exit status**.
- **Over-verification**: Don't re-read an entire file to verify a one-line patch. Use `read_file` with offset/limit to check just the changed lines. Balance thoroughness with efficiency.

## Integration With Other Skills

- **agent-error-classification**: When verification fails, classify the error before reacting.
- **agent-ralph-loop**: Verification results become progress file entries.
- **agent-context-hygiene**: Verification outputs from old steps should be masked or summarized in long sessions.

## Metrics That Matter

Track these mentally across sessions:
- **Unverified actions**: How many state-changing actions did I take without reading back?
- **Verification catch rate**: How many times did verification catch an issue before I moved on?
- **False positives**: How many times did verification pass but the result was still wrong?

If your verification catch rate is near zero, you're either perfect or not verifying the right things. It should be 10-30% — that's the signal that verification is earning its keep.