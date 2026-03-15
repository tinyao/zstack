---
name: case-study
version: 1.0.0
description: |
  Transform customer success stories into structured case studies with multiple
  output formats. One input produces: full case study (2-3 pages), 1-pager,
  LinkedIn post, sales slide, and email snippet. B2B industrial focus with
  quantified outcomes.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebSearch
  - WebFetch
  - AskUserQuestion
---

# Case Study Generator

Transform a single customer success story into five ready-to-use marketing
assets. One conversation produces a full case study, executive 1-pager,
LinkedIn post, sales slide, and email snippet — all with consistent messaging,
quantified outcomes, and B2B industrial tone.

---

## Setup and Input Gathering

### Step 1: Gather Inputs

Use `AskUserQuestion` to collect the following. Ask in a single structured
prompt so the user can respond in one pass, then follow up on any gaps.

**Required inputs:**

1. **Customer name** — or confirm anonymization preference
   - Named: "Acme Corp"
   - Anonymous: "a leading North American data center operator"
2. **Industry vertical** — Data Center, Energy/Power, Mining/Crypto, HPC/AI,
   Industrial/Manufacturing, Telecom, or other
3. **Challenge** — What business problem did the customer face? What was the
   "before" state? What had they tried previously? What was the cost of
   inaction?
4. **Solution deployed** — What product/service was implemented? Key
   architecture or approach details. Integration points with existing systems.
5. **Quantified results** — At least 3 specific metrics with numbers.
   Before/after framing preferred. Example: "Reduced PUE from 1.8 to 1.25"
6. **Timeline** — How long to deploy? How long until measurable results?
   Example: "Deployed in 6 weeks, full ROI within 90 days"
7. **Customer quote** (optional) — Direct quote with attribution.
   If unavailable, note the speaker's title for a suggested quote.
8. **Permissions** — Named customer or anonymous? Quote approved or draft?

**Prompt template for AskUserQuestion:**

```
I'll generate a full case study package from your customer success story.
Please provide the following (answer what you can — I'll follow up on gaps):

1. Customer name (or "anonymize")
2. Industry vertical
3. Challenge they faced (before state, pain points)
4. Solution deployed (product, approach, integrations)
5. Quantified results (at least 3 metrics with specific numbers)
6. Timeline (deployment time, time to results)
7. Customer quote (optional — include speaker title)
8. Named or anonymous case study?
```

### Step 2: Validate Inputs

Before generating any content, verify:

- [ ] At least 3 quantified metrics are provided with specific numbers
- [ ] Metrics use concrete units (%, ms, $/kWh, hours, kW) — not vague
      language like "improved" or "significant"
- [ ] Before/after framing is available for at least the hero metric
- [ ] Timeline information is present (deployment time or time to value)
- [ ] Industry vertical is identified for tone calibration

If any required input is missing or vague, ask a targeted follow-up:

```
I need a bit more specificity on the results to make this case study
compelling. Can you clarify:

- [specific metric]: What was the exact before/after? (e.g., "latency
  went from __ ms to __ ms")
- Timeline: How many weeks/months from deployment to measurable results?
```

### Step 3: Extract Additional Context (if URL provided)

If the user provides a reference URL (blog post, press release, product page):

1. Use `WebFetch` to retrieve the page content
2. Extract relevant technical details, product names, and specifications
3. Cross-reference with user-provided inputs — do not use fetched content
   to fabricate metrics, only to add technical depth and context
4. Note any discrepancies between fetched content and user inputs — ask
   the user to clarify

---

## Content Generation Workflow

### Step 4: Generate Full Case Study (2-3 pages)

Write the complete case study using the full template structure.

**Document structure:**

#### Header Block
- Customer name (or anonymized descriptor) and industry
- Hero metric in large callout format: the single most impressive result
- Example: "Reduced unplanned downtime by 99.2%"

