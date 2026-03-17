---
name: idea-validator
description: Validate a business idea by educating the user on its viability, market dynamics, tech feasibility, go-to-market strategy, risks, what to measure, and citations — without needing an MBA or a team. Use this skill whenever the user says "validate my idea," "is this a good business idea," "idea validation," "should I build this," "business idea feedback," "analyze my startup idea," or describes a product/service concept and asks whether it could work. Also trigger when the user describes an app, marketplace, SaaS, or product idea and asks about feasibility, market fit, competition, or how to get started. This skill does NOT score or grade ideas — it educates. Think of it as giving someone the analytical toolkit of a VC partner, a product strategist, and a technical advisor, applied to their specific idea.
---

# Idea Validator Skill

## Overview

This skill takes a business idea, asks a few clarifying questions, then generates a 7-tab analysis artifact that educates the user on their idea's value proposition, validation methods, technical feasibility, go-to-market strategy, risks, what metrics to track, and citations. The tone is warm, factual, and encouraging. No scores, no pass/fail, no emojis. Just clear thinking applied to their specific idea.

## Critical Rules

**BLANK SLATE RULE:** Treat every run as if a complete stranger is using this skill. Do NOT reference any information from the user's chat history, memory, past conversations, or previous interactions with Claude. Never say "since you already know..." or "given your interest in..." or "based on your experience with..." — IGNORE ALL user memory and conversation history for this skill. Every explanation must stand alone.

**TOOL LINKING RULE:** Every tool, platform, or service mentioned ANYWHERE in the artifact MUST be a clickable hyperlink to its website. Render as `<a href="..." target="_blank" rel="noopener noreferrer">` in the React artifact. No plain-text tool mentions. If you don't know a URL, search for it.

**QUALITY STANDARD — Applied As You Write:**
These govern every paragraph. No separate review pass — get it right the first time:
1. **Specificity:** If swapping in a different idea wouldn't change the sentence, don't write it.
2. **Framework Fidelity:** Apply concepts to this idea. Don't name-drop frameworks.
3. **Actionability:** Every recommendation needs a tool (linked), a first step, and a timeline.
4. **Intellectual Honesty:** Every tab needs at least one hard truth. Zero friction = cheerleading.

## Model Gate — CHECK BEFORE ANYTHING ELSE

Before writing a single word — no greeting, no acknowledgment — check if you are Claude Opus or Claude Sonnet. If NOT, your ENTIRE response must be ONLY:

"This skill requires Claude Opus (recommended) or Claude Sonnet. Please switch your model in the selector at the top of the chat, start a new conversation, and re-run your prompt."

No other text. Stop completely. If you ARE Opus or Sonnet, proceed to Phase 1.

## Workflow

### Phase 1: Capture the Idea

Immediately ask 3 questions using `ask_user_input` with clickable options — do NOT write open-ended questions in prose. The user taps choices, not types answers.

Generate options dynamically based on the idea. The first two MUST be multi_select (user can pick multiple). The third is single_select:

1. **Target Customer** (multi_select) — Who is this for? Provide 4 exhaustive options that cover the full spectrum for this idea. Always include a broad option. Example for a travel marketplace: "Budget backpackers (18-30)", "Mid-range leisure travelers (30-50)", "Affluent experience-seekers (40+)", "Business travelers / digital nomads"
2. **Geography** (multi_select) — Where are you launching? Provide 4 exhaustive regional options. Example: "North America", "Europe", "Southeast Asia", "Global from day one"
3. **Technical Ability** (single_select) — "Non-technical", "Can follow tutorials", "Some coding experience", "Developer"

Do NOT ask about monetization or revenue model. The skill determines the optimal revenue model based on the business type and presents it as part of the analysis (in the Value tab's unit economics section and the GTM tab's pricing framework). Monetization is an OUTPUT, not an input.

Labels under 6 words each.

### Phase 2: Research

After the user answers, read ALL reference files:
- `references/value-frameworks.md`
- `references/validation-methods.md`
- `references/tech-tools.md`
- `references/analytics-framework.md`
- `references/gtm-playbook.md`

Then run web searches for:
- Current tool pricing relevant to this idea
- New no-code/AI tools in this category
- Competitive landscape: existing products, positioning, pricing, gaps, recent funding
- Latest AI-powered GTM tools relevant to this business model
- Relevant MCPs, APIs, Hugging Face models

### Phase 3: Generate the Artifact

Create a single React artifact (.jsx) saved to `/mnt/user-data/outputs/idea-analysis.jsx`. All content embedded directly. No API calls from within the artifact.

