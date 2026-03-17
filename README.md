# Idea Validator — Claude Skill

A custom Claude skill that turns any business idea into a structured 7-tab analysis artifact. Built as a demonstration of Claude's Skills extensibility layer, prompt architecture, and AI-native UX design.

---

## What It Does

Type `Validate my idea: [your concept]` into Claude.ai and this skill takes over.

It asks three targeted clarifying questions — rendered as tap-to-select UI widgets, not open text fields — then runs web searches, reads five structured reference files, and generates a fully formatted React artifact covering every dimension a first-time founder needs to think through.

No scores. No pass/fail. No cheerleading. Just rigorous, idea-specific analysis that teaches you how to think about your idea the way a VC partner, product strategist, and CTO would.

---

## The 7 Tabs

| Tab | What It Covers |
|-----|---------------|
| **Value Analysis** | Problem severity, market size, revenue model, unit economics, competitive landscape, defensibility moats, Four Actions grid |
| **Validation Playbook** | 5 interview questions targeting past behavior, recommended validation methods, where to find early users, timeline to first signal |
| **Tech Feasibility** | Architecture diagram following the user journey, recommended stack with setup time and MVP cost, cost-at-scale table across 4 growth stages, AI models, APIs, MCPs, security checklist |
| **Go-To-Market Strategy** | Critical constraint identification, channel strategy, pricing execution, AI-powered tool stack, 3–4 phase GTM roadmap |
| **Risk Assessment** | The single killer risk, 2–3 secondary risks, conditions that must be true for this to work |
| **What to Measure** | One metric that matters now (OMTM), business model archetype, key metrics with benchmarks, leading vs. lagging indicators, free tracking tools, vanity metrics to ignore |
| **Citations** | Every web source, book framework applied, and tool referenced — grouped and linked |

---

## How It Works

### Skill Architecture

This skill is built on Anthropic's Claude Skills framework — a structured prompting layer that extends Claude's behavior with custom workflows, reference files, and output specifications.

The skill file (`SKILL.md`) defines:

- **Trigger logic** — natural language patterns that activate the skill automatically
- **Model gate** — enforces Claude Sonnet or Opus; blocks lower models with a hard stop
- **Phase-based workflow** — four sequential phases: capture → research → generate → present
- **Reference file system** — five structured markdown files the skill reads before generating output
- **Quality standards** — four rules applied inline during generation (specificity, framework fidelity, actionability, intellectual honesty)
- **Visual design spec** — full React artifact spec with typography, spacing, table layout, tab interaction, and link behavior
- **Anti-patterns** — explicit prohibitions on scoring, emoji, generic advice, and referencing user memory

### Reference Files

The skill loads five reference files before generating any output:

```
references/
├── value-frameworks.md       # Blue Ocean, network effects, moat types, unit economics
├── validation-methods.md     # Mom Test principles, interview design, signal interpretation
├── tech-tools.md             # No-code/AI stack options by use case
├── gtm-playbook.md           # Channel strategy, constraint-first GTM, pricing frameworks
└── analytics-framework.md   # OMTM, business model archetypes, metrics by stage
```

### Output

A `.jsx` React artifact rendered inside Claude.ai. All seven tabs are visible at all times. Every tool and platform mentioned is a live hyperlink. Max content width 720px. Line-height 1.8. Short paragraphs with mandatory whitespace between sections.

---

## Design Decisions Worth Noting

**Monetization is an output, not an input.** The skill deliberately does not ask users about their revenue model. It determines the optimal model based on business type and presents it as part of the analysis. This prevents anchoring bias and surfaces options founders may not have considered.

**Blank slate rule.** The skill explicitly ignores Claude's memory system for every run. This ensures every user gets the same quality of explanation regardless of their prior conversations — no assumptions, no skipped context.

**Tap-to-select over open text.** The clarifying questions use Claude's `ask_user_input` widget with multi-select options, not open text prompts. This reduces friction, ensures structured inputs, and produces more consistent outputs.

**Hard model gate.** If Claude detects it's running on a lower-tier model (Haiku), the entire response is a single sentence instructing the user to switch. No partial output. This protects output quality.

---

## Installation

1. Open [Claude.ai](https://claude.ai)
2. Go to **Settings → Skills**
3. Create a new skill and paste the contents of `SKILL.md`
4. Upload the five reference files from the `references/` folder
5. Start a new conversation and type: `Validate my idea: [your concept]`

---

## Example Prompt

```
Validate my idea: a subscription platform that connects independent 
fitness coaches with remote workers who want personalized home workout plans
```

Claude will ask three questions (target customer, geography, technical ability), then generate the full 7-tab artifact.

---

## Tech Stack

| Layer | Tool |
|-------|------|
| AI Runtime | Claude Sonnet / Opus via Claude.ai |
| Skill Framework | Anthropic Claude Skills |
| Artifact Format | React (.jsx) with useState tab switching |
| Research | Web search (live, called during skill execution) |
| Reference Layer | Structured markdown files (5 files) |

---

## About

Built by **Ananya Mohanty** — Customer-centric product and solutions expert with 8+ years across Meta Reality Labs, Dropbox, and Akamai. Currently targeting Solutions Engineer and Developer Relations roles at frontier AI companies.

This project demonstrates:
- Prompt architecture and structured skill design on the Claude platform
- AI-native UX thinking (constraint-first inputs, no-score output philosophy)
- Understanding of Claude's extensibility layer, reference file system, and artifact output spec
- Ability to ship polished, production-quality AI tooling without an engineering team

[LinkedIn](https://www.linkedin.com/in/ananya-mohanty-b7702066/) · [Substack](https://substack.com/@theladyvoyager)

---

*Built with Claude Skills on Anthropic's Claude.ai platform.*
