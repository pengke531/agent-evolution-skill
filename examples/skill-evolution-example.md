# Skill Evolution Example

> How a successful task becomes a reusable skill.

---

## Example: From Task to Skill

### The Task

User asks: "Analyze the GitHub trending AI agent projects and summarize their self-evolution mechanisms."

### What Happened (Without Skill)

1. Search GitHub trending (30 min)
2. Open each project page (15 min)
3. Extract key patterns (20 min)
4. Synthesize findings (15 min)
5. Write research doc (20 min)
6. **Total: ~100 minutes**

### What Happens Next Time (With Skill)

1. Activate `github-agent-research` skill
2. Run standard research protocol
3. Update skill with new findings
4. **Total: ~30 minutes**

### The Pattern That Emerged

```
Successful task: GitHub trending analysis
Pattern discovered:
- 3 projects identified as core references
- Standard extraction template for project features
- Cross-project comparison table structure
- Research doc format consistent across all topics
```

### The Skill That Was Created

```markdown
---
name: github-agent-research
description: Research AI agent projects on GitHub. Extracts self-evolution mechanisms, 
             skill patterns, and architecture decisions. Use when user asks for 
             "GitHub project analysis" or "research trending agent systems".
---

# GitHub Agent Research Skill

## When To Activate
- User asks for GitHub project analysis
- User wants to research "trending AI agent" or "best agent frameworks"
- User says "research X on GitHub"

## Research Protocol

### Step 1: Fetch GitHub Trending
URL: https://github.com/trending
Extract: project names, stars, descriptions, contributors

### Step 2: Identify Relevant Projects
Priority for AI agents:
- Projects with >10k stars
- Projects with "agent", "harness", "skill" in description
- Projects from known AI labs (Anthropic, ByteDance, etc.)

### Step 3: Deep Dive
For each relevant project:
- Fetch README
- Extract: self-evolution mechanisms, memory systems, skill patterns
- Note: architecture decisions, verification loops, enforcement

### Step 4: Cross-Project Analysis
Create comparison table:
- Self-evolution: yes/no + mechanism
- Memory: layers, temperature zones, persistence
- Skills: how created, versioned, tested
- Verification: how outputs are validated

### Step 5: Synthesis
Write research doc with:
- Executive summary (key findings)
- Per-project detailed analysis
- Cross-project patterns
- Recommendations

## Success Criteria
- At least 3 projects analyzed
- Each project has: URL, stars, key mechanisms
- Cross-project patterns identified
- Conclusions based on evidence, not speculation
```

---

## Evolution Log

| Date | Event | Trigger |
|------|-------|---------|
| 2026-03-23 | Created from "analyze GitHub AI agents" task | First successful completion |
| (future) | Add cross-reference to CLAUDE.md pattern | deer-flow research |
| (future) | Add model routing research section | everything-claude-code deep dive |
