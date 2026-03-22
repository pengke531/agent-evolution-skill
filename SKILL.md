---
name: agent-evolution-skill
description: 自我进化 AI Agent 系统。基于真实项目调研，实现自动模式提取→可复用技能进化 + 验证回路 + Enforcement 机制。多层记忆作为底层支撑，提高上下文加载效率。
---

# Agent Evolution Skill

> **Version**: 1.0  
> **Core**: Self-evolution is the engine — memory is the foundation that makes evolution efficient  
> **Based on**: everything-claude-code (97k⭐), deer-flow (34k⭐), browser-use

---

## What This Skill Does

This skill makes an AI agent **get better every session**, not just accumulate memory. It implements a self-evolution engine where:

- Every successful task → extracts the winning pattern → creates a new skill
- Every failed task → classifies the failure → updates guardrails
- Enforcement mechanisms block perfunctory behavior before it can be committed

**Memory** is the supporting layer — it makes evolution efficient by ensuring context is loaded selectively (L0-L4 layered loading), so the agent never drowns in irrelevant history while still having access to everything that matters.

---

## The Core Insight

Research on the world's most successful agent projects (everything-claude-code, deer-flow) reveals:

> **The best agent systems don't just store memory — they automatically extract successful patterns and evolve them into reusable skills.**

