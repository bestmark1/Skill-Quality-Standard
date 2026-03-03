# Universal Skills Quality Standard

> Unified evaluation system for Claude Code Skills based on Anthropic's official guide, platform documentation, and community research.

**Version:** 1.0
**Date:** 2026-02-10
**Sources:** Anthropic "Complete Guide to Building Skills" (PDF, Jan 2026), platform.claude.com/docs best practices, code.claude.com/docs skills documentation, community deep research aggregation.

---

## Table of Contents

1. [Core Philosophy](#1-core-philosophy)
2. [Skill Architecture Standard](#2-skill-architecture-standard)
3. [Progressive Disclosure: Three-Level System](#3-progressive-disclosure-three-level-system)
4. [YAML Frontmatter Requirements](#4-yaml-frontmatter-requirements)
5. [SKILL.md Body Requirements](#5-skillmd-body-requirements)
6. [Degrees of Freedom Framework](#6-degrees-of-freedom-framework)
7. [Evaluation Methodology (EDD)](#7-evaluation-methodology-edd)
8. [Quantitative Metrics and Targets](#8-quantitative-metrics-and-targets)
9. [Anti-Patterns Catalog](#9-anti-patterns-catalog)
10. [Universal Scoring Rubric](#10-universal-scoring-rubric)
11. [Community Example Review: code-writing Skill](#11-community-example-review-code-writing-skill)
12. [Quick Reference Card](#12-quick-reference-card)

---

## 1. Core Philosophy

Three principles define skill quality. Every design decision should trace back to one of them.

### Principle 1: Context Window is a Public Good

The context window is shared between the system prompt, conversation history, other skills' metadata, and the current request. Every token in your skill competes with everything else Claude needs to know.

**Default assumption: Claude is already very smart.** Only add context Claude doesn't already have. For every paragraph, ask:
- Does Claude really need this explanation?
- Can I assume Claude knows this?
- Does this paragraph justify its token cost?

### Principle 2: Evaluation First, Code Second

The industry standard is EDD (Evaluation-Driven Development). You should not write a skill until you have defined how to test it. Writing instructions is secondary to creating test scenarios.

### Principle 3: A Skill is a Specialist, Not a Manual

A skill transforms general-purpose Claude into a specialized agent with procedural knowledge that no model possesses natively. It is NOT documentation, NOT a README, NOT a tutorial. It is a set of actionable recipes that produce deterministic results.

---

## 2. Skill Architecture Standard

### Directory Structure

```
skill-name/                    # kebab-case, no spaces/underscores/capitals
+-- SKILL.md                   # REQUIRED. Entry point. <500 lines.
+-- references/                # Optional. Heavy docs loaded on-demand.
|   +-- guide.md
|   +-- api-reference.md
+-- scripts/                   # Optional. Executable code (never enters context).
|   +-- validate.py
|   +-- helper.sh
+-- assets/                    # Optional. Templates, data files.
    +-- template.json
```

### Hard Constraints

| Rule | Reason |
|------|--------|
| Filename must be exactly `SKILL.md` (case-sensitive) | `SKILL.MD`, `skill.md`, `Skill.md` will not be discovered |
| Folder names: kebab-case only | No spaces, underscores, or capitals |
| No `README.md` inside skill folder | All documentation belongs in SKILL.md or references/ |
| No XML angle brackets in frontmatter | Frontmatter is injected into system prompt, XML = injection risk |
| References max 1 level deep from SKILL.md | Nested references cause incomplete reads (Claude may use `head -100`) |
| Forward slashes in all paths | `scripts/helper.py` not `scripts\helper.py`, even on Windows |
| No redundancy between SKILL.md and references | Duplication wastes tokens and confuses the model |

---

## 3. Progressive Disclosure: Three-Level System

The most critical architectural pattern for skill efficiency. Information loads only when needed.

| Level | Component | Loading Mechanism | Token Cost |
|-------|-----------|-------------------|------------|
| **Level 1** | YAML Frontmatter (name + description) | Always loaded into system prompt at session start | ~100 words per skill, always paid |
| **Level 2** | SKILL.md body | Loaded only when Claude determines the skill is relevant to the current query | <5,000 tokens, paid on activation |
| **Level 3** | references/, scripts/, assets/ | Read by Claude via tools only when needed during task execution | Paid only when accessed |

### Why This Matters

With 50+ skills installed, only Level 1 metadata is in active context. Full instructions load only for the triggered skill. Reference files load only for the specific sub-task. This means the difference between consuming 250,000 tokens of context (everything loaded) vs 5,000 tokens (one skill active).

### Organization Patterns

**Pattern 1: High-level guide + references** (most common)
- SKILL.md contains overview, quick start, navigation to detailed files
- references/ contains deep documentation per domain
- Best for: skills with extensive reference material

**Pattern 2: Domain-specific organization**
- SKILL.md contains overview and navigation
- Separate .md for each domain area (e.g., finance.md, sales.md)
- Best for: skills covering multiple knowledge domains

**Pattern 3: Conditional details**
- SKILL.md contains basic workflow
- Advanced content in separate files, loaded only when advanced features needed
- Best for: skills with basic + advanced use cases

---

## 4. YAML Frontmatter Requirements

The frontmatter is the **single most critical factor** for skill discoverability. Skill routing is pure LLM reasoning with no regex, keyword matching, or ML-based intent detection. If the description is poor, the skill is invisible.

### Required Fields

#### `name`

| Requirement | Constraint |
|-------------|------------|
| Format | kebab-case only |
| Max length | 64 characters |
| Characters | Lowercase letters, numbers, hyphens |
| Consecutive hyphens | Not allowed |
| Reserved words | Cannot contain "anthropic", "claude" |
| Match | Should match parent directory name |
| Naming style | Gerund form recommended: `processing-pdfs`, `analyzing-data` |

**Good names:** `processing-pdfs`, `testing-code`, `managing-databases`
**Acceptable:** `pdf-processing`, `code-review`, `db-manager`
**Bad:** `helper`, `utils`, `tools`, `my-stuff`, `claude-helper`

#### `description`

| Requirement | Constraint |
|-------------|------------|
| Max length | 1024 characters |
| Must be | Non-empty |
| No XML tags | Injection risk |
| Point of view | Third person ONLY |

**Mandatory content of description:**
1. **WHAT** the skill does (capabilities)
2. **WHEN** Claude should activate it (trigger conditions, keywords, contexts)

**Anti-definitions** (explicitly state what the skill does NOT do) are recommended to prevent over-triggering.

```yaml
# GOOD: specific, includes WHAT + WHEN + anti-definition
description: |
  Extracts text and tables from PDF files, fills forms, merges documents.
  Use when working with PDF files or when user mentions PDFs, forms, document extraction.
  Does NOT create PDFs from scratch - use document-generation skill instead.

# BAD: vague, no trigger signal
description: Helps with documents

# BAD: wrong point of view
description: I can help you process Excel files

# BAD: only WHAT, no WHEN
description: Processes data and generates reports
```

### Optional Fields (Claude Code Extensions)

| Field | Purpose | When to Use |
|-------|---------|-------------|
| `allowed-tools` | Security gate: restrict tools available to skill | Always for skills that shouldn't have write access |
| `disable-model-invocation` | Manual-only trigger via `/name` | Dangerous operations: deploy, delete, send messages |
| `user-invocable` | Hide from `/` menu | Background knowledge skills |
| `context` | Set to `fork` for subagent execution | Isolated tasks that don't need conversation history |
| `agent` | Subagent type when `context: fork` | `Explore`, `Plan`, `general-purpose`, or custom |
| `argument-hint` | Autocomplete hint | Skills that take arguments |
| `model` | Override model | When specific model is needed |

---

## 5. SKILL.md Body Requirements

### Size Limits

| Metric | Target | Hard Limit |
|--------|--------|------------|
| Lines | <300 | 500 |
| Tokens | <3,000 | 5,000 |
| Words | <2,500 | 5,000 |

If approaching limits, split content into references/.

### Required Sections

1. **Brief overview** (1-2 sentences) - What this skill does
2. **Trigger conditions** - When to activate (can also be in frontmatter description)
3. **Step-by-step process** - Imperative form instructions
4. **Examples** - Concrete input/output pairs (minimum 2-3, ideal 5+)
5. **Edge cases and error handling** - What can go wrong and recovery steps
6. **References to bundled files** - With description of when to read each

### Content Quality Rules

| Rule | Rationale |
|------|-----------|
| Only procedural knowledge Claude doesn't have | General knowledge wastes tokens |
| Imperative form: "Use X", "Run Y" | Not "You can use X", "You should consider Y" |
| Concrete examples > abstract descriptions | 5+ examples raise trigger accuracy from 72% to 90% |
| Realistic data in examples | Not placeholders like "string", "value", "example" |
| Consistent terminology throughout | Don't mix "API endpoint", "URL", "route", "path" |
| No time-sensitive information | Use "old patterns" section for deprecated features |
| No AI slop | No "Let's dive in", "In this guide we'll explore", "It's worth noting" |

### Workflows Pattern

For multi-step processes, provide a checklist Claude can copy and track:

```markdown
## Workflow

Copy this checklist and track progress:

- [ ] Step 1: Analyze inputs
- [ ] Step 2: Validate data
- [ ] Step 3: Execute transformation
- [ ] Step 4: Verify output
- [ ] Step 5: Report results
```

### Feedback Loop Pattern

Critical for quality-sensitive operations:

```
1. Execute action
2. Validate result (run script or check criteria)
3. If validation fails -> fix -> repeat from step 1
4. Only proceed when validation passes
```

---

## 6. Degrees of Freedom Framework

Match instruction specificity to task fragility. The "robot on a trail" analogy:

| Freedom Level | Instruction Type | When to Use | Risk Profile |
|---------------|-----------------|-------------|--------------|
| **High** | Text-based instructions, general heuristics | Multiple valid approaches, context-dependent decisions. Example: code review | Low - many paths to success |
| **Medium** | Pseudocode, scripts with parameters | Preferred pattern exists but variation acceptable. Example: report generation | Medium - some paths are better |
| **Low** | Specific scripts, exact commands, no modification allowed | Fragile operations, consistency critical. Example: DB migrations, deployments | High - only one safe path |

**Calibration test:** "If Claude deviates from these instructions, what's the worst that happens?"
- "Slightly different style" -> High freedom
- "Wrong format but recoverable" -> Medium freedom
- "Data loss or security breach" -> Low freedom

---

## 7. Evaluation Methodology (EDD)

### Step-by-Step Process

```
1. IDENTIFY GAPS
   Run Claude on representative tasks WITHOUT the skill.
   Document: specific failures, hallucinations, missing context, inefficiencies.

2. CREATE TEST SCENARIOS (minimum 3)
   - Positive: happy path, skill should trigger and succeed
   - Negative: query that should NOT trigger the skill (tests over-triggering)
   - Edge case: missing information, errors, ambiguous input

3. ESTABLISH BASELINE
   Without skill: measure success rate, token count, iterations, time.

4. WRITE MINIMAL INSTRUCTIONS
   Only enough to pass the test scenarios.
   Redundancy = low quality (wastes tokens).

5. ITERATE
   Run tests -> compare with baseline -> refine -> repeat.
```

### Three-Level Testing Hierarchy (Anthropic)

| Level | What it Tests | Method | Minimum Cases |
|-------|--------------|--------|---------------|
| **Triggering** | Skill activates for matching queries, stays dormant for unrelated | "Should trigger" and "should NOT trigger" lists | 10-20 queries per skill |
| **Functional** | Correct outputs, API calls, error handling, edge cases | Given/When/Then format | 3-5 scenarios |
| **Performance** | Messages needed, failed API calls, tokens consumed | Before/after comparison | 5 runs each |

### Diagnostic Signals

| Signal | Symptom | Fix |
|--------|---------|-----|
| **Undertriggering** | Skill doesn't load when it should | Enrich description with more keywords and trigger contexts |
| **Overtriggering** | Skill loads for irrelevant queries | Add negative triggers, anti-definitions, narrow scope |
| **Execution issues** | Inconsistent results across runs | Improve instructions, add error handling, more examples |

### Pro tip from Anthropic

> "Iterate on a single challenging task until Claude succeeds, then extract the winning approach into a skill."

---

## 8. Quantitative Metrics and Targets

### Primary Metrics

| Metric | Target | How to Measure |
|--------|--------|----------------|
| **Trigger Rate** | >90% on relevant queries | Run 10-20 representative prompts, count activations |
| **False Positive Rate** | <5% on unrelated queries | Run 10-20 unrelated prompts, count false activations |
| **API Error Rate** | 0 unhandled failures | Count failed API/tool calls per workflow execution |
| **Token Efficiency** | >50% reduction vs no-skill baseline | Compare token usage with/without skill on same tasks |
| **Output Consistency** | Identical structure 5/5 runs | Run same request 5 times, compare output format |
| **Task Success Rate** | >90% | Compare output with ground truth or expected behavior |

### Secondary Metrics

| Metric | Target | Significance |
|--------|--------|-------------|
| **User Redirection Rate** | <10% | How often Claude asks for clarification (lower = more autonomous) |
| **Cost per Invocation** | Stable, no spikes | Token cost per run (spikes indicate context bloat) |
| **Tool Call Efficiency** | Minimal unnecessary calls | How precisely Claude selects tools |
| **Lines in SKILL.md** | <300 (hard limit: 500) | Shorter = better attention, less "lost in the middle" |

### F1 Score for Trigger Accuracy

```
F1 = 2 * (precision * recall) / (precision + recall)

precision = correct triggers / all triggers (includes false positives)
recall = correct triggers / all cases where skill should trigger

Target: F1 > 0.85
```

---

## 9. Anti-Patterns Catalog

### Critical (breaks skill functionality)

| # | Anti-Pattern | Symptom | Fix |
|---|-------------|---------|-----|
| 1 | **Vague description** | Skill never triggers, invisible to Claude | Rewrite with WHAT + WHEN + specific keywords |
| 2 | **Missing WHEN clause** | Undertriggering - Claude doesn't know activation conditions | Add explicit trigger contexts to description |
| 3 | **Wrong file naming** | Skill not discovered | Must be exactly `SKILL.md`, directory in kebab-case |
| 4 | **XML tags in frontmatter** | Prompt injection vulnerability | Remove all angle brackets from frontmatter |
| 5 | **Deep nested references** | Claude reads files incompletely | Keep references 1 level deep from SKILL.md |

### Major (degrades quality significantly)

| # | Anti-Pattern | Symptom | Fix |
|---|-------------|---------|-----|
| 6 | **Oversized SKILL.md** (>500 lines) | Instructions get lost, "lost in the middle" effect | Split into SKILL.md (<500) + references/ |
| 7 | **Redundant context** | Token waste, slower processing | Remove anything Claude already knows |
| 8 | **No error handling** | Claude punts to user on failures | Add recovery procedures for common failures |
| 9 | **Overtriggering** | Context pollution for unrelated queries | Add anti-definitions, narrow description scope |
| 10 | **Missing examples** | Inconsistent output across sessions | Add 3-5 concrete input/output pairs |

### Minor (reduces effectiveness)

| # | Anti-Pattern | Symptom | Fix |
|---|-------------|---------|-----|
| 11 | **AI slop** | Token waste on filler language | Remove "Let's dive in", hedging, unnecessary verbosity |
| 12 | **Inconsistent terminology** | Claude gets confused | Pick one term per concept, use consistently |
| 13 | **Too many options** | Decision paralysis | Provide one default approach + escape hatch |
| 14 | **Wrong point of view** | Discovery problems | Always third person in description |
| 15 | **Hardcoded credentials** | Security vulnerability | Use environment variables |
| 16 | **Duplicate info** between SKILL.md and references | Token waste | Single source of truth per concept |
| 17 | **README.md inside skill folder** | Violates standard, confuses navigation | All docs in SKILL.md or references/ |
| 18 | **Windows-style paths** | Breaks on Unix systems | Always use forward slashes |
| 19 | **No validation loops** | Errors not caught early | Add validate -> fix -> repeat cycles |
| 20 | **Magic numbers in scripts** | Claude can't adjust parameters | Document and justify every constant |

---

## 10. Universal Scoring Rubric

Score each dimension 0-5. Total possible: 100 points (20 dimensions x 5 points).

### Dimension 1: Structural Compliance (20 points)

| Criterion | 0 | 1-2 | 3 | 4-5 |
|-----------|---|-----|---|-----|
| **File naming** | Wrong filename or casing | Some issues | SKILL.md correct, minor folder issues | Perfect: SKILL.md, kebab-case dir |
| **Directory structure** | No structure | Flat files | Scripts/references exist but unorganized | Clean progressive disclosure hierarchy |
| **Frontmatter validity** | Missing or broken YAML | Missing required fields | Name + description present, minor issues | All fields valid, optional fields where needed |
| **Size compliance** | >1000 lines | 500-1000 lines | 300-500 lines | <300 lines, well-split with references |

### Dimension 2: Description Quality (20 points)

| Criterion | 0 | 1-2 | 3 | 4-5 |
|-----------|---|-----|---|-----|
| **Specificity** | "Helps with things" | Generic but has some keywords | Specific WHAT | Precise WHAT with domain keywords |
| **Trigger conditions** | No WHEN clause | Vague when-to-use | Clear WHEN with some triggers | Comprehensive WHEN + anti-definitions |
| **Point of view** | First person "I help" | Mixed | Mostly third person | Consistently third person |
| **Length optimization** | Too short (<20 chars) or too long (>1024) | Suboptimal length | Good length, could be tighter | Optimal: maximum information density within 1024 chars |

### Dimension 3: Instruction Density (20 points)

| Criterion | 0 | 1-2 | 3 | 4-5 |
|-----------|---|-----|---|-----|
| **Token efficiency** | Explains what Claude knows | Some redundancy | Mostly unique knowledge | Only procedural knowledge Claude lacks |
| **Action orientation** | Passive, descriptive | Mixed | Mostly imperative | Fully imperative: "Use", "Run", "Check" |
| **AI slop** | Pervasive filler | Noticeable filler | Occasional | Zero filler, every sentence earns its tokens |
| **Terminology consistency** | 3+ terms for same concept | 2 terms for same concept | Mostly consistent | One term per concept throughout |

### Dimension 4: Completeness (20 points)

| Criterion | 0 | 1-2 | 3 | 4-5 |
|-----------|---|-----|---|-----|
| **Examples** | None | 1-2 abstract examples | 3 concrete examples | 5+ realistic input/output pairs |
| **Error handling** | None | Mentions errors exist | Documents common failures | Full recovery procedures with scripts |
| **Edge cases** | Not addressed | Mentioned | Documented | Documented with handling instructions |
| **Workflows** | No structure | Linear steps | Steps with checkpoints | Checklist pattern with feedback loops |

### Dimension 5: Runtime Performance (20 points)

| Criterion | 0 | 1-2 | 3 | 4-5 |
|-----------|---|-----|---|-----|
| **Trigger accuracy** | <50% | 50-70% | 70-90% | >90% with F1 > 0.85 |
| **Output consistency** | Different every run | Some variation | Mostly consistent | Identical structure 5/5 runs |
| **Token consumption** | More tokens than no-skill | Same as no-skill | 20-50% reduction | >50% reduction vs baseline |
| **Freedom calibration** | Mismatch (low freedom for flexible tasks or vice versa) | Partial match | Good match for main use case | Perfect match across all use cases |

### Grading Scale

| Score | Grade | Meaning |
|-------|-------|---------|
| 90-100 | A | Production-ready, reference quality |
| 75-89 | B | Good quality, minor improvements possible |
| 60-74 | C | Functional but needs optimization |
| 40-59 | D | Significant issues, needs rework |
| 0-39 | F | Fundamentally broken, rebuild required |

---

## 11. Community Example Review: code-writing Skill

### The Skill

A community member reported spending 2 months refining this skill. Let's evaluate it against our rubric.

```yaml
---
name: code-writing
description: |
  Universal quality coding process: plan, TDD, reviews.
  Use whenever code needs to be written - ad-hoc or as part of a task.
  Use when: "write code", "implement", etc.
  For planning tasks -> tech-spec-planning skill.
  For specs -> user-spec-planning skill.
---
```

### Evaluation

#### Structural Compliance: 16/20

| Criterion | Score | Notes |
|-----------|-------|-------|
| File naming | 5/5 | Presumably correct (SKILL.md in code-writing/) |
| Directory structure | 4/5 | References `references/universal-patterns.md` and `references/testing-guide.md` - good progressive disclosure |
| Frontmatter validity | 4/5 | Name and description present, valid format |
| Size compliance | 3/5 | ~110 lines in SKILL.md body - well within limits. However, reads 6+ external files at startup which could be heavy |

#### Description Quality: 14/20

| Criterion | Score | Notes |
|-----------|-------|-------|
| Specificity | 4/5 | "Universal quality coding process: plan, TDD, reviews" - clear WHAT |
| Trigger conditions | 4/5 | Has explicit "Use when" with keywords + anti-definitions pointing to other skills |
| Point of view | 3/5 | Description is acceptable but body mixes imperative with passive |
| Length optimization | 3/5 | Description is good but could include more trigger keywords |

#### Instruction Density: 14/20

| Criterion | Score | Notes |
|-----------|-------|-------|
| Token efficiency | 3/5 | "Clarify ambiguities - ask user if unclear" - Claude knows this. "Handle edge cases" - generic. Some padding |
| Action orientation | 4/5 | Mostly imperative: "Parse Requirements", "Extract what needs to be built" |
| AI slop | 4/5 | Minimal filler, mostly actionable content |
| Terminology consistency | 3/5 | Mixes "requirements", "acceptance criteria", "what done looks like" |

#### Completeness: 13/20

| Criterion | Score | Notes |
|-----------|-------|-------|
| Examples | 1/5 | **Zero input/output examples.** This is the biggest weakness. No example of what a good commit message looks like, what test output looks like, what a "Checkpoint" output should contain |
| Error handling | 3/5 | "Fix any failures" mentioned but no specific recovery procedures |
| Edge cases | 2/5 | "Handle edge cases explicitly" - but doesn't describe which edge cases |
| Workflows | 5/5 | Excellent: 3-phase workflow with checkpoints, parallel reviews, final verification checklist |

#### Runtime Performance: estimated 14/20

| Criterion | Score | Notes |
|-----------|-------|-------|
| Trigger accuracy | 4/5 | Good trigger words in description + anti-definitions for related skills |
| Output consistency | 3/5 | Checkpoints help but lack of examples means variable output format |
| Token consumption | 3/5 | Reads 6+ files at Phase 1 regardless of task complexity - some may be unnecessary |
| Freedom calibration | 4/5 | Good: high freedom for code decisions, medium for process (TDD), structured phases |

### Total Score: 71/100 (Grade C+)

### Verdict

This is a **functional skill with a solid workflow architecture** but significant room for improvement. The 2-month refinement shows in the excellent 3-phase structure with checkpoints and parallel reviews. However:

**Strengths:**
- Well-structured 3-phase workflow (Preparation -> Implementation -> Post-work)
- Progressive disclosure with references (testing-guide.md, universal-patterns.md)
- Anti-definitions pointing to related skills (tech-spec-planning, user-spec-planning)
- Verification checklist at the end
- Parallel review agents (code-reviewer, security-auditor, test-reviewer)
- Graceful file reading ("skip if file missing")

**Critical improvements needed:**

1. **Add 3-5 concrete examples** - What does a good Checkpoint output look like? What does the Summary section produce? Without examples, Claude will produce different formats each time.

2. **Remove redundant instructions** - "Handle edge cases explicitly", "Comment WHY, not WHAT", "No hardcoded secrets" are things Claude already knows. These waste tokens.

3. **Reduce Phase 1 file reads** - Reading 6+ files for every code task is heavy. Consider: which of these are truly needed for a one-line bug fix vs a new feature? Add conditions.

4. **Add error recovery specifics** - "Fix any failures" is not actionable. What specific errors occur? What's the recovery path for each?

5. **Tighten description** - Add more trigger keywords and consider adding trigger conditions for different scales of work (quick fix vs feature implementation).

---

## 12. Quick Reference Card

### Before Writing a Skill

```
[ ] Identified a gap Claude can't cover without the skill
[ ] Created 3+ test scenarios (positive, negative, edge case)
[ ] Measured baseline (without skill): success rate, tokens, time
```

### YAML Frontmatter Checklist

```
[ ] name: kebab-case, <64 chars, no reserved words
[ ] description: <1024 chars, third person
[ ] description contains WHAT + WHEN + anti-definitions
[ ] No XML angle brackets
[ ] allowed-tools set if needed (least privilege)
[ ] disable-model-invocation: true if dangerous operation
```

### SKILL.md Body Checklist

```
[ ] <500 lines (target <300)
[ ] Only procedural knowledge Claude doesn't have
[ ] Imperative form throughout
[ ] 3-5 concrete input/output examples with realistic data
[ ] Error handling with specific recovery procedures
[ ] Consistent terminology (one term per concept)
[ ] References to external files with description of WHEN to read each
[ ] No AI slop, no filler, no general explanations
[ ] Workflows as copyable checklists
[ ] Feedback loops for quality-critical operations
```

### Directory Checklist

```
[ ] Folder in kebab-case
[ ] File is SKILL.md (exact casing)
[ ] No README.md in skill folder
[ ] References max 1 level deep
[ ] Forward slashes in all paths
[ ] Scripts handle errors explicitly (don't punt to Claude)
[ ] No hardcoded credentials or secrets
[ ] Long reference files have table of contents at top
```

### Post-Creation Checklist

```
[ ] Tested with 10-20 relevant queries (trigger rate >90%)
[ ] Tested with 10-20 irrelevant queries (false positive rate <5%)
[ ] Run same request 5 times (output format consistent)
[ ] Compared token usage with/without skill (improvement?)
[ ] Tested with different models if using multiple (Haiku, Sonnet, Opus)
[ ] No redundancy between SKILL.md and references
```

---

## Appendix A: Gold Standard Repositories for Comparison

| Repository | Type | What to Learn |
|------------|------|---------------|
| [anthropics/skills](https://github.com/anthropics/skills) | Official | Progressive disclosure pattern, script architecture |
| [obra/superpowers](https://github.com/nichochar/superpowers) | Community (27.9k stars) | Battle-tested methodology skills, TDD, debugging |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | Curated (12k stars) | Quality gate: only community-proven skills |
| [Sentry Skills](https://github.com/getsentry/skills) | Enterprise | Code review, security, enterprise patterns |

## Appendix B: Automated Evaluation Tools

| Tool | Type | What it Does |
|------|------|-------------|
| **cc-plugin-eval** | Runtime testing | 4-stage pipeline: analysis -> scenario generation -> execution -> scoring |
| **SkillCheck** (free tier) | Static analysis | Structure validation, naming, YAML linting, broken references |
| **SkillCheck** (Pro) | Static + quality | Anti-slop detection (0-100), security scanning, token budget analysis |

## Appendix C: Activation Problem and Hooks

Even perfect skills may be ignored 50-80% of the time without hooks. Activation rates by method:

| Method | Trigger Rate | Notes |
|--------|-------------|-------|
| Baseline (no hooks) | ~20-55% | Claude often skips skills for base knowledge |
| Simple instruction hook | ~50-59% | Marginal improvement |
| LLM-Eval hook (API-based) | ~67-80% | Haiku pre-classifies queries, risk of hallucinated skill names |
| **Forced-Eval hook** | **84-100%** | Gold standard: Claude must evaluate EVERY skill before executing |

The forced-eval approach works via `UserPromptSubmit` hook that injects mandatory skill evaluation into context. Claude must list all available skills, mark YES/NO with reason for each, then proceed. This is the recommended approach for production deployments.