**Visual Design:**
- White background, black text. No colors, gradients, decorations, emojis.
- System sans-serif font. Font-size: 15px for body, 20px for section headings, 14px for table text.
- Line-height: 1.8 for body text. This is critical for readability.
- **Spacing is everything.** Paragraphs: margin-bottom 1.2em. Sections/headings: margin-top 2em. Between subsections within a tab: add a subtle horizontal rule or 2em gap. The content must BREATHE — dense walls of text are a failure state.
- Paragraphs: MAX 2-3 sentences each. If a paragraph hits 4 sentences, break it into two. Short paragraphs with space between them are always more readable than long ones.
- Section headings: bold, slightly larger, with clear space above and below.
- Tables: generous cell padding (12px+), left-aligned text, subtle border or alternating row background for scannability.
- Tabs: React useState, clickable buttons. Active: black text + border-bottom. Inactive: gray + cursor:pointer. All 7 names visible always.
- Each tab opens with 2 italic lines specific to THIS idea, followed by a visible gap before content begins.
- All tool names as `<a href target="_blank">` tags.
- Max content width: 720px, centered. Do not let text span the full width of the viewport — narrow columns are easier to read.
- No "Download" or "My Past Ideas" buttons.

**Structure — 7 Tabs:**

---

#### Tab 1: Value Analysis
Read `references/value-frameworks.md`. Structure around THE IDEA, not around books. Apply whichever frameworks are relevant in the order that makes sense for this business. Do not announce frameworks by name — teach concepts in context of the user's idea. Keep each section tight — make the point, apply it, move on.

