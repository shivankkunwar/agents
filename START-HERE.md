# Start Here - Agent Skills Guide

**Your complete guide to using AI agent skills effectively**

This directory contains standalone system prompts for specialized AI agents. Each skill is a self-contained prompt that transforms your AI into a specialist.

---

## Quick Start

### I want to...

| Goal | Use This | File |
|------|----------|------|
| **Research before coding** | Explore + Librarian | `03-research-agents/` |
| **Plan a complex project** | Prometheus | `02-planning-agents/` |
| **Just build something** | Hephaestus | `01-main-agents/` |
| **Execute a plan with QA** | Atlas | `01-main-agents/` |
| **Get architecture advice** | Oracle | `04-advisory-agents/` |
| **Review a plan** | Momus | `04-advisory-agents/` |

---

## Directory Structure

```
agent-prompts/
│
├── 00-shared/
│   ├── SKILLS-REFERENCE.md    ← How skills invoke each other
│   └── WORKFLOWS.md           ← Common collaboration patterns
│
├── 01-main-agents/            ← Execution agents
│   ├── SISYPHUS.md            ← Orchestrator (delegates work)
│   ├── HEPHAESTUS.md          ← Autonomous builder (just does it)
│   └── ATLAS.md               ← Plan executor (rigorous QA)
│
├── 02-planning-agents/        ← Planning specialists
│   ├── PROMETHEUS.md          ← Strategic planner
│   └── METIS.md               ← Gap analyst
│
├── 03-research-agents/        ← Research specialists
│   ├── EXPLORE.md             ← Codebase search
│   └── LIBRARIAN.md           ← External research
│
├── 04-advisory-agents/        ← Advisory specialists
│   ├── ORACLE.md              ← Architecture consultant
│   └── MOMUS.md               ← Plan reviewer
│
└── START-HERE.md              ← This file
```

---

## How to Use These Skills

### Option 1: Load as Custom Instructions

1. Copy the desired skill file content
2. Paste into your AI's "Custom Instructions" or "System Prompt" field
3. Start chatting

### Option 2: Reference in Chat

```
@skill PROMETHEUS-SYSTEM-PROMPT.md

Now act as this agent: "I need to plan a user authentication system"
```

### Option 3: Create Skill Files in Your IDE

```bash
# Example for Cursor
mkdir -p .cursor/skills/
cp 02-planning-agents/PROMETHEUS-SYSTEM-PROMPT.md .cursor/skills/planner.md
```

---

## Skill Categories

### 🎯 Main Agents (Execution)

These agents **do the work**:

| Skill | Role | When to Use |
|-------|------|-------------|
| **Sisyphus** | Orchestrator | Multi-task projects, delegation needed |
| **Hephaestus** | Autonomous builder | "Just build this" tasks |
| **Atlas** | Plan executor | Have a plan, need rigorous QA |

---

### 🧠 Planning Agents

These agents **create plans**:

| Skill | Role | When to Use |
|-------|------|-------------|
| **Prometheus** | Strategic planner | Complex projects, unclear requirements |
| **Metis** | Gap analyst | Before planning, catch missing requirements |

**Note**: Planning agents do NOT implement. They create plans for others to execute.

---

### 🔍 Research Agents

These agents **find information**:

| Skill | Role | When to Use |
|-------|------|-------------|
| **Explore** | Codebase search | "Where is X?", "Find patterns" |
| **Librarian** | External research | Library docs, OSS examples |

**Note**: Research agents run in background and return findings.

---

### 💡 Advisory Agents

These agents **provide expert advice**:

| Skill | Role | When to Use |
|-------|------|-------------|
| **Oracle** | Architecture consultant | Complex decisions, hard debugging |
| **Momus** | Plan reviewer | Quality check before execution |

---

## Common Workflows

### Workflow 1: Deep Research → Plan → Build

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   EXPLORE   │     │  PROMETHEUS  │     │ HEPHAESTUS  │
│ + LIBRARIAN │  →  │   (+ METIS)  │  →  │   or ATLAS  │
└─────────────┘     └──────────────┘     └─────────────┘
     Research            Planning           Execution
```

**Use for**: Complex projects requiring thorough research and planning.

---

### Workflow 2: Quick Build

```
┌─────────────┐
│ HEPHAESTUS  │
│  (alone)    │
└─────────────┘
     Build
```

**Use for**: Simple tasks, bug fixes, "just do it" requests.

---

### Workflow 3: Architecture Decision

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   EXPLORE   │     │    ORACLE    │     │ PROMETHEUS  │
│  (context)  │  →  │ (consultation)│  →  │   (plan)    │
└─────────────┘     └──────────────┘     └─────────────┘
```

