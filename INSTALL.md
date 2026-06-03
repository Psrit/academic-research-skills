# Installing Academic Research Skills for QoderCLI

This repository provides a QoderCLI-compatible layout. To use these skills and agents in your project:

## Quick Install

```bash
# Clone the repo (qodercli-adaptation branch)
git clone -b qodercli-adaptation https://github.com/Imbad0202/academic-research-skills.git /tmp/ars

# Copy skills into your project
cp -r /tmp/ars/skills/*  YOUR_PROJECT/.qoder/skills/

# Copy agents into your project
cp -r /tmp/ars/agents/*  YOUR_PROJECT/.qoder/agents/
```

Or, for user-level availability across all projects:

```bash
cp -r /tmp/ars/skills/*  ~/.qoder/skills/
cp -r /tmp/ars/agents/*  ~/.qoder/agents/
```

## What You Get

### 4 Skills

| Skill | Location | Purpose |
|-------|----------|---------|
| `deep-research` | `.qoder/skills/deep-research/SKILL.md` | 13-agent research team: lit review, systematic review, Socratic guidance |
| `academic-paper` | `.qoder/skills/academic-paper/SKILL.md` | 12-agent paper writing: IMRaD, bilingual abstracts, LaTeX/DOCX/PDF |
| `academic-paper-reviewer` | `.qoder/skills/academic-paper-reviewer/SKILL.md` | 7-agent peer review: 5 reviewers + EIC decision |
| `academic-pipeline` | `.qoder/skills/academic-pipeline/SKILL.md` | Full 10-stage orchestrator: research → write → review → revise |

### 38 Agents

All agents are flattened into `.qoder/agents/` with prefixed names:

- `deep-research-*` (13 agents) — research, bibliography, synthesis, etc.
- `academic-paper-*` (12 agents) — drafting, formatting, citation, etc.
- `academic-paper-reviewer-*` (7 agents) — EIC, methodology, domain reviewers
- `academic-pipeline-*` (5 agents) — orchestrator, state tracker, integrity
- `shared-compliance` (1 agent) — PRISMA-trAIce + RAISE compliance checks

## Usage

After installation, skills activate automatically when QoderCLI detects matching intent in your prompt. You can also invoke agents explicitly:

```
@deep-research-research-question Help me formulate a research question about AI in education
@academic-paper-draft-writer Write the methodology section based on the research plan
@academic-paper-reviewer-eic Review this paper as a journal editor
```

## Directory Structure

```
your-project/.qoder/
├── agents/
│   ├── deep-research-bibliography.md
│   ├── deep-research-research-question.md
│   ├── academic-paper-draft-writer.md
│   ├── academic-paper-reviewer-eic.md
│   ├── academic-pipeline-pipeline-orchestrator.md
│   ├── shared-compliance.md
│   └── ... (38 total)
└── skills/
    ├── deep-research/
    │   ├── SKILL.md
    │   ├── references/
    │   ├── templates/
    │   └── examples/
    ├── academic-paper/
    │   ├── SKILL.md
    │   ├── references/
    │   ├── templates/
    │   └── examples/
    ├── academic-paper-reviewer/
    │   ├── SKILL.md
    │   ├── references/
    │   ├── templates/
    │   └── examples/
    ├── academic-pipeline/
    │   ├── SKILL.md
    │   ├── references/
    │   └── examples/
    └── shared/                    # Cross-skill contracts, schemas, rubrics
        ├── contracts/
        ├── references/
        └── ...
```
