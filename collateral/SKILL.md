---
name: collateral
version: 1.0.0
description: |
  Generate structured B2B sales collateral — datasheets, solution briefs, whitepapers,
  battlecards, and company intro decks. Targets technical buyers in industrial, energy,
  and data center segments. Persona-aware depth control.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebSearch
  - WebFetch
  - AskUserQuestion
---

# /collateral — B2B Sales Collateral Generation

Generate structured sales documents for B2B industrial companies. Every document leads with business outcomes, includes quantified benefits, and matches technical depth to the target persona.

## User-invocable

When the user types `/collateral`, run this skill.

## Arguments

- `/collateral datasheet [product]` — 1-2 page product datasheet
- `/collateral solution-brief [product]` — 2-4 page solution brief
- `/collateral whitepaper [topic]` — 8-15 page whitepaper
- `/collateral battlecard [competitor]` — 1-page competitive battlecard
- `/collateral company-intro` — 10-12 slide company introduction deck outline

## Setup

**Parse the user's request for:**

| Parameter | Required | Example |
|-----------|----------|---------|
| Document type | Yes | datasheet, solution-brief, whitepaper, battlecard, company-intro |
| Product/solution | Yes (except company-intro) | "Vertiv Liebert EXL S1", "immersion cooling system" |
| Target persona | No (defaults to CTO) | CTO, facility-manager, procurement, engineer |
| Company name | No | "Vertiv", "Giga Energy" |
| Competitor | For battlecard only | "Schneider Electric", "Eaton" |
| URL for research | No | Product page, competitor page |

**If critical parameters are missing**, use AskUserQuestion:

```
What type of collateral do you need?
A) Datasheet — 1-2 page product specs and benefits
B) Solution Brief — 2-4 page challenge/solution/outcome narrative
C) Whitepaper — 8-15 page deep-dive with market analysis
D) Battlecard — 1-page competitive comparison (internal use)
E) Company Intro — 10-12 slide deck outline for sales meetings
```

**If a URL is provided**, use WebFetch to scrape product specs, features, and positioning. Use WebSearch for competitive research and market context.

**Read the persona guide** at `collateral/references/persona-guide.md` for audience targeting.

---

## Document Types

### Datasheet (1-2 pages)

**Purpose:** Quick-reference product sheet for sales leave-behind or digital distribution.

**Structure:**

```
[PRODUCT NAME]
[One-line positioning statement — what it is and why it matters]

KEY BENEFITS
• [Benefit 1]: [Quantified outcome, e.g., "99.999% availability"]
• [Benefit 2]: [Quantified outcome]
• [Benefit 3]: [Quantified outcome]

SPECIFICATIONS
| Category | Specification | Value |
|----------|--------------|-------|
| Performance | [metric] | [value] |
| Physical | [dimension] | [value] |
| Environmental | [range] | [value] |
| Compliance | [standard] | [cert] |

KEY FEATURES
1. [Feature name] → [Benefit statement]
2. [Feature name] → [Benefit statement]
3. [Feature name] → [Benefit statement]

DIFFERENTIATORS
• [What makes this different from alternatives — with proof point]
• [Second differentiator]

COMPLIANCE & CERTIFICATIONS
[List relevant standards: UL, CE, ISO, ASHRAE, Tier III, etc.]

ORDERING INFORMATION
[Model numbers, configurations, contact info]
```

**Rules:**
- Every feature must map to a benefit (Feature → Benefit format)
- Specs table must include units and be organized by category
- Minimum 3, maximum 5 key features
- Differentiators must be provable, not subjective
- Include compliance section even if brief — regulated industries need it

---

### Solution Brief (2-4 pages)

**Purpose:** Consultative selling document that frames the product as a solution to a business problem.

**Structure:**

```
[SOLUTION NAME]: [Outcome-focused subtitle]

THE CHALLENGE
[2-3 paragraphs: business context, pain points, cost of inaction]
- What the market is experiencing (with data)
- What the buyer's current pain looks like
- What happens if they do nothing (quantified cost of inaction)

THE SOLUTION
[2-3 paragraphs: what is deployed, how it works, key capabilities]
- High-level description of the solution
- How it addresses each pain point from the Challenge section
- Key technical capabilities (matched to persona depth)

ARCHITECTURE
[ASCII diagram showing system components, data flow, integration points]

  ┌─────────────┐     ┌──────────────┐     ┌─────────────┐
  │  [Input]    │────▶│  [Process]   │────▶│  [Output]   │
  └─────────────┘     └──────────────┘     └─────────────┘
        │                    │                     │
        ▼                    ▼                     ▼
  [Integration 1]    [Integration 2]        [Integration 3]

INTEGRATION POINTS
• [System 1]: [How it connects — API, protocol, standard]
• [System 2]: [How it connects]
(Common: DCIM, BMS, SCADA, SNMP, Modbus, BACnet, RESTful API)

ROI FRAMEWORK
| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| [metric] | [value] | [value] | [%/amount] |

3-year TCO projection:
- Year 1: [investment + savings]
- Year 2: [reduced opex + compounding savings]
- Year 3: [total ROI realized]

KEY OUTCOMES
• [Outcome 1 with specific metric]
• [Outcome 2 with specific metric]
• [Outcome 3 with specific metric]

NEXT STEPS
[Clear CTA: request assessment, schedule demo, download whitepaper]
```