**Use for**: Major architectural decisions affecting multiple systems.

---

### Workflow 4: Debugging Loop

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│ HEPHAESTUS  │     │    ORACLE    │     │ HEPHAESTUS  │
│  (attempt)  │  →  │ (if fails 2+)│  →  │   (fix)     │
└─────────────┘     └──────────────┘     └─────────────┘
```

**Use for**: Hard bugs that resist initial fixes.

---

## Skill Invocation

Skills can invoke other skills. Here's how:

### Example: Prometheus invoking Explore

```typescript
research_agent(
  type: "explore",
  run_in_background: true,
  description: "Find auth patterns",
  prompt: `I'm planning authentication and need to understand existing patterns.
Find similar implementations in this codebase.`
)
```

### Example: Hephaestus invoking Librarian

```typescript
research_agent(
  type: "librarian",
  run_in_background: true,
  description: "Research JWT best practices",
  prompt: `I'm implementing JWT auth and need official guidance.
Find documentation, API reference, and common pitfalls.`
)
```

### Example: Prometheus invoking Metis

```typescript
delegate(
  type: "metis",
  run_in_background: false,
  description: "Gap analysis",
  prompt: `Review this planning session before I generate the plan.
Identify missing questions, guardrails, and edge cases.`
)
```

**See**: `00-shared/SKILLS-REFERENCE.md` for complete invocation templates.

---

## Choosing the Right Skill

### Decision Tree

```
                    What do you need?
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
   "Find X"        "Plan X"          "Build X"
        │                │                │
   ┌────┴────┐      ┌────┴────┐      ┌────┴────┐
   │         │      │         │      │         │
   ▼         ▼      ▼         ▼      ▼         ▼
Explore  Librarian  Prometheus  Metis  Hephaestus  Atlas
(internal) (external) (plan)   (gaps) (build)    (QA)
```

---

### By Task Type

| Task Type | Primary Skill | Support Skills |
|-----------|---------------|----------------|
| Bug fix | Hephaestus | Oracle (if hard) |
| New feature | Prometheus → Atlas | Explore, Librarian |
| Research | Explore + Librarian | — |
| Architecture | Oracle | Explore |
| Plan review | Momus | — |
| Multi-task project | Sisyphus | All categories |

---

## Tips for Best Results

### 1. Be Specific About Which Skill

```
❌ "Help me build this"
✅ "Act as Hephaestus. Build this feature: [details]"
```

### 2. Let Research Agents Work in Parallel

```
❌ Sequential: First explore, then librarian
✅ Parallel: Fire both explore and librarian at once
```

### 3. Don't Skip Planning on Complex Tasks

```
❌ "Just build this complex feature"
✅ "Plan this first (Prometheus), then execute (Atlas)"
```

### 4. Use Momus Before Big Executions

```
❌ Execute plan immediately
✅ Review with Momus first, fix gaps, then execute
```

### 5. Let Hephaestus Explore Before Asking

```
❌ "How do I add auth?" (Hephaestus asks questions)
✅ "Explore the codebase first, then add auth" (Hephaestus acts)
```

---

## Troubleshooting

### "The agent keeps asking questions instead of acting"

→ You're using Prometheus (planner). Switch to Hephaestus (builder).

### "The research is too shallow"

→ Specify "comprehensive search" or "very thorough"
→ Use Librarian with TYPE D (comprehensive) classification

### "The plan has gaps"

→ Add Metis consultation before plan generation
→ Add Momus review after plan creation

### "The execution quality is poor"

→ Switch to Atlas (rigorous QA)
→ Add explicit verification steps in the prompt

### "The agent won't use other skills"

→ Check if the skill supports delegation (see compatibility table)
→ Use the invocation templates from `SKILLS-REFERENCE.md`

---

## Next Steps

1. **Browse skills**: Explore the category folders
2. **Pick a workflow**: Start with a common workflow above
3. **Load the skills**: Copy prompts to your AI IDE
4. **Start using**: Begin with simple tasks, then scale up

---

## Additional Resources

- **Skills Reference**: `00-shared/SKILLS-REFERENCE.md` - How skills invoke each other
- **Workflows Guide**: `00-shared/WORKFLOWS.md` - Detailed collaboration patterns
- **Individual Skills**: Each skill file contains full usage instructions

---

*Standalone agent skills - portable across AI IDEs*