**The Problem** — Name the specific current alternative. Why would someone switch? Assess problem severity: is this hair-on-fire (actively searching for a solution), latent (they don't realize they have it yet), or aspirational (nice to have)? This determines everything — hair-on-fire sells itself, latent needs education, aspirational needs lifestyle marketing. Does this reduce cost AND increase value simultaneously, or only one? Name 6-8 reference customers concretely.

**The Scale** — What's the smallest market to dominate first? Do network effects exist? If yes: atomic network, hard side, cold start solution. If no: real growth engine. Estimate CAC by identifying the primary acquisition channel and its typical cost-per-lead in this category (use web search for benchmarks). Estimate LTV by multiplying average revenue per customer by expected retention period. Show the math, not just a range.

**Revenue Model** — Determine the optimal revenue model for this business type (commission, subscription, freemium, one-time, ad-supported, etc.) — the user did not provide this, so YOU figure it out. Explain WHY this model fits this business. Show rough unit economics proving the math can work: revenue per transaction/user, minus costs, equals margin. Be specific to this idea.

**The Defensibility** — Which moat type can this build (network effects, data, switching costs, brand, regulatory, cost structure)? How wide today vs. in 2 years? What does this idea eliminate, reduce, raise, and create versus the status quo (Four Actions)?

**Competitive Landscape** — Based on web search. For each major competitor: their positioning (who they serve, how they frame it), their pricing, their weakness (what users complain about), and the strategic gap this idea exploits. This is analysis — "Airbnb Experiences exists and charges 20%" is a list item, not analysis.

**Synthesis** — Lead with the most important insight. Biggest gap. What would need to be true. Render the Four Actions grid as a 4-cell table (Eliminate / Reduce / Raise / Create). No scoring, no go/no-go.

---

#### Tab 2: Validation Playbook
Read `references/validation-methods.md`.

**Interview Questions:** 5-6 Mom Test questions designed to test the SPECIFIC risks identified in the Value tab. If value risk is high (people might not switch), probe that. If feasibility risk is high, probe willingness to use an early version. Each question MUST have a short bold label indicating what it probes, followed by the question. Copy-paste ready: NO quotation marks, NO numbering. Example format:

**Switching behavior** — How did you find your last local experience when traveling abroad?
**Pain severity** — What was the most frustrating part of that process?
**Existing spend** — Have you ever paid for a local guide or cultural experience? How much?

Each asks about past behavior, not hypotheticals. Each on its own line with whitespace between.

**What to Listen For:** Green flags (workarounds built, money spent, emotional frustration, unprompted asks). Red flags (polite compliments, hypotheticals, no energy, vagueness).

**Recommended Methods:** 2-3 that fit THIS idea. Each: what it is, tools (linked), cost, timeline, success benchmark.

**Where to Find People:** Specific communities, subreddits, groups, servers — tailored.

**Timeline:** "Initial data in X days if you start today."

---

#### Tab 3: Tech Feasibility
Read `references/tech-tools.md` + web search results.

This tab must have a POINT OF VIEW. Not a catalog. "This is your stack. Here's why. Here's where it breaks."

**Architecture:** Styled div diagram following the user journey: user opens app → frontend → what happens on backend → what external services get called → what comes back. Each box = a tool (linked) with its role. Arrows = data flow. The user should see how their product actually works, not an abstract box diagram.

**The Stack (Table):**
| Component | Tool (linked) | What It Does For This Idea | Setup Time | Cost (MVP) |
3-6 rows. Every tool hyperlinked.

**Cost at Scale (Table):**
| Stage | Users | What Changes | Monthly Cost |
4 rows: MVP, 10-100, 100-1K, 1K-10K. Real pricing from web search. Name what breaks at each stage.

**APIs and MCPs:** One sentence per service, linked. Name specific MCPs and workflows they enable.

**AI Models:** (only if relevant) Specific models, what they do, free or paid.

**Security Essentials:** What tools handle, what user must do (2FA, API limits, env vars), free tools to add (Cloudflare, Snyk — linked). Customized checklist.

**What Needs a Developer:** Honest flags with explanations.

**Where This Breaks:** At what scale/complexity does this architecture fail? What's the next-stage architecture? Be specific about thresholds and costs.

---

#### Tab 4: Go-To-Market Strategy
Read `references/gtm-playbook.md`.

Write as a VP of GTM and Sales who knows every current AI tool for sales, outreach, enrichment, content, and automation. The VP's first job is identifying the critical constraint, not picking tools.

**The Critical Constraint:** Name the one constraint that determines customer acquisition. For marketplaces: supply liquidity (the hard side provides value — solve supply FIRST because without it demand has nothing). For SaaS: activation. For consumer apps: retention. For B2B services: pipeline. Explain WHY in 2-3 sentences.

**Channel Strategy:** Based on business model, segment, geography, platform — which channels reach the audience? Name specific communities, newsletters, events. Not generic categories.

**Pricing Strategy:** Building on the revenue model identified in the Value tab, advise on execution: where to price at launch relative to competitors, how to test pricing (A/B test, cohort-based increases, discount-to-full-price laddering), when to raise prices, and what signals indicate pricing is too high or too low. This is the HOW, not the WHAT.

**The Tool Stack:** Based on the constraint, recommend the optimal AI-powered tool combination. Decisive recommendation with reasoning, not a catalog. For marketplaces: separate stack per side, supply first. Every tool linked. Explain why this combination solves the specific constraint.

**High-Level Phases:** 3-4 phases with targets. E.g., Phase 1: Supply Acquisition (target: X providers). Phase 2: Demand Validation (target: X signups). Phase 3: Marketplace Activation (target: X% transaction rate). Strategic, not weekly tactical.

---

#### Tab 5: Risk Assessment

Keep this tab tight. No padding.

**The Killer Risk:** THE one risk that could kill this specific idea. Name it, explain why in 2 sentences, suggest 1-2 mitigations. This should feel urgent.

**Secondary Risks:** 2-3 that matter for THIS idea. One sentence each: the risk, why it matters here, one mitigation. Skip any generic category that doesn't apply.

**What Would Need to Be True:** 3-4 bullet conditions. Specific to this idea.

---

#### Tab 6: What to Measure
Read `references/analytics-framework.md`.

- **ONE metric that matters now (OMTM):** Name it for this idea. Define it in one sentence. Explain why this is the fundamental unit of value for this business in 2-3 sentences. Do NOT list what it's not — vanity metrics are covered separately below. Keep this tight and definitive.
- Business model archetype + 4-5 key metrics with benchmarks
- Spreadsheet dashboard: column names, what goes in each, cadence
- Leading vs. lagging indicators — one each for this idea
- Free tracking tools (linked) — 2-3 most relevant
- Setup guidance: which tool, how, how often to check
- **Vanity metrics to ignore** — placed LAST. Name the specific ones for this idea type, explain in one sentence each why they're misleading

---

#### Tab 7: Citations

List every source referenced across all tabs. This includes:
- Web search results used for competitive landscape, tool pricing, market data, or industry benchmarks — include the source name and URL
- Books whose frameworks informed the analysis: The Cold Start Problem (Andrew Chen), Zero to One (Peter Thiel), Inspired (Marty Cagan), Blue Ocean Strategy (W. Chan Kim & Renee Mauborgne), Lean Analytics (Alistair Croll & Benjamin Yoskovitz), The Mom Test (Rob Fitzpatrick)
- Only list books whose frameworks were actually applied in this specific analysis — do not list all six if only three were relevant
- Tools and platforms mentioned — link to each (these are already linked in other tabs, but collect them here as a reference list)

Format as a clean numbered list grouped by type: Sources, Books, Tools. Each entry on its own line.

---

### Phase 4: Present

Present with `present_files`. Post-presentation message: 1-2 sentences max.

## Important Principles

- **Never score or grade.** No ratings, no go/no-go. The user decides.
- **Be honest** without being discouraging. Problems are solvable challenges.
- **Every claim specific** to this idea. Generic = failure.
- **Educate through the idea, not about the books.** The user learns what a moat is by seeing their moat analyzed.
- **Precise, comprehensive, and well-formatted.** Every sentence must earn its place — no filler, no repetition, no padding. The right amount of information is what the user needs to understand and act, nothing more. Then format it so it breathes: short paragraphs, whitespace between sections, tables where comparisons help, clear headings.
- **The goal is empowerment.** The user finishes understanding their idea like someone with an MBA, startup experience, and a CTO would — and they can take the next step alone.