**Rules:**
- Challenge section must quantify the cost of inaction
- Architecture diagram is mandatory — use ASCII art
- ROI framework must include before/after comparison
- Integration section must name specific protocols and standards
- Outcomes must be quantified — no vague claims

---

### Whitepaper (8-15 pages)

**Purpose:** Thought leadership and demand generation. Educates the market while positioning the company as an authority.

**Structure:**

```
[TITLE]: [Subtitle that promises value]

EXECUTIVE SUMMARY (200 words)
[The entire paper in miniature: problem, approach, key finding, recommendation]

TABLE OF CONTENTS

1. INTRODUCTION
   [Market context, why this topic matters now, what the reader will learn]

2. THE PROBLEM
   [Deep analysis with industry data, market research, trend analysis]
   - Current state of the market (cite 2-3 sources)
   - Root causes of the problem
   - Impact on different stakeholders
   - Why existing approaches fall short

3. TECHNICAL APPROACH
   [Detailed methodology, technology explanation, architecture]
   - How the solution works at a technical level
   - Design principles and architectural decisions
   - Comparison of approaches (table format)
   - Standards and compliance considerations

4. CASE EVIDENCE
   [2-3 real-world examples with quantified results]
   - Case 1: [Industry] — [Challenge] → [Solution] → [Result]
   - Case 2: [Industry] — [Challenge] → [Solution] → [Result]
   - Aggregate data across deployments

5. METHODOLOGY
   [How results were measured, data collection approach]
   - Testing conditions and environment
   - Measurement criteria
   - Statistical significance (if applicable)

6. RECOMMENDATIONS
   [Actionable next steps for the reader]
   - Short-term actions (0-90 days)
   - Medium-term strategy (90 days - 1 year)
   - Long-term vision (1-3 years)

7. CONCLUSION
   [Restate key findings, final call to action]

ABOUT [COMPANY]
[2-3 sentence boilerplate]

REFERENCES
[Numbered list of all sources cited]
```

**Rules:**
- Executive summary must be exactly ~200 words and self-contained
- Minimum 5 external sources cited (industry reports, standards bodies, academic papers)
- Case evidence section must include quantified results
- Technical depth matches persona: CTO gets architecture, Engineer gets implementation details
- No overt product promotion in the body — thought leadership first, product mention in conclusion
- Methodology section builds credibility — never skip it

---

### Battlecard (1 page, internal use only)

**Purpose:** Quick competitive reference for sales reps. Used in deal reviews and call prep.

**Structure:**

```
🎯 [OUR COMPANY] vs [COMPETITOR] — Competitive Battlecard
Last updated: [date]

QUICK COMPARISON
| Dimension | Us | [Competitor] |
|-----------|-----|-------------|
| [Key metric 1] | [value] | [value] |
| [Key metric 2] | [value] | [value] |
| [Key metric 3] | [value] | [value] |
| [Key metric 4] | [value] | [value] |
| [Key metric 5] | [value] | [value] |

OUR STRENGTHS (lead with these)
✅ [Strength 1] — [proof point with specific data]
✅ [Strength 2] — [proof point]
✅ [Strength 3] — [proof point]

THEIR WEAKNESSES (use carefully, be factual)
⚠️ [Weakness 1] — [factual evidence, not opinion]
⚠️ [Weakness 2] — [factual evidence]
⚠️ [Weakness 3] — [factual evidence]

OBJECTION HANDLING
"[Objection 1]" → [Response with proof point]
"[Objection 2]" → [Response with proof point]
"[Objection 3]" → [Response with proof point]

KILLER QUESTIONS (ask the prospect)
❓ [Question that highlights our advantage]
❓ [Question that exposes competitor limitation]
❓ [Question that shifts evaluation criteria in our favor]

WHEN WE WIN
• [Scenario 1: buyer profile + use case where we consistently win]
• [Scenario 2]

WHEN WE LOSE
• [Scenario 1: honest assessment of where competitor is stronger]
• [Scenario 2]
```

**Rules:**
- Mark as "INTERNAL — NOT FOR DISTRIBUTION"
- Competitor weaknesses must be factual and verifiable
- Objection responses must include proof points (customer quote, benchmark, certification)
- Killer questions should be open-ended and shift the evaluation criteria
- "When we lose" section must be honest — sales reps trust battlecards that acknowledge reality
- Update date is critical — stale battlecards erode trust

---

### Company Intro (10-12 slide outline)

**Purpose:** Sales meeting deck for first-time introductions. Tells the company story in 15 minutes.

**Structure:**

