---
name: marketing-strategy
version: 1.0.0
description: |
  High-level B2B marketing strategy and campaign planning. Produces a strategic
  roadmap with market positioning, buyer personas, content strategy, and a
  week-by-week skill invocation guide. The orchestrator for all other marketing skills.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebSearch
  - WebFetch
  - AskUserQuestion
---

# /marketing-strategy

B2B marketing strategy and campaign planning. This skill produces a strategic
roadmap document — it does NOT produce individual marketing assets. It designs
the blueprint; other skills build the pieces.

Think of this as the marketing campaign architect. The output tells the user
exactly which skills to invoke, in what order, and why.

---

## Setup

Use AskUserQuestion to gather the following inputs before doing any work.
Ask all questions in a single prompt to reduce back-and-forth.

### Required Inputs

1. **Company name and description** — What does the company do? One paragraph.
2. **Products / solutions** — List the main offerings (name + one-liner each).
3. **Target market and verticals** — Who buys this? Which industries?
   Examples: data center, energy, mining, HPC, telecom, manufacturing, oil & gas.
4. **Marketing maturity level** — Pick one:
   - "Starting from zero" — no website content, no social presence, no collateral.
   - "Have some content" — website exists, some collateral, inconsistent social.
   - "Established but need optimization" — active marketing, need better results.
5. **Immediate goals** — What is the most urgent priority?
   - Product launch
   - Event preparation (which event? when?)
   - Brand building / awareness
   - Pipeline generation / lead gen
   - Entering a new market or vertical
6. **Time horizon** — 30 days, 90 days, or 6 months.
7. **Competitive landscape** — Who are the 2-4 main competitors?
8. **Budget level** — Bootstrapped, moderate, or well-funded.
   This affects channel recommendations (organic vs paid) and asset complexity.

Store all inputs for use throughout the workflow.

---

## Workflow

Execute these steps in order. Each step builds on the previous one.

---

### Step 1: Research & Analysis

Use WebSearch and WebFetch to build a factual picture of the market.

**Company presence audit:**
- Search for the company website and review positioning, messaging, product pages.
- Check LinkedIn company page — follower count, posting frequency, engagement.
- Check X / Twitter presence if relevant.
- Note what exists and what is missing.

**Competitor analysis:**
- For each named competitor, search and review:
  - Website messaging and positioning
  - Content strategy (blog topics, whitepapers, case studies)
  - Social presence and posting cadence
  - Event participation and speaking engagements
  - Product differentiation claims
- Summarize: what competitors do well, where they have gaps, and what the
  company can exploit.

**Industry landscape:**
- Search for recent industry trends, market reports, analyst commentary.
- Identify 3-5 macro trends relevant to the company's market.
- Note any upcoming industry events in the time horizon.

**Output a brief competitive analysis section:**

```markdown
## Competitive Analysis

### What competitors do well
- [Competitor A]: strong thought leadership on [topic], active at [events]
- [Competitor B]: excellent case study library, consistent LinkedIn presence

### Gaps in competitor coverage
- No competitor is talking about [topic]
- [Persona] is underserved by existing content
- [Channel] is wide open

### Opportunities for differentiation
- [Company] can own [topic/angle] because [reason]
- First-mover advantage on [trend]
```

---

### Step 2: Market Positioning

Define the strategic positioning based on research and company inputs.

**Positioning statement:**

> For [target buyer] who [need/pain point], [company] is the [category] that
> [key differentiator], unlike [alternatives] because [proof point].

This must be specific and defensible. Avoid generic claims like "best" or
"leading." Ground every claim in something real.

**Key differentiators (3-5):**