Memory alone is not intelligence. A system that remembers everything but doesn't improve from any of it is just a very expensive hard drive.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  Self-Evolution Engine (PRIMARY — the differentiator)        │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ 1. Pattern Extractor: successful task → reusable skill │  │
│  │ 2. Failure Classifier: failed task → guardrail rule   │  │
│  │ 3. Verification Loop: score every output               │  │
│  │ 4. Enforcement: blocks perfunctory behavior           │  │
│  └──────────────────────────────────────────────────────┘  │
├──────────────────────────────────────────────────────────────┤
│  Layered Memory System (SUPPORTING — makes evolution fast)  │
│  L0: MEMORY.md (master index)                             │
│  L1: memory/*.md (user/tech/projects/lessons)             │
│  L2: memory/YYYY-MM-DD.md (daily logs)                    │
│  L3: knowledge/ (detailed docs)                           │
│  L4: evidence/ (raw traces, outputs)                       │
│  ───────────────────────────────────────────────           │
│  Hot ≤7d | Warm 7-30d | Cold >30d                        │
└──────────────────────────────────────────────────────────────┘
```

**Memory's job is to serve the evolution engine**: loaded efficiently so the evolution engine always has the context it needs, without token waste.

---

## 1. Self-Evolution Engine

### The Evolution Cycle

```
Task Completed
    │
    ├── Successful?
    │     │
    │     ├─ YES
    │     │    │
    │     │    ├─ Extract pattern (what worked?)
    │     │    ├─ Create/update skill in skills/
    │     │    ├─ Update memory (L1-L2)
    │     │    └─ Archive evidence (L4)
    │     │
    │     └─ NO
    │          │
    │          ├─ Classify failure type
    │          ├─ Update Failure Taxonomy
    │          ├─ Update guardrails
    │          └─ Trigger Self-Correction if needed
    │
    └─→ Verification Loop (automatic every time)
             │
             ├─ Pass → output accepted, evolution recorded
             └─ Fail → rework or flag, no evolution credited
```

### Pattern Extraction Protocol

Triggered when a task is completed successfully with verifiable output.

**Step 1 — Ask what worked**
```
What made this task succeed?
- What approach/strategy was the key?
- What context or flags were essential?
- What can be abstracted into a template for others?
```

**Step 2 — Create skill**
```
Create: skills/[pattern-name]/SKILL.md
Fields: name, description, when-to-use, success-criteria,
        how-it-works, examples, anti-patterns, evolution-log
```

**Step 3 — Verify**
```
Run: enforcement_validator.py <skill-dir>
Pass → skill becomes available for reuse
Fail → rework before commit
```

**Step 4 — Update references**
```
- Add to skills index
- Update MEMORY.md
- Increment version
```

### Skill Template

Every evolved skill follows this structure:

```markdown
---
name: [skill-name]
description: [what it does, when to activate it]
---

# [Skill Name]

## What This Skill Does
## When To Use (trigger conditions)
## Success Criteria
## How It Works (step-by-step)
## Examples (real instances)
## Anti-Patterns (when NOT to use)
## Evolution Log
- YYYY-MM-DD: Created from [task] — [extracted pattern]
```

### Failure Taxonomy

| Type | Signal | Remedy |
|------|--------|--------|
| 需求误判 | direction wrong from start | Back to goal/scope/success criteria |
| 路线选错 | patching constantly, unstable | Stop, switch to shorter loop |
| 工具不可用 | same tool fails repeatedly | Verify alternative, ban unstable from main chain |
| 环境不兼容 | compile/install fails | Verify deps first, then integrate |
| 验证不足 | code works, no tests | Add minimum closed-loop verification |
| 上下文污染 | pulled off-course by old context | Return to layered loading, clear irrelevant history |
| 过度自治 | skipped confirmation/guardrails | Back to gates, redefine boundaries |
| 敷衍 | skeleton docs, untested claims | Trigger Self-Correction |

### Verification Loop

Every task output is audited across 5 dimensions:

| Dimension | Question | Weight |
|-----------|---------|--------|
| Completeness | Were all commitments delivered? | 1-5 |
| Correctness | Does output meet success criteria? | 1-5 |
| Efficiency | Any wasted steps or redundancy? | 1-5 |
| Documentation | Meaningful content vs skeleton? | 1-5 |
| Learning | Were patterns extracted and stored? | 1-5 |

- **≥20/25**: Skill-worthy, add to repository
- **≥10/25**: Acceptable but not for reuse
- **<10/25**: Trigger Self-Correction

---

## 2. Enforcement Mechanism

### Pre-Commit Checklist (5/5 required)

```
Before git commit, all must be YES:
[ ] 1. Real content (not skeleton — headers must have content)
[ ] 2. README complete (Overview + Architecture + Usage + Files + License)
[ ] 3. Related files complete (SKILL.md → README → examples → tests)
[ ] 4. Tests/validation exist (not optional)
[ ] 5. User confirmed OR explicitly not needed

Any 2+ items failed → BLOCK commit
```

### Perfunctory Behavior Detection

| Type | Signal | Default Action |
|------|--------|---------------|
| 文档骨架化 | headers only, no real content | Complete or delete |
| 功能无测试 | claims "done" with no verification | Block until test |
| 未确认先commit | no user confirmation on record | Revert, then confirm |
| "基本上完成" | vague language, no specifics | Complete or quantify |
| 跳步骤 | skipped verification/confirmation | Fill in missing step |
| 重复踩坑 | same failure 3+ times | Trigger Self-Correction |

### Self-Correction Protocol

**Trigger**: score ≤10/25 OR same failure 2+ times OR user不满

```
Step 1: Acknowledge — be specific ("README truncated" not "sorry")
Step 2: Root cause — not symptom ("rushed" not "slow network")
Step 3: Fix — one concrete action, immediately
Step 4: Verify — confirm the fix works
Step 5: Record — write to memory/经验教训.md
```

---

## 3. Layered Memory System (Supporting Layer)

Memory is not the core — it's the foundation that makes evolution fast and context-efficient.

### Loading Decision Tree

```
Receive task
  → L0 (MEMORY.md) — always, every session
  → Task domain keywords → Load L1 (matched files only)
  → L1 sufficient? → YES: execute / NO: continue
  → Project-specific task → Load L2 (daily log + project notes)
  → L2 sufficient? → YES: execute / NO: continue
  → Complex task → Load L3 (blueprints, design docs)
  → Audit/dispute → May access L4 (raw evidence)
```

**Key rule**: Never load L3 or L4 by default. Always start at L0 and drill down only when the current layer is insufficient.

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
|------|------|--------------|--------|
| Hot | ≤7 days | L0-L2 | Frequent default |
| Warm | 7-30 days | L2-L3 | On-demand |
| Cold | >30 days | L3-L4 | Archive, audit only |

### Memory Writing Rules

- **Daily**: Raw log → `memory/YYYY-MM-DD.md`
- **Weekly**: Key decisions → update L1 files
- **On success**: Pattern → create/update skill
- **On failure**: Classification → update taxonomy
- **L0**: Index only, never raw content directly

---

## Activation Conditions

Activate this skill when:
- **Starting any new session** — load L0 + relevant L1
- **Completing any task** — run Verification Loop
- **Finding a pattern** — run Pattern Extraction
- **Failing a task** — run Failure Classification
- **Writing any skill** — run enforcement_validator.py first
- **Doing complex tasks** — load L2-L3 as needed

---

## Research Foundation

Built from analyzing real production agent systems:

| Project | Stars | Key Mechanism |
|---------|-------|--------------|
| [everything-claude-code](https://github.com/affaan-m/everything-claude-code) | 97k | Auto pattern→skill, session persistence, 997 tests |
| [deer-flow](https://github.com/bytedance/deer-flow) | 34k | Memory + skills + subagents, layered context |
| [browser-use](https://github.com/browser-use/browser-use) | — | SKILL.md as standard skill format |

---

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | This file — core specification |
| `README.md` | Full documentation |
| `research/github-analysis.md` | Real project research data |
| `examples/loading-example.md` | Memory loading scenarios |
| `examples/skill-evolution-example.md` | Pattern→skill example |
| `tests/validation-cases.md` | 8 memory system tests |
| `tests/enforcement-test.md` | 10 enforcement tests |

---

## Relationship to AgentOS v2

This skill implements:
- **L4 Context System** (layered memory, as supporting layer)
- **L6 Self-Improvement Engine** (evolution engine, as primary mechanism)

Can be used standalone or as part of [AgentOS v2](https://github.com/pengke531/agentos-v2).
