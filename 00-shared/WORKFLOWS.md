# Agent Workflows Guide

**Detailed collaboration patterns for multi-skill workflows**

This guide shows how to combine multiple agent skills for complex tasks.

---

## Workflow Catalog

### W1: Deep Research → Plan → Execute

**Best for**: Complex projects requiring thorough research and planning

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW: RESEARCH → PLAN → BUILD            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Step 1: EXPLORE + LIBRARIAN (parallel)                        │
│          ↓                                                       │
│  Step 2: METIS (gap analysis)                                   │
│          ↓                                                       │
│  Step 3: PROMETHEUS (create plan)                               │
│          ↓                                                       │
│  Step 4: MOMUS (review plan)                                    │
│          ↓                                                       │
│  Step 5: HEPHAESTUS or ATLAS (execute)                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### Step-by-Step

**Step 1: Parallel Research**

```typescript
// Fire both research agents simultaneously
research_agent(type="explore", run_in_background=true,
  description: "Find existing patterns",
  prompt: `I'm planning to build [feature] and need to understand existing patterns.
Find 2-3 similar implementations in this codebase.
Document: directory structure, naming conventions, exports, dependencies.`)

research_agent(type="librarian", run_in_background=true,
  description: "Research best practices",
  prompt: `I'm implementing [technology] and need authoritative guidance.
Find official docs, API reference, recommended patterns, common pitfalls.`)

// Wait for both to complete, synthesize findings
```

**Step 2: Gap Analysis**

```typescript
delegate(type="metis", run_in_background=false,
  description: "Gap analysis before planning",
  prompt: `Review research findings:
[Summarize explore results]
[Summarize librarian results]

Identify:
1. Questions I should ask the user
2. Guardrails needed
3. Scope creep risks
4. Missing acceptance criteria`)
```

**Step 3: Create Plan**

```typescript
// Load Prometheus skill
// User interview based on research
// Generate plan to plans/{feature}.md
```

**Step 4: Plan Review**

```typescript
delegate(type="momus", run_in_background=false,
  description: "Plan quality review",
  prompt: "plans/{feature}.md")

// If REJECT: Fix issues and resubmit
// If OKAY: Proceed to execution
```

**Step 5: Execute**

Option A - Autonomous:
```typescript
delegate(type="hephaestus", run_in_background=false,
  description: "Build the feature",
  prompt: `Execute this plan: plans/{feature}.md

**Requirements**:
- Explore before each task
- Run verification after each change
- Don't stop until 100% complete`)
```

Option B - Rigorous QA:
```typescript
delegate(type="atlas", run_in_background=false,
  description: "Execute plan with QA",
  prompt: `Execute this plan: plans/{feature}.md

**Verification Requirements**:
- Read every changed file
- Run diagnostics, build, tests
- Hands-on QA for user-facing changes`)
```

---

### W2: Quick Build (No Planning)

**Best for**: Simple tasks, bug fixes, straightforward features

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW: QUICK BUILD                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  HEPHAESTUS (alone)                                             │
│  - Explores codebase                                            │
│  - Implements directly                                          │
│  - Verifies own work                                            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### Single Prompt

```typescript
// Load Hephaestus skill

User: "Fix the login bug - users can't authenticate with valid credentials"

