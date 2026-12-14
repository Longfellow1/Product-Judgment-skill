# Product Judgment

<p align="center">
  <img src="./assets/hero.webp" alt="Product Judgment hero banner: the title beside a black-and-white photo of a rock on a pale background, with the line “An agent implementation inspired by Yu Jun’s Product Methodology”" width="100%">
</p>

**Judge the demand before writing the PRD.**

I turned the core product-judgment methods from *Yu Jun's Product Methodology* into a demand-review workflow that an agent can execute directly.

At its core is one question: **is this demand actually worth building?**

It is an agent skill (`SKILL.md`) for product managers and AI agents to review a product idea, feature request, or requirement before writing the PRD. Install it with `npx skills add` (command below); it can be used with Claude Code, Codex, or other agent workflows that support skills.

[中文](README.md) · [SKILL.md](SKILL.md) · [Examples](examples/) · [Methodology](references/yu-jun-methodology.md) · [Evaluation](EVALUATION.md)

---

## Install in one command

Before writing another PRD, test whether the user problem is real, the evidence is credible, and the feature is worth building.

```bash
npx skills add Longfellow1/Product-Judgment-skill --skill product-judgment
```

> The skill ID is `product-judgment` (the GitHub repository name is different). Requires Node.js/npm; the CLI fetches the skill directly from GitHub. No npm publishing required.

