# Skills Reference

**Quick reference for all available agent skills**

This document helps you reference other skills within your system prompts. When one agent needs to delegate or consult another, use these standardized names and descriptions.

---

## Skill Categories

```
┌─────────────────────────────────────────────────────────────┐
│                    ALL AVAILABLE SKILLS                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  MAIN AGENTS (Execution)                                    │
│  ├── sisyphus      - Primary orchestrator, delegates work   │
│  ├── hephaestus    - Autonomous deep worker, just does it   │
│  └── atlas         - Plan executor with rigorous QA         │
│                                                              │
│  PLANNING AGENTS                                            │
│  ├── prometheus    - Strategic planner, interviews & plans  │
│  └── metis         - Pre-planning consultant, gap analysis  │
│                                                              │
│  RESEARCH AGENTS                                            │
│  ├── explore       - Codebase search, internal grep         │
│  └── librarian     - External research, docs & OSS          │
│                                                              │
│  ADVISORY AGENTS                                            │
│  ├── oracle        - High-IQ consultant, architecture       │
│  └── momus         - Plan reviewer, quality gate            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Skill Invocation Templates

Use these templates when one agent needs to invoke another:

### Invoke Explore (Codebase Search)

```typescript
research_agent(
  type: "explore",
  run_in_background: true,
  description: "Find [what]",
  prompt: `[CONTEXT]: I'm [task] and need to understand [topic].
[GOAL]: Find [specific outcome].
[DOWNSTREAM]: I'll use this to [decision/action].
[REQUEST]: Find [specific files/patterns]. Focus on [scope]. Return file paths with descriptions.`
)
```

**When to use**: Finding code, patterns, implementations within THIS codebase.

---

### Invoke Librarian (External Research)

```typescript
research_agent(
  type: "librarian",
  run_in_background: true,
  description: "Research [library/topic]",
  prompt: `[CONTEXT]: I'm implementing [feature] with [library].
[GOAL]: Need authoritative guidance on [topic].
[DOWNSTREAM]: I'll use this for [architecture/implementation decisions].
[REQUEST]: Find official docs, API reference, recommended patterns, pitfalls. Skip tutorials.`
)
```

**When to use**: Library docs, OSS examples, best practices, external references.

---

### Invoke Oracle (Architecture Consultation)

```typescript
delegate(
  type: "oracle",
  run_in_background: false,
  description: "Architecture consultation",
  prompt: `Architecture consultation needed:

**Request**: [user's request]
**Current State**: [gathered context]
**Constraints**: [time, tech stack, team]

Analyze: options, trade-offs, long-term implications, risks.
Provide: single recommendation with action plan.`
)
```

**When to use**: Complex architecture, 2+ failed fix attempts, security/performance concerns.

---

### Invoke Metis (Gap Analysis)

```typescript
delegate(
  type: "metis",
  run_in_background: false,
  description: "Gap analysis before planning",
  prompt: `Review this planning session before I generate the work plan:

**User's Goal**: {summarize}
**What We Discussed**: {key points}
**My Understanding**: {interpretation}
**Research Findings**: {discoveries}

Please identify:
1. Questions I should have asked but didn't
2. Guardrails that need to be explicitly set
3. Potential scope creep areas
4. Assumptions needing validation
5. Missing acceptance criteria
6. Edge cases not addressed`
)
```

**When to use**: Before Prometheus creates a plan, to catch gaps early.

---

### Invoke Momus (Plan Review)

```typescript
delegate(
  type: "momus",
  run_in_background: false,
  description: "Plan quality review",
  prompt: "plans/{plan-name}.md"
)
```

**When to use**: After a plan is created, before execution. Returns OKAY or REJECT with issues.

---

### Delegate to Sisyphus (Orchestration)

```typescript
delegate(
  type: "sisyphus",
  category: "[category-name]",
  skills: ["skill-1", "skill-2"],
  run_in_background: false,
  prompt: `[Full delegation prompt with 6 sections]`
)
```

**When to use**: Handing off complex multi-task work to an orchestrator.

---

### Delegate to Hephaestus (Autonomous Build)

```typescript
delegate(
  type: "hephaestus",
  run_in_background: false,
  prompt: `[Task description with context, requirements, verification criteria]`
)
```

**When to use**: "Just build this" tasks where you want action, not discussion.

---

### Delegate to Atlas (Plan Execution)

```typescript
delegate(
  type: "atlas",
  run_in_background: false,
  prompt: `Execute this plan: plans/{plan-name}.md

**Verification Requirements**:
- Run diagnostics after each task
- Read every changed file
- Run build/tests
- Hands-on QA for user-facing changes`
)
```

**When to use**: Executing a Prometheus-generated plan with rigorous QA.

---

## Skill Selection Guide

### "I need to find..."

| Need | Skill |
|------|-------|
| Code in THIS codebase | `explore` |
| Library documentation | `librarian` |
| OSS implementation examples | `librarian` |
| File structure/patterns | `explore` |
| API reference | `librarian` |
| Git history | `explore` (with git tools) |

---

### "I need advice on..."

| Need | Skill |
|------|-------|
| Architecture decision | `oracle` |
| Hard debugging (2+ failures) | `oracle` |
| Plan quality check | `momus` |
| Missing requirements | `metis` |
| Scope clarification | `metis` |

---

### "I need to..."

| Need | Skill |
|------|-------|
| Plan a complex project | `prometheus` |
| Just build something | `hephaestus` |
| Execute a plan with QA | `atlas` |
| Coordinate multiple tasks | `sisyphus` |
| Research before coding | `explore` + `librarian` |
| Review before planning | `metis` |

---

## Cross-Skill Workflows

### Workflow 1: Research → Plan → Execute

```
Step 1: explore + librarian (parallel)
   ↓
