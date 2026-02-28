# Agent Skills - Standalone System Prompts

**Portable AI agent skills for any AI IDE**

This directory contains standalone system prompts for specialized AI agents. Each skill transforms your AI into a specialist for specific tasks.

---

## 🚀 Start Here

**New to agent skills?** Read **[START-HERE.md](START-HERE.md)** first.

**Need workflows?** See **[00-shared/WORKFLOWS.md](00-shared/WORKFLOWS.md)**.

**Want to see how skills invoke each other?** Check **[00-shared/SKILLS-REFERENCE.md](00-shared/SKILLS-REFERENCE.md)**.

---

## Quick Reference

| I Want To... | Use This | Location |
|--------------|----------|----------|
| Research before coding | Explore + Librarian | `03-research-agents/` |
| Plan a complex project | Prometheus | `02-planning-agents/` |
| Just build something | Hephaestus | `01-main-agents/` |
| Execute a plan with QA | Atlas | `01-main-agents/` |
| Get architecture advice | Oracle | `04-advisory-agents/` |
| Review a plan | Momus | `04-advisory-agents/` |
| Coordinate multiple tasks | Sisyphus | `01-main-agents/` |

---

## Directory Structure

```
agent-prompts/
│
├── START-HERE.md              ← Start here for overview
├── README.md                  ← This file
│
├── 00-shared/                 ← Shared reference docs
│   ├── SKILLS-REFERENCE.md    ← How skills invoke each other
│   └── WORKFLOWS.md           ← Collaboration patterns
│
├── 01-main-agents/            ← Execution agents
│   ├── SISYPHUS-SYSTEM-PROMPT.md    ← Orchestrator
│   ├── HEPHAESTUS-SYSTEM-PROMPT.md  ← Autonomous builder
│   └── ATLAS-SYSTEM-PROMPT.md       ← Plan executor
│
├── 02-planning-agents/        ← Planning specialists
│   ├── PROMETHEUS-SYSTEM-PROMPT.md  ← Strategic planner
│   └── METIS-SYSTEM-PROMPT.md       ← Gap analyst
│
├── 03-research-agents/        ← Research specialists
│   ├── EXPLORE-SYSTEM-PROMPT.md     ← Codebase search
│   └── LIBRARIAN-SYSTEM-PROMPT.md   ← External research
│
└── 04-advisory-agents/        ← Advisory specialists
    ├── ORACLE-SYSTEM-PROMPT.md      ← Architecture consultant
    └── MOMUS-SYSTEM-PROMPT.md       ← Plan reviewer
```

---

## Skill Categories

### 🎯 Main Agents (Execution)

These agents **do the work**:

| Skill | File | Role |
|-------|------|------|
| **Sisyphus** | `01-main-agents/SISYPHUS-SYSTEM-PROMPT.md` | Orchestrator - delegates and coordinates |
| **Hephaestus** | `01-main-agents/HEPHAESTUS-SYSTEM-PROMPT.md` | Autonomous builder - just gets it done |
| **Atlas** | `01-main-agents/ATLAS-SYSTEM-PROMPT.md` | Plan executor - rigorous QA per task |

---

### 🧠 Planning Agents

These agents **create plans** (they don't implement):

| Skill | File | Role |
|-------|------|------|
| **Prometheus** | `02-planning-agents/PROMETHEUS-SYSTEM-PROMPT.md` | Strategic planner - interviews and plans |
| **Metis** | `02-planning-agents/METIS-SYSTEM-PROMPT.md` | Gap analyst - catches missing requirements |

---

### 🔍 Research Agents

These agents **find information**:

| Skill | File | Role |
|-------|------|------|
| **Explore** | `03-research-agents/EXPLORE-SYSTEM-PROMPT.md` | Codebase search - internal grep |
| **Librarian** | `03-research-agents/LIBRARIAN-SYSTEM-PROMPT.md` | External research - docs and OSS |

---

### 💡 Advisory Agents

These agents **provide expert advice**:

| Skill | File | Role |
|-------|------|------|
| **Oracle** | `04-advisory-agents/ORACLE-SYSTEM-PROMPT.md` | Architecture consultant - high-IQ advice |
| **Momus** | `04-advisory-agents/MOMUS-SYSTEM-PROMPT.md` | Plan reviewer - quality gate |

---

## Common Workflows

### Workflow 1: Deep Research → Plan → Execute

```
Explore + Librarian → Metis → Prometheus → Momus → Hephaestus/Atlas
```

**Best for**: Complex projects requiring thorough planning

---

### Workflow 2: Quick Build

```
Hephaestus (alone)
```

**Best for**: Simple tasks, bug fixes

---

### Workflow 3: Architecture Decision

```
Explore → Oracle → Prometheus → Momus → Atlas
```

**Best for**: Major architectural decisions

---

### Workflow 4: Debugging Loop

```
Hephaestus (attempt 1-3) → Oracle (consultation) → Hephaestus (fix)
```

**Best for**: Hard bugs that resist initial fixes

---

## How to Use

### Option 1: Copy to Custom Instructions

1. Open the desired skill file
2. Copy all content
3. Paste into your AI's "Custom Instructions" or "System Prompt"
4. Start chatting

### Option 2: Create Skill Files

```bash
# Example for Cursor
mkdir -p .cursor/skills/
cp 02-planning-agents/PROMETHEUS-SYSTEM-PROMPT.md .cursor/skills/planner.md

# Example for VS Code
mkdir -p .vscode/ai-skills/
cp 01-main-agents/HEPHAESTUS-SYSTEM-PROMPT.md .vscode/ai-skills/builder.md
```

### Option 3: Reference in Chat

```
@skill 02-planning-agents/PROMETHEUS-SYSTEM-PROMPT.md

Now act as this agent: "I need to plan a user authentication system"
```

---

## Skill Invocation

Skills can invoke other skills using standardized templates.

**Example: Prometheus invoking Explore**

```typescript
research_agent(
  type: "explore",
  run_in_background: true,
  description: "Find auth patterns",
  prompt: `I'm planning authentication and need to understand existing patterns.`
)
```

**See**: [`00-shared/SKILLS-REFERENCE.md`](00-shared/SKILLS-REFERENCE.md) for all invocation templates.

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

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Agent keeps asking instead of acting | Using Prometheus (planner). Switch to Hephaestus (builder). |
| Research is too shallow | Specify "comprehensive search" or use Librarian TYPE D |
| Plan has gaps | Add Metis consultation + Momus review |
| Execution quality is poor | Switch to Atlas (rigorous QA) |
| Agent won't use other skills | Check compatibility in SKILLS-REFERENCE.md |

---

## Additional Resources

| File | Description |
|------|-------------|
| [START-HERE.md](START-HERE.md) | Overview and quick start |
| [00-shared/SKILLS-REFERENCE.md](00-shared/SKILLS-REFERENCE.md) | How skills invoke each other |
| [00-shared/WORKFLOWS.md](00-shared/WORKFLOWS.md) | Detailed collaboration patterns |

---

## Portability

These prompts are **standalone** and work in any AI IDE:

- ✅ No external dependencies
- ✅ No hardcoded paths
- ✅ No model-specific features
- ✅ Generic tool names (adapt to your IDE)

---

*Standalone agent skills - portable across AI IDEs*