// Hephaestus will:
// 1. Explore auth code
// 2. Diagnose the issue
// 3. Fix minimally
// 4. Verify with tests
// 5. Not stop until complete
```

#### When to Use

- ✅ Single file changes
- ✅ Bug fixes with clear symptoms
- ✅ Small features (<30 min work)
- ✅ Well-understood problems

#### When NOT to Use

- ❌ Complex multi-file features
- ❌ Architecture decisions needed
- ❌ Requirements unclear
- ❌ High-risk changes

---

### W3: Architecture Decision

**Best for**: Major architectural decisions affecting multiple systems

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW: ARCHITECTURE                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Step 1: EXPLORE (codebase analysis)                           │
│          ↓                                                       │
│  Step 2: ORACLE (consultation)                                  │
│          ↓                                                       │
│  Step 3: PROMETHEUS (detailed plan)                             │
│          ↓                                                       │
│  Step 4: MOMUS (plan review)                                    │
│          ↓                                                       │
│  Step 5: ATLAS (execute with QA)                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### Step-by-Step

**Step 1: Codebase Analysis**

```typescript
research_agent(type="explore", run_in_background=true,
  description: "Analyze current architecture",
  prompt: `I'm planning architectural changes and need to understand current design.
Find: module boundaries, dependency direction, key abstractions, integration points.
Map the top-level architecture.`)
```

**Step 2: Oracle Consultation**

```typescript
delegate(type="oracle", run_in_background=false,
  description: "Architecture consultation",
  prompt: `Architecture consultation needed:

**Current State**: [from explore results]
**Goal**: [what we're trying to achieve]
**Constraints**: [time, team, tech stack]

Analyze:
- Options and trade-offs
- Long-term implications
- Risks and mitigations

Provide single recommendation with action plan.`)
```

**Step 3-5**: Continue with planning workflow (W1)

---

### W4: Debugging Loop

**Best for**: Hard bugs that resist initial fixes

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW: DEBUGGING                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Attempt 1: HEPHAESTUS                                          │
│          ↓ (if fails)                                            │
│  Attempt 2: HEPHAESTUS (different approach)                     │
│          ↓ (if fails)                                            │
│  Attempt 3: HEPHAESTUS (another approach)                       │
│          ↓ (if fails)                                            │
│  ORACLE (consultation)                                          │
│          ↓                                                       │
│  HEPHAESTUS (fix with guidance)                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### Protocol

**Attempts 1-3**: Hephaestus tries different approaches

```typescript
// Load Hephaestus skill

// Attempt 1: Direct fix
User: "Fix the null pointer error in UserService"

// If fails, Hephaestus tries:
// - Different algorithm
// - Different pattern
// - Different library

// After 3 failures, STOP and consult Oracle
```

**Oracle Consultation**

```typescript
delegate(type="oracle", run_in_background=false,
  description: "Debugging consultation",
  prompt: `Debugging consultation needed:

**Problem**: [describe bug]
**Attempted**: 
  1. [Approach 1] - Failed because [reason]
  2. [Approach 2] - Failed because [reason]
  3. [Approach 3] - Failed because [reason]

**Current State**: [what you know now]

Analyze:
- What am I missing?
- Alternative approaches?
- Root cause hypothesis?`)
```

**Final Fix**

```typescript
// Resume Hephaestus with Oracle's guidance
delegate(type="hephaestus", run_in_background=false,
  description: "Fix with Oracle guidance",
  prompt: `Fix the bug using this guidance from Oracle:
[Oracle's analysis]

**Important**: Follow the recommended approach.`)
```

---

### W5: Plan Review Only

**Best for**: When you already have a plan and need quality check

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW: PLAN REVIEW                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  MOMUS (review existing plan)                                   │
│          ↓                                                       │
│  If OKAY: Proceed to execution                                  │
│  If REJECT: Fix issues → Re-review                              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### Single Prompt

```typescript
// Load Momus skill

delegate(type="momus", run_in_background=false,
  description: "Plan quality review",
  prompt: "plans/my-plan.md")