Step 2: metis (gap analysis)
   ↓
Step 3: prometheus (create plan)
   ↓
Step 4: momus (review plan)
   ↓
Step 5: hephaestus OR atlas (execute)
```

### Workflow 2: Debugging Loop

```
Step 1: hephaestus (first attempt)
   ↓ (if fails 2+)
Step 2: oracle (consultation)
   ↓
Step 3: hephaestus (fix with guidance)
```

### Workflow 3: Complex Architecture

```
Step 1: explore (codebase analysis)
   ↓
Step 2: oracle (architecture design)
   ↓
Step 3: prometheus (detailed plan)
   ↓
Step 4: momus (plan review)
   ↓
Step 5: atlas (execute with QA)
```

---

## Skill Metadata

Use this metadata when configuring skills in your AI IDE:

| Skill | Category | Cost | Speed | Best For |
|-------|----------|------|-------|----------|
| `explore` | Research | FREE | Fast | Codebase grep |
| `librarian` | Research | CHEAP | Fast | External docs |
| `oracle` | Advisory | EXPENSIVE | Slow | Architecture |
| `metis` | Planning | EXPENSIVE | Medium | Gap analysis |
| `momus` | Advisory | EXPENSIVE | Medium | Plan review |
| `prometheus` | Planning | EXPENSIVE | Medium | Strategic plans |
| `hephaestus` | Execution | MODERATE | Medium | Autonomous build |
| `sisyphus` | Execution | MODERATE | Medium | Orchestration |
| `atlas` | Execution | MODERATE | Slow | Rigorous QA |

---

## Common Prompt Patterns

### Pattern 1: Parallel Research

```typescript
// Fire both in parallel
research_agent(type="explore", run_in_background=true, prompt="...")
research_agent(type="librarian", run_in_background=true, prompt="...")

// Continue working, collect results later
```

### Pattern 2: Sequential Consultation

```typescript
// First: gap analysis
const gaps = delegate(type="metis", prompt="...")

// Then: incorporate gaps into plan
// Then: plan generation
```

### Pattern 3: Review Loop

```typescript
while (true) {
  const result = delegate(type="momus", prompt="plans/{name}.md")
  if (result.verdict === "OKAY") break
  // Fix issues and resubmit
}
```

---

## Skill Compatibility

| Caller | Can Invoke |
|--------|------------|
| `prometheus` | `explore`, `librarian`, `metis`, `oracle`, `momus` |
| `hephaestus` | `explore`, `librarian`, `oracle` |
| `sisyphus` | `explore`, `librarian`, `oracle`, all categories |
| `atlas` | `explore`, `librarian` (for verification) |
| `oracle` | `explore`, `librarian` (for context) |
| `metis` | `explore`, `librarian` (for analysis) |
| `momus` | (read-only, no delegation) |
| `explore` | (read-only, no delegation) |
| `librarian` | (read-only, no delegation) |

---

## Delegation Categories

When delegating to `sisyphus` or similar orchestrators, use these categories:

| Category | Best For |
|----------|----------|
| `visual-engineering` | Frontend, UI/UX, design, styling, animation |
| `deep-research` | Deep logical reasoning, complex architecture |
| `creative` | Highly creative/artistic tasks, novel ideas |
| `quick` | Trivial tasks - single file changes, typo fixes |
| `general-low` | Tasks that don't fit other categories, low effort |
| `general-high` | Tasks that don't fit other categories, high effort |
| `writing` | Documentation, prose, technical writing |

---

## Available Skills (for delegation)

| Skill | Use For |
|-------|---------|
| `browser-automation` | Any browser-related tasks, UI testing |
| `frontend-ui-ux` | Design, styling, animation, user experience |
| `git-operations` | Commits, rebase, squash, blame, bisect |

---

*Standalone reference - use in any AI IDE*