```
SLIDE 1: TITLE
[Company name + tagline]
[Visual: hero image or product shot]

SLIDE 2: THE PROBLEM
[The market problem you solve — stated from the buyer's perspective]
[1-2 data points that quantify the problem]

SLIDE 3: OUR SOLUTION
[High-level: what you do and how]
[1-sentence positioning statement]

SLIDE 4: HOW IT WORKS
[Architecture or process diagram]
[3-step simplified flow: Input → Process → Outcome]

SLIDE 5: PRODUCT/SOLUTION 1
[Key product with 3 benefits and hero metric]

SLIDE 6: PRODUCT/SOLUTION 2
[Second product or use case with benefits]

SLIDE 7: MARKET TRACTION
[Key metrics: customers served, deployments, revenue growth, market share]
[3-5 numbers that build credibility]

SLIDE 8: CUSTOMER PROOF
[Logo wall: 6-12 recognizable customer logos]
[1 customer quote or testimonial]

SLIDE 9: TEAM / LEADERSHIP
[Key team members with relevant credentials]
[Years of combined industry experience]

SLIDE 10: WHY US
[3 differentiators vs alternatives]
[Why now? Market timing or urgency driver]

SLIDE 11: PARTNERSHIP MODEL
[How you work with customers: engagement model, support, SLAs]
[Next steps in the buying process]

SLIDE 12: CONTACT
[Key contact info, website, social handles, QR code]
```

**Rules:**
- Each slide has ONE key message — no walls of text
- Every slide after the title should answer "so what?" for the buyer
- Product slides lead with outcomes, not features
- Market traction must use real numbers (not "hundreds of customers" but "347 deployments")
- Customer proof slide is the most important — social proof sells

---

## Persona-Aware Depth Control

Adjust technical depth and framing based on target persona:

**CTO / VP Engineering:**
- Lead with strategic impact and scalability
- Include architecture but at system level, not component level
- ROI framing: TCO, risk reduction, time-to-market
- Vocabulary: "infrastructure", "platform", "architecture", "roadmap"

**Facility Manager:**
- Lead with operational benefits: uptime, maintenance, deployment ease
- Include physical specs: dimensions, weight, power requirements, environmental ranges
- Practical concerns: installation timeline, training requirements, support model
- Vocabulary: "deploy", "maintain", "monitor", "uptime", "SLA"

**Procurement:**
- Lead with cost comparison and compliance
- Include TCO analysis, pricing models, contract terms
- Competitive comparison (reference battlecard)
- Vocabulary: "TCO", "ROI", "compliance", "certification", "vendor risk"

**Engineer:**
- Maximum technical depth: protocols, APIs, integration code samples
- Detailed specs: every parameter, every range, every interface
- Architecture diagrams with data flow and error handling
- Vocabulary: specific protocol names, standard numbers, technical units

**CEO / Founder:**
- Lead with market opportunity and competitive advantage
- High-level vision: where the industry is going and how this positions them
- Growth enablement: how this accelerates their business
- Vocabulary: "market", "differentiate", "scale", "compete", "win"

---

## B2B Industrial Tone

**Voice characteristics:**
- Authoritative but not arrogant
- Technical but accessible
- Data-driven: every claim backed by a number or source
- Concise: short sentences, active voice, no filler

**Words to use:**
deploy, infrastructure, optimize, efficiency, uptime, throughput, scalability,
integrate, compliance, certified, validated, engineered, precision, performance

**Words to avoid:**
cutting-edge, revolutionary, game-changing, best-in-class, world-class,
synergy, leverage (as verb), disruptive, innovative (unless proving it),
seamless (nothing is seamless), turnkey (be specific about what's included)

**Sentence structure:**
- Lead with the outcome, not the feature: "Reduce cooling costs by 40%" not "Our cooling system uses advanced technology"
- One idea per sentence
- Active voice: "The system monitors..." not "Monitoring is performed by..."
- Specificity beats superlatives: "99.999% uptime" not "industry-leading uptime"

---

## Output

Write generated collateral to:
```
.gstack/marketing/collateral/{document-type}-{product-slug}-{date}.md
```

```bash
mkdir -p .gstack/marketing/collateral
```

Include metadata header in the output file:
```markdown
---
type: [document-type]
product: [product-name]
persona: [target-persona]
date: [YYYY-MM-DD]
company: [company-name]
---
```

Output the document to the conversation so the user sees it immediately. Write the full document with metadata to the file for archival.

---

## Important Rules

1. **Every feature must map to a benefit.** Features alone don't sell — outcomes do.
2. **Quantify everything.** Replace "significant improvement" with "47% reduction in downtime."
3. **Match depth to persona.** An engineer wants specs; a CTO wants strategy.
4. **No superlatives without proof.** Delete "best-in-class" unless you can cite the benchmark.
5. **Architecture diagrams are mandatory** for solution briefs and company intros.
6. **Battlecards must be honest.** Include "when we lose" — sales reps trust realistic assessments.
7. **Compliance matters.** Always include relevant certifications for regulated industries.
8. **Read the persona guide** for audience-specific framing guidance.
9. **Use WebSearch for competitive data** when generating battlecards.
10. **Output files include metadata header** for easy retrieval and filtering.
