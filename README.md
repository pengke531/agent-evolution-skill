# Agent Evolution Skill — Self-Improving AI Agent System

> **Version**: 1.0  
> **Core**: Self-evolution is the engine. Memory is the foundation that makes it fast.  
> **Built from**: everything-claude-code (97k⭐), deer-flow (34k⭐), browser-use

---

## Overview

Agent Evolution Skill makes an AI agent **get better every session**, not just accumulate information. It implements a self-evolution engine where every successful task extracts its winning pattern and evolves it into a reusable skill — while layered memory ensures context is always loaded efficiently, never overflowing the context window.

**The core insight**: Memory alone is not intelligence. A system that remembers everything but doesn't improve from any of it is a very expensive hard drive.

**What it does**: Automatically evolves an AI agent's capabilities through every task — successful tasks become skills, failures become guardrails, and enforcement blocks perfunctory work before it can be committed.

**Who it's for**: AI agents in OpenClaw that need to handle complex multi-session tasks without degrading over time, repeating failures, or producing敷衍 (perfunctory) outputs.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│  Self-Evolution Engine (PRIMARY — the differentiator)               │
│  ┌────────────────────────────────────────────────────────┐    │
│  │ Pattern Extractor: successful task → reusable skill     │    │
│  │ Failure Classifier: failed task → guardrail rule        │    │
│  │ Verification Loop: score every output (5-dim audit)    │    │
│  │ Enforcement: blocks perfunctory before commit          │    │
│  └────────────────────────────────────────────────────────┘    │
├──────────────────────────────────────────────────────────────────┤
│  Layered Memory System (SUPPORTING — makes evolution efficient)    │
│  L0: MEMORY.md (master index)                                  │
│  L1: memory/*.md (user/tech/projects/lessons)                 │
│  L2: memory/YYYY-MM-DD.md (daily logs)                          │
│  L3: knowledge/ (detailed docs, blueprints)                      │
│  L4: evidence/ (raw traces, tool outputs)                       │
│  ──────────────────────────────────────────────                 │
│  Hot ≤7d · Warm 7-30d · Cold >30d                           │
└──────────────────────────────────────────────────────────────────┘
```

---

## Self-Evolution Engine

### The Evolution Cycle

```
Task Completed
  │
  ├── Successful?
  │     ├─ YES
  │     │    ├─ Extract pattern (what worked?)
  │     │    ├─ Create skill in skills/
  │     │    ├─ Update memory (L1-L2)
  │     │    └─ Archive evidence (L4)
  │     │
  │     └─ NO
  │          ├─ Classify failure type
  │          ├─ Update Failure Taxonomy
  │          ├─ Update guardrails
  │          └─ Trigger Self-Correction if needed
  │
  └─→ Verification Loop (automatic)
           ├─ Pass → evolution recorded, skill available
           └─ Fail → rework or flag, no evolution credited
```

### Pattern Extraction Protocol

**Trigger**: Task completed successfully with verifiable output.

**Step 1 — Extract**
```
Ask: What made this succeed?
- What approach was key?
- What context/flags were essential?
- What can become a reusable template?
```

**Step 2 — Create skill**
```
File: skills/[pattern-name]/SKILL.md
Must include: name, description, when-to-use,
              success-criteria, how-it-works,
              examples, anti-patterns, evolution-log
```

**Step 3 — Verify**
```
Run: enforcement_validator.py <skill-dir>
Exit 0 → skill available for reuse
Exit 1 → warnings, review
Exit 2 → serious errors, rework required
```

**Step 4 — Update**
```
- Add to skills index
- Update MEMORY.md
- Increment version in frontmatter
```

### Skill Template

Every evolved skill must follow this structure:

```markdown
---
name: [skill-name]
description: [what it does, when to activate]
---

# [Skill Name]

## What This Skill Does
## When To Use (trigger conditions)
## Success Criteria (how to know it worked)
## How It Works (step-by-step)
## Examples (at least one real instance)
## Anti-Patterns (when NOT to use)
## Evolution Log
- YYYY-MM-DD: Created from [task] — [extracted pattern]
```

---

## Verification Loop

Every task output is audited across 5 dimensions (1-5 each):

| Dimension | Question | Pass Threshold |
|-----------|---------|--------------|
| Completeness | All commitments delivered? | ≥4 for skill |
| Correctness | Meets success criteria? | ≥4 for skill |
| Efficiency | Wasted steps or redundancy? | ≥3 |
| Documentation | Meaningful content vs skeleton? | ≥4 for skill |
| Learning | Patterns extracted and stored? | ≥4 for skill |

- **≥20/25**: Skill-worthy, add to repository
- **≥10/25**: Acceptable, not for reuse
- **<10/25**: Trigger Self-Correction

---

## Enforcement Mechanism

### Pre-Commit Checklist (5/5 required)

```
Before git commit, all must be YES:
[ ] 1. Real content (not skeleton docs)
[ ] 2. README complete (Overview + Architecture + Usage + Files + License)
[ ] 3. Related files complete (SKILL.md → README → examples → tests)
[ ] 4. Tests/validation exist (not optional)
[ ] 5. User confirmed OR explicitly not needed

Any 2+ items failed → BLOCK commit
```

### Perfunctory Detection

| Type | Signal | Action |
|------|--------|--------|
| Skeleton documentation | Headers only, no content | Block or complete |
| Untested features | "Done" with no verification | Block until tested |
| Unconfirmed changes | No user sign-off on record | Revert, then confirm |
| "Basically done" | Vague language, no specifics | Complete or quantify |
| Skipped steps | Missing verification/confirmation | Fill in missing step |
| Repeated failures | Same failure 3+ times | Trigger Self-Correction |

### Self-Correction Protocol

**Trigger**: score ≤10/25 OR same failure 2+ times OR user不满

```
Step 1: Acknowledge — specific ("README was truncated" not "sorry")
Step 2: Root cause — not symptom ("rushed" not "slow network")
Step 3: Fix — one concrete action, immediately
Step 4: Verify — confirm the fix works
Step 5: Record — write to memory/经验教训.md
```

---

## Layered Memory System

> Memory is not the core — it's the supporting layer that makes evolution context-efficient.

### Loading Decision Tree

```
Receive task
  → L0 (MEMORY.md) — always, every session
  → Domain keywords match? → Load L1 (matched files only)
  → L1 sufficient? → YES: execute / NO: continue
  → Project/task specific? → Load L2 (daily log + project notes)
  → L2 sufficient? → YES: execute / NO: continue
  → Complex task? → Load L3 (blueprints, detailed docs)
  → Audit/dispute? → Access L4 (raw evidence)
```

**Rule**: Never load L3 or L4 by default. Start at L0, drill down only when current layer is insufficient.

### Layer Definitions

| Layer | Name | Content | Load Rule |
|-------|------|---------|-----------|
| L0 | Master Index | MEMORY.md | Every session (required) |
| L1 | Domain Index | user / tech / projects / lessons | Domain keywords matched |
| L2 | Daily Logs | YYYY-MM-DD.md + topic summaries | Specific project/task |
| L3 | Detailed Docs | blueprints, design docs, rules | Complex tasks |
| L4 | Raw Evidence | traces, tool outputs, research | Audit/dispute only |

### Temperature Zones

| Zone | Time | Active Layers | Access |
|------|------|-------------|--------|
| Hot | ≤7 days | L0-L2 | Frequent default |
| Warm | 7-30 days | L2-L3 | On-demand |
| Cold | >30 days | L3-L4 | Archive only |

---

## Usage

### Activation Checklist

```
Every new session:
  [ ] Read MEMORY.md (L0)
  [ ] Match domain → load L1 files
  [ ] Identify project → load L2 if needed

Every task completion:
  [ ] Run Verification Loop (score 1-25)
  [ ] If score ≥20 → run Pattern Extraction
  [ ] If score <10 → run Self-Correction

Before git commit:
  [ ] Run enforcement_validator.py
  [ ] Confirm 5/5 Pre-Commit Checklist
  [ ] Block if 2+ items failed
```

### Validation Command

```bash
python skills/self-improvement-enforcement/scripts/enforcement_validator.py <skill-dir>
```

Exit codes: 0 = all pass | 1 = warnings | 2 = serious errors, block commit

---

## Research Foundation

Built from analyzing production agent systems on GitHub:

| Project | Stars | Key Mechanism |
|---------|-------|--------------|
| [everything-claude-code](https://github.com/affaan-m/everything-claude-code) | 97k | Pattern→skill auto-extraction, session persistence, 997 tests |
| [deer-flow](https://github.com/bytedance/deer-flow) | 34k | Memory + skills + subagents, layered context |
| [browser-use](https://github.com/browser-use/browser-use) | — | SKILL.md as standard skill distribution format |

---

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Core specification — engine, enforcement, memory |
| `README.md` | This file — full documentation |
| `research/github-analysis.md` | Raw research data from GitHub analysis |
| `examples/loading-example.md` | 5 memory loading scenarios |
| `examples/skill-evolution-example.md` | Real pattern→skill example |
| `tests/validation-cases.md` | 8 memory system test cases |
| `tests/enforcement-test.md` | 10 enforcement mechanism tests |

---

## Design Principles

1. **Self-evolution is the engine, memory is the fuel** — evolution without memory is blind; memory without evolution is just storage
2. **Enforcement over intention** — rules without enforcement are just documents
3. **Skills are the evolution unit** — not memory, not prompts, skills
4. **Verification is mandatory** — nothing counts as done until scored
5. **Context loaded selectively, not flooded** — index-first, drill down on match
6. **Evidence over assertion** — all claims backed by research or trace

---

## License

MIT