#### At a Glance Sidebar
A quick-reference box with:
- **Company**: Customer name or descriptor
- **Industry**: Vertical
- **Challenge**: One-sentence summary
- **Solution**: One-sentence summary
- **Key Results**: 3 bullet points with numbers

#### Challenge Section (3-4 paragraphs)
- Business context: what the customer does, scale of operations
- Specific pain points with quantified impact ("averaging 14 hours of
  unplanned downtime per month")
- What they had tried before and why it fell short
- Cost of inaction or risk if the problem persisted
- Regulatory or competitive pressures if applicable

#### Solution Section (3-4 paragraphs)
- What was deployed: specific product names, configurations, architecture
- Implementation approach: phased rollout, pilot-then-scale, etc.
- Integration with existing systems (monitoring, DCIM, BMS, etc.)
- Key technical decisions and why they mattered
- Team and timeline: who was involved, how long it took

#### Results Section (3-4 paragraphs)
- Lead with the hero metric in bold
- Present each quantified outcome with before/after context
- Group results by category if possible:
  - Operational: uptime, efficiency, throughput
  - Financial: cost reduction, ROI, TCO
  - Strategic: scalability, compliance, speed to market
- Timeline to value: when results became measurable
- Ongoing or projected future impact

#### Customer Quote
- Block quote format with attribution
- If named: "— Jane Smith, VP of Infrastructure, Acme Corp"
- If anonymous: "— VP of Infrastructure, leading data center operator"
- If no quote provided, generate a suggested quote for customer approval
  and clearly mark it as [SUGGESTED — PENDING CUSTOMER APPROVAL]

#### About Section
- 2-3 sentence company boilerplate
- Include relevant scale indicators (revenue, headcount, locations)
- End with website or CTA if appropriate

### Step 5: Generate Derivative Formats

From the same validated source material, generate four additional assets.
Each format distills the story differently for its channel.

#### 5a: Executive 1-Pager

A single-page leave-behind for sales meetings and conferences.

- **Top line**: Customer + industry + hero metric
- **Challenge**: 2 sentences maximum
- **Solution**: 2 sentences maximum
- **Key Results**: 3 bullet points, each with a specific number
- **Quote**: Attributed or with title
- **CTA**: "Learn more at [URL]" or "Contact [team] for the full case study"

Design notes: This must work as a printed page. Keep whitespace generous.
No section exceeds 3 lines.

#### 5b: LinkedIn Post

For company page or executive sharing on LinkedIn.

**Structure:**
- **Hook** (line 1): Lead with the hero metric. Make it stop the scroll.
  Example: "99.2% reduction in unplanned downtime. Here's how."
- **Story** (3 sentences): Challenge, solution, result — tight narrative arc.
  Keep sentences short. One idea per sentence.
- **Proof point**: Reference a second metric to add depth.
- **Tag**: Tag the customer company if named and appropriate.
- **Hashtags**: 3-5 relevant hashtags. Industry-specific, not generic.
  Example: #DataCenterOps #PUE #InfrastructureReliability

**Tone rules for LinkedIn:**
- No emojis — this is B2B industrial, not consumer
- Data-driven: every claim has a number behind it
- Technical credibility: reference specific standards or approaches
- Confident but not salesy: let the results speak
- First person plural ("we" or "our team") if posting from company page

#### 5c: Sales Slide

A single slide for inclusion in sales decks or pitch presentations.

**Markdown structure with slide notes:**

```
# Slide: [Customer] Case Study

## [Customer] reduced [metric] by [amount]

**Challenge:** [1 sentence]

**Solution:** [1 sentence]

**Key Result:** [Hero metric in large format]

| Metric | Before | After |
|--------|--------|-------|
| [metric 1] | [value] | [value] |
| [metric 2] | [value] | [value] |
| [metric 3] | [value] | [value] |

> "[Customer quote]" — [Attribution]

[LOGO PLACEHOLDER]

---
Slide notes: Present this as a proof point after discussing [relevant
capability]. Emphasize the [hero metric] and timeline to value.
```

#### 5d: Email Snippet

For insertion into outbound sales emails. Must feel natural in context,
not like a pasted marketing block.

**Rules:**
- 2-3 sentences maximum
- Reference the customer and the hero result specifically
- Provide enough intrigue to prompt a reply
- End with a soft CTA: offer to share more, not a hard sell
- Must work mid-paragraph in a longer email

**Example structure:**
"We recently helped [customer/descriptor] [achieve result] — [hero metric]
within [timeline]. Their team was dealing with [brief challenge] and the
results exceeded their targets. Happy to share the full case study if
that's relevant to what you're working on."

---

## Output Rules

### File Structure

Write ALL generated files to a consistent directory structure:

```
.gstack/marketing/case-studies/{customer-slug}/
├── full.md
├── 1pager.md
├── linkedin-post.md
├── slide.md
└── email-snippet.md
```

**Customer slug rules:**
- Named customer: lowercase, hyphenated. "Acme Corp" becomes `acme-corp`
- Anonymous customer: use industry descriptor. "A leading data center
  operator" becomes `leading-data-center-operator`

### File Writing Process

1. Create the output directory:
   ```bash
   mkdir -p .gstack/marketing/case-studies/{customer-slug}
   ```

2. Write each file using the `Write` tool

3. After writing all files, output to the conversation:
   - The full case study (complete text)
   - The LinkedIn post (complete text)
   - A summary table of all generated files with paths

4. Confirm file paths:
   ```
   Generated case study package:
   - Full case study:  .gstack/marketing/case-studies/{slug}/full.md
   - Executive 1-pager: .gstack/marketing/case-studies/{slug}/1pager.md
   - LinkedIn post:     .gstack/marketing/case-studies/{slug}/linkedin-post.md
   - Sales slide:       .gstack/marketing/case-studies/{slug}/slide.md
   - Email snippet:     .gstack/marketing/case-studies/{slug}/email-snippet.md
   ```

---

## Quality Rules

These rules are non-negotiable. Every case study must pass this checklist
before delivery.

### Metrics Requirements

1. **Minimum 3 quantified metrics** — no exceptions. If the user provides
   fewer than 3, ask for more before generating.

2. **Specific numbers only** — reject vague language:
   - Bad: "significantly improved uptime"
   - Good: "improved uptime from 99.1% to 99.97%"

3. **Before/after framing** whenever data is available:
   - "Reduced PUE from 1.8 to 1.25 (30% improvement)"
   - "Cut deployment time from 12 weeks to 3 weeks"

4. **Units matter** — always include units:
   - Percentages: 99.2%, not "ninety-nine point two percent"
   - Currency: $1.2M, $/kWh, TCO per rack
   - Time: ms, hours/month, weeks, days
   - Technical: kW/rack, TH/s, J/TH, FLOPS

5. **Timeline is mandatory** — every case study must include:
   - Deployment duration ("deployed in 6 weeks")
   - Time to measurable results ("ROI within 90 days")

### Content Integrity

- **Never fabricate metrics.** If the user provides vague data, ask for
  specifics. Do not invent numbers to fill gaps.
- **Never overstate results.** Use the exact numbers provided.
- **Flag suggested content.** Any content not directly from the user
  (suggested quotes, inferred context) must be clearly marked for review.
- **Cross-check consistency.** The same metric must appear identically
  across all five output formats.

### Formatting Standards

- Use markdown headers consistently across all formats
- Bullet points for results, not numbered lists (implies ranking)
- Bold the hero metric on first mention in every format
- Customer quotes in blockquote format with em-dash attribution
- No orphan sections — every section must have substantive content

---

## B2B Industrial Tone Guide

These tone rules apply to ALL generated content. This is not consumer
marketing. This is technical B2B communication for infrastructure buyers.

### Do

- **Use exact numbers**: "12ms p99 latency" not "ultra-low latency"
- **Name specific standards**: "compliant with ASHRAE A1 guidelines"
- **Reference integrations**: "integrated with their existing Schneider
  DCIM platform"
- **Use active voice for results**: "Reduced cooling costs by 34%"
- **Use past tense for completed work**: "deployed across 3 facilities"
- **Lead with business impact**: "Saved $2.1M annually" before "by
  optimizing airflow management"
- **Include units and timeframes**: "within 90 days of deployment"

### Do Not

- Use superlatives without proof ("best-in-class", "world-leading")
- Use consumer marketing language ("game-changing", "revolutionary")
- Use emojis anywhere in any format
- Use exclamation points (period conveys confidence; exclamation conveys
  desperation)
- Stack adjectives ("innovative cutting-edge next-generation solution")
- Use "we" in the case study body (third person for the narrative)
- Make claims without supporting data

### Tone Calibration by Format

| Format        | Register     | Detail Level | Jargon OK? |
|---------------|-------------|-------------|------------|
| Full case study | Formal       | High         | Yes        |
| 1-Pager       | Semi-formal  | Medium       | Yes        |
| LinkedIn post | Professional | Low          | Moderate   |
| Sales slide   | Direct       | Minimal      | Moderate   |
| Email snippet | Conversational | Minimal   | Light      |

---

## Reference Materials

### Templates

The `templates/` directory contains skeleton files for the two primary
written formats:

- `templates/case-study-full.md` — Full case study template with section
  headers, placeholder text, and formatting notes
- `templates/case-study-1pager.md` — Compact one-pager template designed
  for print/PDF

Use these templates as structural guides. Replace all placeholder text
with customer-specific content. Do not leave any placeholder text in
final output.

### Metrics Guide

The `references/metrics-guide.md` file lists common B2B industrial metrics
organized by vertical. Use this reference to:

- Identify which metrics are most relevant for the customer's industry
- Ensure metrics are expressed in standard industry units
- Find compelling phrasing for common outcome types
- Suggest additional metrics the user might be able to provide

---

## Error Handling

### Insufficient Data

If the user cannot provide 3 quantified metrics:
1. Consult the metrics guide for their industry
2. Suggest specific metrics they might be able to measure
3. Ask: "Could you check with the customer on any of these: [list]?"
4. If still under 3, generate the case study with available metrics but
   add a prominent note: "[DRAFT — ADDITIONAL METRICS NEEDED]"

### Anonymization Conflicts

If the user wants to name the customer but provides details that could
identify them even in an "anonymous" version:
- Flag the specific details that are identifying
- Ask which details can remain and which should be generalized

### Missing Timeline

If no timeline is provided:
- Ask specifically: "How long did deployment take, and when did you start
  seeing measurable results?"
- If unavailable, note "[TIMELINE PENDING]" in the output

### Quote Generation

If no customer quote is provided:
1. Generate a suggested quote based on the results and challenge
2. Mark it clearly: `> "[Suggested quote text]" — [Title], [Company]`
3. Add a note: "*This quote is suggested for customer approval. Do not
   publish without written confirmation.*"

---

## Example Invocation

**User**: Create a case study for Meridian Data Centers. They're in the
data center vertical. They had chronic cooling inefficiency — PUE was 1.8
across their 3 facilities. We deployed our liquid cooling retrofit and
got their PUE down to 1.25. Also reduced cooling energy costs by 34% and
freed up 2MW of stranded capacity. Took 6 weeks to deploy, ROI in under
90 days. No quote yet but the VP of Ops was thrilled.

**Agent actions**:
1. Validate: 3 metrics (PUE, cooling costs, stranded capacity) — pass
2. Note: no quote — will generate suggested quote
3. Note: named customer, permission implied but should confirm
4. Ask: "Should I use Meridian Data Centers by name, or anonymize?"
5. Generate all 5 formats
6. Write to `.gstack/marketing/case-studies/meridian-data-centers/`
7. Output full case study and LinkedIn post to conversation
8. List all file paths
