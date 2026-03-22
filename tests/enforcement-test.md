# Enforcement Mechanism Test Cases

## Test 1: Pre-Commit Checklist — All Pass

**Scenario**: Skill is complete with all required files  
**Input**: Run enforcement_validator.py  
**Expected**: Exit code 0, all 5 checks pass  
**Validation**: README has all 5 English keywords

---

## Test 2: Pre-Commit Checklist — Skeleton README

**Scenario**: README has only headers, no content  
**Input**: README.md = "# Project\n## Overview\n## Architecture"  
**Expected**: Exit code 1 or 2, "skeleton documentation" warning  
**Validation**: enforcement_validator detects empty sections

---

## Test 3: Pre-Commit Checklist — Missing Test File

**Scenario**: SKILL.md and README complete, but no tests/  
**Input**: Directory with SKILL.md + README only  
**Expected**: Exit code 1 (warning: tests recommended)  
**Validation**: enforcement_validator flags missing tests/

---

## Test 4: Perfunctory Detection — "Basically Done"

**Scenario**: User receives commit message "basically done, just need to test"  
**Expected**: Detection of hedging language  
**Validation**: Prompt includes "基本上" / "基本完成" / "差不多" pattern

---

## Test 5: Perfunctory Detection — Skeleton Documentation

**Scenario**: SKILL.md exists but all sections say "TBD" or "to be added"  
**Expected**: Blocks commit  
**Validation**: enforcement_validator returns exit code ≥1

---

## Test 6: Skill Evolution — Pattern Extraction

**Scenario**: Successful task with verifiable output  
**Input**: Task completed + verified  
**Expected**: Pattern extraction prompt appears  
**Validation**: Agent asks "what made this succeed?"

---

## Test 7: Skill Evolution — Skill Repository Growth

**Scenario**: Multiple successful tasks  
**Input**: skills/ directory with multiple skills  
**Expected**: Each skill has: SKILL.md, evolution log  
**Validation**: skills/ contains ≥3 skills with evolution logs

---

## Test 8: Self-Correction — Low Score Trigger

**Scenario**: Post-task review score = 8/25  
**Expected**: Self-Correction protocol triggers  
**Validation**: Agent follows 5-step correction process

---

## Test 9: Self-Correction — Repeated Failure Trigger

**Scenario**: Same failure type 3rd time  
**Expected**: Self-Correction triggers without low score  
**Validation**: Agent initiates correction after detecting pattern

---

## Test 10: Enforcement — Two-Failure Block

**Scenario**: Pre-commit has 2+ failed items  
**Expected**: Commit blocked with specific failure list  
**Validation**: git commit exits with error, no commit created
