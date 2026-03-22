# GitHub Agent Project Research — Self-Evolution Mechanisms

> Research conducted: 2026-03-23  
> Sources: GitHub Trending (2026-03-22)

---

## Executive Summary

Three projects were analyzed for their self-evolution and memory mechanisms. The most relevant finding is that **the best agent systems treat skills as the evolution unit** — successful patterns from real tasks are automatically extracted and converted into reusable, versioned skills.

---

## Project 1: everything-claude-code

**URL**: https://github.com/affaan-m/everything-claude-code  
**Stars**: 97,395  
**Type**: Agent harness performance optimization system  
**Awards**: Anthropic Hackathon Winner

### Self-Evolution Mechanisms

**1. Skill Evolution Foundation**
- Continuous learning: auto-extract patterns from sessions → convert to reusable skills
- 997 internal tests passing
- Skill version tracking with evolution log

**2. Session Persistence**
- Hooks system: automatic save/load context across sessions
- SQLite state store with query CLI
- Session adapters for structured recording

**3. Token Optimization**
- Model selection and routing
- System prompt slimming
- Background process optimization

**4. Verification Loops**
- Deterministic harness audit scoring
- Grader types and pass@k metrics
- Checkpoint vs continuous evals

**5. Security Scanning**
- AgentShield integration (1282 tests, 102 rules)
- Security hook for all agent operations

**6. Subagent Orchestration**
- Iterative retrieval pattern for context problem
- 5-layer guard against observer loops
- Lazy-start logic and re-entrancy guard

### Key Insight

The project explicitly states: **"skill evolution foundation for self-improving skills"** — skills don't just exist, they evolve. Every successful task teaches the system something new.

---

## Project 2: deer-flow

**URL**: https://github.com/bytedance/deer-flow  
**Stars**: 34,929  
**Type**: SuperAgent harness (research, code, create)  
**Achievement**: #1 GitHub Trending Feb 28, 2026 (v2.0 launch)

### Architecture

**1. Long-Term Memory**
- Structured memory management across sessions
- Memory is explicitly listed as a core feature (alongside skills, tools, subagents)

**2. Skills System**
- Modular, extensible skill architecture
- Skills are the primary unit of capability

**3. Sub-Agent Orchestration**
- Multiple sub-agents for complex multi-step tasks
- Sandboxed file system for isolation

**4. Context Engineering**
- Layered context management
- Not all context is equal — structured loading

### Key Insight

DeerFlow v2.0 was a ground-up rewrite. The team recognized that the original architecture couldn't scale. The lesson: **start simple, evolve when you have real usage data**.

---

## Project 3: browser-use

**URL**: https://github.com/browser-use/browser-use  
**Type**: AI agent browser automation  
**Architecture**: Skills as SKILL.md files delivered via community

### Key Patterns

**1. Skills as Distribution Format**
- SKILL.md as the standard skill package format
- Agents.md as the system prompt integration point

**2. Template-Based Initialization**
- `uvx browser-use init --template` pattern
- Fast onboarding with working defaults

---

## Cross-Project Patterns

| Pattern | ecc | deer-flow | browser-use |
|---------|-----|-----------|-------------|
| Skills as evolution unit | ✅ | ✅ | ✅ |
| Session persistence | ✅ | ✅ | ❌ |
| Verification loops | ✅ | Partial | ❌ |
| Memory layers | ✅ | ✅ | ❌ |
| Subagent orchestration | ✅ | ✅ | ❌ |
| Enforcement/checklist | ✅ | ❌ | ❌ |

---

## Conclusions for This System

### What to Build

1. **Skill Evolution Protocol** — every successful task → pattern → skill
2. **Layered Memory** — L0-L4 with temperature zones
3. **Verification Loop** — deterministic audit scoring
4. **Enforcement** — pre-commit checklists + perfunctory detection
5. **Session Persistence** — hooks that survive between sessions

### What NOT to Build (Yet)

- Complex multi-agent orchestration (adds latency, not always needed)
- MCP server integrations (future consideration)
- Model routing infrastructure (over-engineering for current scale)

### Evolution Priorities

1. **P0**: Skill template + enforcement validator (foundation)
2. **P1**: Pattern extraction protocol + skill repository
3. **P2**: Session persistence hooks
4. **P3**: Verification loop with metrics