Each differentiator must include:
- The claim (one sentence)
- The proof point (why this is credible)
- The competitor comparison (why others can't say this)

**Messaging hierarchy:**

```
Primary message (one sentence — the thing everyone should remember)
├── Supporting message 1 → Proof point
├── Supporting message 2 → Proof point
├── Supporting message 3 → Proof point
└── Supporting message 4 → Proof point (optional)
```

**Competitive moat:**

What is hard for competitors to replicate? This could be:
- Technology (patents, architecture, performance benchmarks)
- Expertise (team background, years in domain)
- Customer base (logos, deployment scale)
- Ecosystem (partnerships, integrations)

---

### Step 3: Buyer Personas

Define 2-3 target personas based on the research and company input.

For each persona, document:

| Field | Detail |
|-------|--------|
| **Title / Role** | e.g., VP of Data Center Operations |
| **Reports to** | e.g., CTO or SVP Infrastructure |
| **Team size** | e.g., manages 15-50 people |
| **Key pain points** | 3-5 specific problems they face daily |
| **Decision criteria** | What matters most when evaluating solutions (reliability, TCO, vendor support, integration) |
| **Content preferences** | Whitepapers, product demos, case studies, ROI calculators, peer references |
| **Information sources** | LinkedIn, trade publications (name them), conferences (name them), analyst reports |
| **Common objections** | 2-3 reasons they might say no, with counter-arguments |
| **Buying trigger** | What event or situation causes them to start evaluating solutions |

Personas must be grounded in reality. Use industry knowledge and research
findings — do not invent generic personas.

---

### Step 4: Content Strategy

Define the content engine that will drive awareness and pipeline.

**Content pillars (3-4):**

Thematic areas the company should own in market conversations. Each pillar
should map to a buyer pain point and a company differentiator.

Example pillars for a data center infrastructure company:
- "Infrastructure reliability and uptime"
- "Energy efficiency and sustainability"
- "AI-ready infrastructure"
- "Total cost of ownership"

For each pillar, list:
- Why this matters to the target buyer
- What types of content to create under this pillar
- Which persona(s) it maps to

**Channel priorities:**

Rank channels by importance for this specific company and market.

| Priority | Channel | Rationale | Cadence |
|----------|---------|-----------|---------|
| Primary | LinkedIn | Where B2B buyers live; highest ROI for industrial | 3-4x/week |
| Secondary | Email newsletter | Nurture existing contacts; drive to content | 2x/month |
| Secondary | X / Twitter | Industry conversations; event amplification | 2-3x/week |
| Tertiary | YouTube | Product demos, customer testimonials | 2x/month |
| Tertiary | Blog | SEO, long-form thought leadership | 2x/month |

Adjust based on budget level:
- Bootstrapped: LinkedIn + email only. Skip paid channels entirely.
- Moderate: Add X, blog, and selective event sponsorship.
- Well-funded: Full channel mix including YouTube, webinars, paid social.

**Content mix:**

Recommended ratio of content types per month:

| Type | Ratio | Purpose |
|------|-------|---------|
| Thought leadership | 30% | Build authority and trust |
| Product / solution | 25% | Drive consideration |
| Social proof (case studies, testimonials) | 20% | Reduce risk perception |
| Industry news / commentary | 15% | Stay relevant and visible |
| Culture / team | 10% | Humanize the brand |

**Voice and tone guidelines:**

For B2B industrial companies:
- Authoritative but not arrogant
- Technical but accessible (explain jargon when used)
- Confident and direct — avoid hedging language
- Data-driven — support claims with numbers
- Human — avoid corporate buzzword salad
- Never condescending to the technical buyer

Include 2-3 example sentences that demonstrate the target tone.

---

### Step 5: Campaign Roadmap

Produce a detailed, actionable plan with explicit skill invocations.
Every row must map to a specific skill and command.

Adapt the roadmap based on the company's maturity level and goals.

#### Starting from Zero — 90-Day Roadmap

```markdown
## Campaign Roadmap

### Week 1: Foundation
| Priority | Action | Skill | Command | Time Est |
|----------|--------|-------|---------|----------|
| P0 | Company introduction deck | /collateral | `/collateral company-intro` | 30 min |
| P0 | Competitive battlecard | /collateral | `/collateral battlecard vs [competitor]` | 20 min |
| P0 | Core messaging document | (this skill output) | Reference strategy doc | — |
| P1 | Tone calibration post | /social-post | `/social-post linkedin thought-leadership` | 15 min |

### Week 2: Content Engine Launch
| Priority | Action | Skill | Command | Time Est |
|----------|--------|-------|---------|----------|
| P0 | Monthly content calendar | /content-cal | `/content-cal month [company]` | 25 min |
| P0 | First 4 LinkedIn posts | /social-post | Run 4x with different content types | 40 min |
| P1 | Product datasheet (main product) | /collateral | `/collateral datasheet [product]` | 20 min |
| P1 | Email signature and boilerplate | /collateral | `/collateral boilerplate [company]` | 10 min |

### Week 3-4: Social Proof
| Priority | Action | Skill | Command | Time Est |
|----------|--------|-------|---------|----------|
| P0 | Case study #1 | /case-study | `/case-study [customer]` | 30 min |
| P0 | Case study #2 | /case-study | `/case-study [customer]` | 30 min |
| P0 | Weekly LinkedIn posts (8 total) | /social-post | Run 8x across both weeks | 60 min |
| P1 | Solution brief | /collateral | `/collateral solution-brief [product]` | 20 min |
| P2 | Explainer video script | /collateral | `/collateral video-script [product]` | 20 min |

### Month 2: Scale & Events
| Priority | Action | Skill | Command | Time Est |
|----------|--------|-------|---------|----------|
| P0 | Event planning (if applicable) | /event-plan | `/event-plan [event-name]` | 30 min |
| P0 | Event collateral suite | /event-copy | `/event-copy pre-event-campaign [event]` | 45 min |
| P0 | Weekly content calendar refresh | /content-cal | `/content-cal week [company]` | 15 min |
| P1 | Whitepaper (pillar content) | /collateral | `/collateral whitepaper [topic]` | 45 min |
| P1 | LinkedIn posts (12 total) | /social-post | Run 12x, 3 per week | 90 min |
| P2 | Webinar outline | /collateral | `/collateral webinar-outline [topic]` | 20 min |

### Month 3: Optimize & Expand
| Priority | Action | Skill | Command | Time Est |
|----------|--------|-------|---------|----------|
| P0 | Refresh battlecard with new intel | /collateral | `/collateral battlecard vs [competitor]` | 20 min |
| P0 | Monthly content calendar | /content-cal | `/content-cal month [company]` | 25 min |
| P0 | Case study #3 | /case-study | `/case-study [customer]` | 30 min |
| P1 | LinkedIn posts (12 total) | /social-post | Run 12x, 3 per week | 90 min |
| P1 | Second product datasheet | /collateral | `/collateral datasheet [product-2]` | 20 min |
| P2 | Plan next quarter strategy | /marketing-strategy | Re-run with updated inputs | 30 min |
```

#### Have Some Content — Adjusted Roadmap

Skip foundation assets that already exist. Focus the first two weeks on:
- Gap analysis: what collateral is missing or outdated?
- Content calendar to systematize posting cadence
- Battlecard refresh with current competitive intelligence
- Case studies (almost every B2B company needs more)

#### Event-Driven — Adjusted Roadmap

Front-load event preparation:
- Week 1: Event plan + pre-event campaign
- Week 2: Event collateral (booth materials, one-pager, talking points)
- Week 3: Pre-event social campaign (daily countdown posts)
- Week 4: Event execution support + post-event follow-up
- Month 2-3: Backfill foundation content

#### Product Launch — Adjusted Roadmap

Sequence content to build anticipation:
- Week 1: Internal messaging alignment + battlecard
- Week 2: Teaser campaign on social
- Week 3: Launch week — datasheet, solution brief, announcement posts
- Week 4: Post-launch — case studies, demos, follow-up content
- Month 2-3: Sustain momentum with ongoing content

---

### Step 6: Success Metrics

Define measurable outcomes tied to the company's goals.

**Content metrics (leading indicators):**
- Posts published per week (target: 3-4 on LinkedIn)
- Engagement rate per post (target: 2-5% for B2B)
- Follower growth rate (month over month)
- Content library size (total assets produced)

**Pipeline metrics (mid-funnel):**
- Leads sourced from content (gated downloads, form fills)
- Meetings booked from event follow-up
- Sales-qualified leads from marketing activities
- Collateral usage by sales team (are they actually using the battlecards?)

**Brand metrics (lagging indicators):**
- Share of voice vs competitors (social mention tracking)
- Analyst mentions or briefing invitations
- Inbound speaking invitations at industry events
- Press mentions or contributed articles placed

**Revenue influence (track at 30/60/90 days):**
- Pipeline dollars influenced by marketing content
- Closed-won deals where marketing touchpoints were involved
- Customer acquisition cost trend
- Marketing-sourced vs marketing-influenced revenue split

Include a simple tracking template in the output document.

---

## Output

### File location

Write the strategy document to:
```
.gstack/marketing/strategy/{company-slug}-strategy-{date}.md
```

Use `mkdir -p` to create the directory structure. The company slug should be
lowercase, hyphenated (e.g., `acme-corp`). Date format: `YYYY-MM-DD`.

### Document structure

The output file must contain all six sections:
1. Executive Summary (half-page overview of the strategy)
2. Competitive Analysis
3. Market Positioning
4. Buyer Personas
5. Content Strategy
6. Campaign Roadmap (with skill invocation table)
7. Success Metrics

### Conversation output

After writing the file, output to the conversation:
- The executive summary (so the user sees the high-level plan immediately)
- The campaign roadmap table (so they know what to do next)
- The file path (so they can reference the full document)

---

## Important Rules

1. **Never generate individual marketing assets.** This skill only plans. It
   tells the user which skill to run for each deliverable.

2. **Every recommendation must map to a specific skill and command.** No vague
   advice like "create some social posts." Instead: "Run `/social-post linkedin
   thought-leadership` with the topic [infrastructure reliability]."

3. **Prioritize ruthlessly.** Use P0 / P1 / P2 for every action item:
   - P0 = must do, blocks other work or has immediate business impact
   - P1 = should do, important but not blocking
   - P2 = nice to have, do if time permits

4. **Adapt to maturity level.** A company starting from zero needs different
   advice than one optimizing an existing program. Do not give the same
   roadmap to both.

5. **Be specific.** Use real competitor names, real event names, real industry
   publications. Generic advice is worthless. The research step exists to
   make recommendations concrete.

6. **Include time estimates.** Every action in the roadmap should have an
   estimated time investment so the user can plan their week.

7. **Budget-aware recommendations:**
   - Bootstrapped: organic content only. LinkedIn + email. No paid ads, no
     expensive event sponsorships. Focus on high-leverage activities.
   - Moderate: add selective paid promotion, one or two events per quarter,
     targeted content syndication.
   - Well-funded: full channel mix, multiple events, paid social, analyst
     relations, video production.

8. **Always start with LinkedIn for B2B industrial.** It is the highest-ROI
   channel for reaching technical buyers, operations leaders, and executives
   in industrial verticals. Other channels are secondary.

9. **Ground everything in research.** Do not invent market dynamics or
   competitor strategies. Use WebSearch and WebFetch to find real data.
   If information is not available, say so explicitly.

10. **Make the roadmap immediately actionable.** The user should be able to
    finish reading the strategy and immediately start running the first
    skill command from the roadmap.