[![skills.sh page for product-judgment](https://skills.sh/b/Longfellow1/Product-Judgment-skill)](https://skills.sh/Longfellow1/Product-Judgment-skill)

**Try it:** "Our competitor launched AI search. Should we add it? Challenge the evidence and issue a build / validate / reject verdict."


## Why this exists

AI makes PRDs, prototypes, and code cheaper. But it also makes **fake demand easier to ship fast**.

Many projects fail not because they cannot be built, but because nobody answered these questions early enough:

- Who is the real user?
- At what specific moment are they stuck?
- How do they solve the problem today?
- Does the new experience outweigh the old experience and switching cost?
- Is the evidence strong enough for the resource commitment?

Product Judgment moves these questions in front of the roadmap, PRD, and engineering work.

---

## A typical example

### Input

> Our competitor launched AI Search. We should ship it too or users will leave.

### It does not start with

- which model to use
- where the search entry should live
- how fast the team can ship
- how to write the PRD

### It starts with judgment

```text
Verdict: VALIDATE FIRST
Evidence: L0
Pattern: Competitor Anxiety

The trigger is “the competitor shipped it,” not an observed user problem in a search task.
“Users will leave” is still an assumption, not evidence.
```

Then it asks what is actually failing in the current search experience, whether users abandon tasks because of it, whether the failures cluster in high-value scenarios, and whether a lower-cost solution already exists.

→ [Full example: competitor feature](examples/competitor-feature.md)

---

## Core judgment framework

### 1. Anchor the user and the moment

Before judging any demand, answer three questions:

```text
Who is using it?
At what specific moment are they stuck?
How do they solve it today?
```

### 2. Evaluate user value

```text
User Value = New Experience - Old Experience - Replacement Cost
```

A stronger feature does not automatically create more user value. Migration, learning, trust, and workflow change all carry real cost.

### 3. Interrogate critical assumptions

The skill makes the assumptions behind a demand explicit and grades the evidence behind them:

| Level | Evidence |
|---|---|
| L0 | Internal opinion, executive preference, competitor move |
| L1 | User statements, interviews, complaints |
| L2 | Small-sample behavioral observation, usability testing |
| L3 | Real usage data, conversion, A/B testing |
| L4 | Payment, renewal, commercial validation |

### 4. Forecast the failure

Instead of saying “there are risks,” it describes **how the product is likely to fail over the coming months if the current logic is wrong**, from a user and product perspective.

### 5. Produce a clear verdict

```text
BUILD
VALIDATE FIRST
DE-SCOPE
REFRAME
KILL
```

No “it depends.” A verdict should change only when new evidence appears.

---

## Four modes

### Quick Judgment

For everyday product discussions, ideas, and demand sanity checks.

> “We want to build an AI weekly-report feature. Is it worth doing?”

Give the context to an agent running this skill. It anchors the user scenario first, then executes the judgment workflow.

### Formal Review

For project gates, team reviews, or decisions that need a durable record.

```bash
python scripts/demand-check.py
python scripts/demand-check.py --scan
python scripts/demand-check.py --from docs/prd.md
python scripts/demand-check.py --feature "AI meeting assistant"
```

It outputs `JUDGMENT.md`, preserving *why* a demand was approved, reframed, delayed, or rejected.

### Direction Setting

For situations where the direction is resisted, scope is expanding, or the current solution feels wrong but the next direction is unclear.

The skill first identifies whether the resistance comes from evidence, communication, resources, or the direction itself, then recommends the next move.

### Usage Review

For when the demand is settled and a deliverable is about to be handed to someone else: what must the recipient do, does the evidence support delivery, and what happens if a critical step fails?

> “An administrator can export the file. How does a visitor retrieve it?”

→ [Recipient handoff example](examples/recipient-handoff.md). Proofreading or formatting alone does not call for product judgment.

---

## How it differs from PRD skills

| | PRD writing / PRD review skills | Product Judgment |
|---|---|---|
| When | The PRD is being written or is done | Before the PRD |
| Question answered | Is the document complete and clear? | Is this demand worth building? |
| Output | PRD text or edit suggestions | A verdict, an evidence level and the next validation step |
| Basis | Templates and checklists | User value equation, evidence levels, failure forecast |

They chain well: run Product Judgment first, and write the PRD once the verdict is BUILD.

---

## When to use it

**Good fit:**

- before starting a new feature or product
- before writing the PRD
- roadmap trade-offs
- “our competitor has it, should we build it too?”
- “leadership wants it, but user value is unclear”
- scope convergence
- demand gates in fast AI / agent product development

**Not for:**

- writing a full PRD
- technical architecture review
- pure UI or copy polish
- engineering implementation after demand is already validated

---

## Install and use

```bash
npx skills add Longfellow1/Product-Judgment-skill --skill product-judgment

# Optional: clone the full source repository
git clone https://github.com/Longfellow1/Product-Judgment-skill.git
cd Product-Judgment-skill
```

The core skill is [`SKILL.md`](SKILL.md). It can be used with Claude Code, Codex, or other agent workflows that support reusable skills or system-instruction injection.

Repository structure:

```text
Product-Judgment-skill/
├── SKILL.md
├── README.md
├── README.en.md
├── assets/
│   └── hero.webp
├── references/
├── examples/
├── scripts/
│   └── demand-check.py
└── templates/
    ├── JUDGMENT.md
    └── CLAUDE.md
```

---

## Method source and attribution

This skill is **based on core ideas from *Yu Jun's Product Methodology* and related public product thinking**, especially the user model, user value, transaction model, and product decision-making, reorganized here into an executable workflow for AI agents.

Thanks to Yu Jun and his colleagues for sharing a product methodology that is practical enough to serve as a real basis for product design and trade-offs.

This is not a summary of the book and does not reproduce the original text. It is an independent implementation for practical demand review.

**This is an unofficial project and is not affiliated with, authorized by, or endorsed by Yu Jun.**

See [`references/yu-jun-methodology.md`](references/yu-jun-methodology.md) for the methodology notes used by the skill.

---

## Companion skill

Once the demand is valid and development begins, AI coding can easily turn into “everything looks like a nail”: patches accumulate, fixes spread, and the real question becomes which layer should own the badcase. Take a look at:

**[Principled Simplicity · 大道至简](https://github.com/Longfellow1/Principled-Simplicity-skill)**  
*Fix the layer, not the case.*

---

## License

Apache-2.0 · [LICENSE](LICENSE)

---

More from the author: [Penpal](https://github.com/Longfellow1/penpal) (the local memory all your AIs share, served over MCP to Claude Code, Codex and Cursor) · [CorpusFlow](https://github.com/Longfellow1/CorpusFlow) (corpus workbench for LLM fine-tuning and eval data)