// Output will be:
// - OKAY: Plan is executable
// - REJECT: List of 1-3 blocking issues
```

---

### W6: Multi-Task Coordination

**Best for**: Projects with many independent tasks

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW: MULTI-TASK                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Step 1: PROMETHEUS (create plan with parallel waves)          │
│          ↓                                                       │
│  Step 2: MOMUS (review plan)                                    │
│          ↓                                                       │
│  Step 3: SISYPHUS (orchestrate execution)                      │
│          ↓                                                       │
│  Sisyphus delegates to categories:                              │
│  - visual-engineering → Frontend tasks                          │
│  - deep-research → Complex logic                                │
│  - quick → Simple fixes                                         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Workflow Selection Guide

### By Project Size

| Project Size | Workflow | Skills |
|--------------|----------|--------|
| **Tiny** (<1 hour) | W2: Quick Build | Hephaestus |
| **Small** (1-4 hours) | W2: Quick Build | Hephaestus |
| **Medium** (1-2 days) | W1: Research→Plan→Build | All |
| **Large** (3+ days) | W1 + W6: Multi-task | All + Sisyphus |

---

### By Task Type

| Task Type | Workflow | Skills |
|-----------|----------|--------|
| Bug fix | W4: Debugging | Hephaestus, Oracle |
| New feature | W1: Full workflow | All |
| Research only | W1 Steps 1-2 | Explore, Librarian |
| Architecture | W3: Architecture | Explore, Oracle, Prometheus |
| Plan review | W5: Review only | Momus |
| Multi-task | W6: Coordination | Prometheus, Momus, Sisyphus |

---

### By Urgency

| Urgency | Workflow | Notes |
|---------|----------|-------|
| **ASAP** | W2: Quick Build | Skip planning, just build |
| **Today** | W2 or W1 (abbreviated) | Light planning |
| **This week** | W1: Full workflow | Full research + plan |
| **No rush** | W1 + W5: With review | Maximum quality |

---

## Workflow Anti-Patterns

### ❌ Skipping Research on Complex Tasks

```
WRONG:
User: "Build authentication"
AI: Starts coding immediately

RIGHT:
User: "Build authentication"
AI: "Let me first explore existing patterns and research best practices"
     → Fires explore + librarian
     → Then plans
```

---

### ❌ Using Planner for Execution

```
WRONG:
Load Prometheus → "Build this feature"
Prometheus: "I can't implement, I'm a planner"

RIGHT:
Load Prometheus → "Plan this feature"
Then load Hephaestus → "Execute the plan"
```

---

### ❌ Skipping Review on Big Plans

```
WRONG:
Prometheus creates 50-task plan → Execute immediately
Result: Missing requirements discovered mid-execution

RIGHT:
Prometheus creates plan → Momus reviews → Fix gaps → Execute
Result: Plan is complete before execution starts
```

---

### ❌ Not Using Session Continuity

```
WRONG:
delegate(type="explore", prompt="Find auth patterns")
// Gets result
delegate(type="explore", prompt="Also find error handling")
// Fresh session, re-explores everything

RIGHT:
const session = delegate(type="explore", prompt="Find auth patterns")
delegate(session_id=session.id, prompt="Also find error handling")
// Same session, builds on previous context
```

---

## Workflow Templates (Copy-Paste)

### Template 1: Full Project Workflow

```markdown
## Phase 1: Research
- [ ] Explore codebase for patterns
- [ ] Librarian research on [technology]
- [ ] Synthesize findings

## Phase 2: Planning
- [ ] Metis gap analysis
- [ ] Prometheus interview
- [ ] Generate plan
- [ ] Momus review
- [ ] Fix gaps

## Phase 3: Execution
- [ ] Execute with [Hephaestus/Atlas]
- [ ] Verify each task
- [ ] Final QA
```

---

### Template 2: Quick Bug Fix

```markdown
## Bug Fix Workflow

1. **Explore** the affected code
2. **Diagnose** root cause
3. **Fix** minimally
4. **Verify** with tests + diagnostics
5. **Report** completion with evidence
```

---

### Template 3: Architecture Decision

```markdown
## Architecture Workflow

1. **Explore** current architecture
2. **Oracle** consultation on options
3. **Document** decision with rationale
4. **Prometheus** creates migration plan
5. **Atlas** executes migration
```

---

## Next Steps

1. **Pick a workflow** from the catalog above
2. **Load the required skills** from their respective folders
3. **Follow the step-by-step** instructions
4. **Adapt** to your specific needs

---

*Standalone workflows - portable across AI IDEs*
