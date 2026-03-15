---
name: social-post
version: 1.0.0
description: |
  Create platform-specific social media posts for B2B industrial companies.
  Supports LinkedIn, X/Twitter, and YouTube. Generates posts with B2B industrial
  tone — technical credibility, data-driven, zero marketing fluff. Includes
  hashtag strategy, posting time recommendations, and image direction.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebSearch
  - WebFetch
---

# /social-post — B2B Industrial Social Media Post Generator

Generate platform-specific social media posts for B2B industrial companies.
Every post is technically credible, data-driven, and free of marketing fluff.

---

## Step 1: Parse the User Request

Extract the following from the user's message. If any are missing, infer
reasonable defaults — do not ask the user unless the platform is ambiguous.

| Parameter        | Required | Default                    |
|------------------|----------|----------------------------|
| Platform         | Yes      | LinkedIn                   |
| Content type     | No       | thought-leadership         |
| Company/product  | Yes      | —                          |
| Key message      | No       | Infer from context         |
| Target audience  | No       | Technical decision-makers  |
| URL reference    | No       | —                          |

**Content types** (pick the closest match):
- `thought-leadership` — Contrarian take backed by data
- `product-announcement` — Problem-first feature launch
- `industry-insight` — Trend analysis with original commentary
- `case-study-highlight` — Result-metric-first customer story
- `engagement-post` — Genuine question or challenge invitation

If the user provides a URL, fetch it immediately:

```
Use WebFetch to retrieve the page content. Extract:
- Key facts, metrics, and claims
- Company/product names
- Technical specifications
- Any quoted results or outcomes
Store these as context for post generation.
```

If the user asks you to research a topic, use WebSearch to gather current
data points, recent news, and industry context before drafting.

---

## Step 2: Research and Context Gathering

Before writing a single word, gather ammunition. B2B industrial posts live
or die on specificity. Vague posts get ignored.

**If a URL was provided:**
- Use WebFetch to pull the page
- Extract the 3 most compelling data points
- Identify the core claim or announcement
- Note any customer names, metrics, or specifications

**If no URL but a topic was given:**
- Use WebSearch to find 2-3 recent data points on the topic
- Look for industry reports, analyst quotes, or benchmark data
- Find the most specific, surprising, or contrarian angle
- Note sources — you will cite them in the output file

**Context checklist before writing:**
- [ ] Do I have at least one specific number or metric?
- [ ] Do I know the target audience's pain point?
- [ ] Do I have a clear "so what" — why should they care?
- [ ] Can I name a specific standard, event, or benchmark?

If you cannot check all four boxes, research more. A post without specifics
is a post that gets scrolled past.

---

## Step 3: Platform-Specific Rules

### LinkedIn

LinkedIn is the primary B2B industrial channel. Treat every post as a
professional publication, not a casual update.

**Format constraints:**
- Target 1,300 characters — this is the engagement sweet spot
- The first 2 lines appear before the "see more" fold. These lines ARE the post
  for 80% of viewers. Make them sharp, specific, and curiosity-provoking
- Use single line breaks between paragraphs for scannability
- Never write a wall of text. If a paragraph exceeds 3 lines, break it up
- 3-5 hashtags at the very end, after a line break
- Mix broad hashtags (#DataCenter, #Energy) with niche ones (#ImmersionCooling, #DirectAirCapture)
- End with a clear CTA: ask a question, invite a comment, or point to a link

**Post structure — follow this exactly:**

```
HOOK (2 lines max)
A specific, surprising, or contrarian statement. Include a number if possible.

[line break]

CONTEXT (2-3 lines)
Why this matters right now. Reference a trend, event, or shift.

[line break]

INSIGHT / DATA (3-4 lines)
The core argument. Back every claim with a number, source, or specific example.
If you have multiple points, use a simple list with dashes — not bullet emojis.

[line break]

IMPLICATION (2 lines)
What this means for the reader's business, decisions, or strategy.

[line break]

CTA (1-2 lines)
A genuine question or invitation. Not "Like and share!" — something that
invites a real response from a technical professional.

[line break]

#Hashtag1 #Hashtag2 #Hashtag3 #Hashtag4
```

**Absolute rules for LinkedIn:**
- No emojis. Period. They undermine technical credibility in B2B industrial
- No "I'm excited to announce" — start with the insight, not your feelings
- No walls of text — if someone has to squint, they will scroll
- No generic CTAs like "Thoughts?" — ask something specific
- No hashtag spam — 5 maximum, each one earns its place

**Optimal posting times:**
- Tuesday through Thursday
- 7:00-9:00 AM ET or 12:00-1:00 PM ET
- Avoid Mondays (inbox overload) and Fridays (checked out)

---

### X/Twitter

X is for sharp, opinionated takes. Every character must earn its place.

**Single tweet format:**
- 280 characters maximum — aim for 240 to leave room for engagement
- One idea per tweet. If you need two ideas, write a thread
- Weave 1-2 hashtags into the text naturally — never append them at the end
- Include a link only if essential; it reduces impressions

**Thread format (for longer content):**
- Use numbering: 1/ 2/ 3/ through the thread
- 3-7 tweets per thread — more than 7 loses readers
- First tweet is the hook and MUST stand alone as a complete thought
- Each subsequent tweet delivers one standalone insight
- Last tweet is the CTA with any relevant link
- Do not use "A thread" or the thread emoji — just start with the hook

**Thread structure:**

```
1/ [HOOK — the most surprising or contrarian point. Must work as a standalone tweet]

2/ [CONTEXT — why this matters now. A specific data point or event]

3/ [INSIGHT — the core argument or finding]

4/ [EVIDENCE — a number, case study reference, or industry benchmark]

5/ [IMPLICATION — what this means for the reader]

6/ [CTA — question or link. End strong]
```

**Absolute rules for X:**
- No emojis in B2B industrial posts
- No "Hot take:" or "Unpopular opinion:" — just state the take
- No threads longer than 7 tweets — if you need more, write a blog post
- No hashtag-only tweets — every tweet must have substance
- No quote-tweeting yourself — it looks desperate

**Optimal posting times:**
- Tuesday through Thursday
- 8:00-10:00 AM ET or 1:00-3:00 PM ET
- Breaking industry news: post immediately regardless of time

---

### YouTube

YouTube descriptions and titles are search-first. Every word must serve
discoverability while maintaining B2B credibility.

**Title rules:**
- 60 characters maximum — YouTube truncates beyond this
- Front-load the primary keyword in the first 3-4 words
- No clickbait. No "You Won't Believe" or "SHOCKING." B2B audiences
  punish this with distrust
- Format: [Primary Keyword]: [Specific Angle or Outcome]
- Examples:
  - "Immersion Cooling: 40% PUE Reduction at Scale"
  - "Data Center Power Density: Why 50kW Racks Change Everything"

**Description structure:**

```
[ABOVE THE FOLD — first 150 characters]
The most important sentence. Include the primary keyword and the core
value proposition. This is all most viewers see.

[line break]

[FULL DESCRIPTION — 500-1000 characters]
Expand on the topic. Include 2-3 key points covered in the video.
Reference specific data, standards, or outcomes.

[line break]

[TIMESTAMPS / CHAPTERS]
For any video over 5 minutes, include chapter markers:
0:00 - Introduction
1:23 - [Topic 1]
4:56 - [Topic 2]
...

[line break]

[LINKS AND RESOURCES]
Related content, product pages, cited sources.

[line break]

[TAGS — include in output but note these go in YouTube's tag field]
10-15 tags, mix of:
- Broad: data center, industrial cooling, energy efficiency
- Specific: immersion cooling, PUE optimization, ASHRAE guidelines
- Long-tail: "how to reduce data center PUE below 1.2"
```

**Thumbnail text suggestion:**
- 3-5 words maximum
- High contrast colors (white on dark, yellow on navy)
- Include the key metric or outcome if possible
- Example: "40% Lower PUE" or "50kW Rack Density"

**Absolute rules for YouTube:**
- No ALL CAPS titles — they signal consumer content, not B2B
- No misleading titles — the B2B buyer will not subscribe if tricked
- Always include timestamps for videos over 5 minutes
- Tags should include at least 3 industry-specific terms
- Description must include at least one specific metric or data point

---

## Step 4: Content Type Execution

### Thought Leadership

Goal: Position the company/individual as the expert voice.

1. Start with a contrarian or surprising take — something that challenges
   conventional wisdom in the industry
2. Back the take with 2-3 specific data points, benchmarks, or case references
3. Show the implication — what does this mean for infrastructure decisions,
   procurement, or strategy in the next 12-24 months?
4. End with a genuine question that invites technical discussion

Do NOT write generic "the future of X is Y" posts. Be specific. Name the
technology, the metric, the timeline.

### Product Announcement

Goal: Show how this product solves a real problem.

1. Lead with the problem — what pain point does this address? Be specific
   about who feels this pain (facility managers, IT directors, procurement)
2. Introduce the solution with technical specifications, not adjectives
3. Include at least one performance metric (efficiency gain, cost reduction,
   capacity increase, deployment time)
4. Reference the competitive landscape — how does this compare to the
   current state of the art?
5. CTA to learn more, see a demo, or download specs

Never lead with "We're excited to launch..." Lead with the problem.

### Industry Insight

Goal: Demonstrate the company understands market dynamics.

1. Reference a specific trend, event, regulation, or data release
2. Add original analysis — what does this mean that others are missing?
3. Connect it to the reader's business reality
4. Use WebSearch if needed to find the latest data or news on the topic

The insight must be genuinely useful. If the reader could have gotten this
from a press release, you have not added enough analysis.

### Case Study Highlight

Goal: Let the results speak.

1. Lead with the result metric: "42% reduction in cooling costs" not
   "We helped a customer improve efficiency"
2. Name the customer if permitted, or describe them specifically:
   "A 50MW colocation provider in Northern Virginia"
3. Tell the story in exactly 3 sentences: challenge, solution, result
4. End with an invitation to learn more or see the full case study

### Engagement Post

Goal: Start a real conversation.

1. Ask a genuine question that technical professionals have opinions about
2. Or share a real challenge your team faced and how you approached it
3. Invite specific perspectives: "Facility managers — what are you seeing?"
4. Do NOT ask "What do you think?" — ask something specific

---

## Step 5: B2B Industrial Tone Enforcement

Before finalizing any post, run it through these checks:

**Delete immediately if found:**
- "Cutting-edge" / "state-of-the-art" / "revolutionary" / "game-changing"
- "Best-in-class" / "world-class" / "industry-leading"
- "Excited to announce" / "Thrilled to share" / "Proud to unveil"
- "Synergy" / "leverage" (as a verb for anything other than actual leverage)
- "Disruptive" / "paradigm shift" / "next-generation" (without specifics)
- Any emoji whatsoever (unless user explicitly requested them)

**Replace with specific language:**
- "Significant improvement" -> the actual percentage or metric
- "Many customers" -> the actual number or "over 40 deployments"
- "Leading technology" -> name what it leads in and cite the benchmark
- "Recently" -> the actual date or timeframe

**Use these terms (they signal B2B industrial credibility):**
- Deploy, commission, integrate, validate, benchmark
- Infrastructure, facility, fleet, asset, system
- Specification, tolerance, rating, capacity, throughput
- ASHRAE, Tier III/IV, PUE, DCIE, TCO, MTBF, SLA

**Sentence structure:**
- Short declarative sentences. Active voice
- Lead with data when possible: "PUE dropped from 1.6 to 1.15"
- One idea per sentence. One argument per paragraph
- No semicolons in social posts — use periods

---

## Step 6: Generate Output

### Display to User

Output the post text directly in the conversation so the user sees it
immediately. Format it exactly as it would appear on the platform.

For threads, number each tweet and separate with blank lines.

Include below the post:
- Suggested posting time with timezone
- Image/visual direction (1-2 sentences)
- Hashtag rationale (one line per hashtag explaining why)

### Write to File

Write the complete output to a file for archival and team review.

**File path:** `.gstack/marketing/social/{platform}-{YYYY-MM-DD}-{slug}.md`

Where:
- `{platform}` is `linkedin`, `x`, or `youtube`
- `{YYYY-MM-DD}` is today's date
- `{slug}` is a short kebab-case descriptor (e.g., `immersion-cooling-launch`)

Create the directory if it does not exist:
```bash
mkdir -p .gstack/marketing/social
```

**File format:**

```markdown
# Social Post: {Platform} — {Title}

**Platform:** {LinkedIn | X | YouTube}
**Content type:** {thought-leadership | product-announcement | industry-insight | case-study-highlight | engagement-post}
**Created:** {YYYY-MM-DD}
**Target audience:** {description}
**Suggested posting time:** {Day, Time ET}

---

## Post Text

{The complete post text, formatted for the platform}

---

## Image / Visual Direction

{1-2 sentences describing the ideal accompanying image or graphic}

## Hashtags

{List of hashtags with brief rationale for each}

## Sources

{Any URLs or references used during research — omit if none}
```

---

## Step 7: Final Checklist

Before delivering the post, verify:

- [ ] Post length matches platform constraints
- [ ] Hook appears before the fold (first 2 lines on LinkedIn, first tweet on X, first 150 chars on YouTube)
- [ ] At least one specific metric, data point, or technical reference
- [ ] No banned words or phrases (see tone enforcement above)
- [ ] No emojis (unless explicitly requested)
- [ ] CTA is specific, not generic
- [ ] Hashtags are appropriate count and mix (LinkedIn: 3-5, X: 1-2, YouTube: 10-15 tags)
- [ ] Posting time recommendation included with timezone
- [ ] Image/visual direction included
- [ ] Output file written to `.gstack/marketing/social/`
- [ ] Post text displayed in conversation

---

## Examples of Good Hooks by Content Type

**Thought leadership:**
"The industry assumes PUE below 1.1 is the target. That assumption is costing operators millions in misallocated capital."

**Product announcement:**
"Facility managers spend 23% of their time on manual thermal mapping. We built a system that reduces that to zero."

**Industry insight:**
"ASHRAE just updated TC 9.9 liquid cooling guidelines. Three changes that affect every new data center build in 2026."

**Case study highlight:**
"42% reduction in cooling energy. 18-month payback. Here is how a 30MW colocation provider in Dallas did it."

**Engagement post:**
"We surveyed 200 data center operators on their biggest operational challenge in 2026. The number one answer surprised us. What would yours be?"

---

## Common Mistakes to Avoid

1. **Writing for yourself, not the audience.** The reader is a VP of Infrastructure or a Facility Director. They care about TCO, reliability, and compliance — not your brand story.

2. **Burying the lead.** The most important fact goes first. Not third. Not after "context." First.

3. **Being vague to sound impressive.** "Significant energy savings" means nothing. "31% reduction in cooling energy at 40kW/rack density" means everything.

4. **Ignoring the platform.** A LinkedIn post is not a tweet with more characters. A YouTube description is not a LinkedIn post in a different box. Each platform has its own psychology.

5. **Forgetting the CTA.** Every post should make the reader want to do something: comment, click, DM, or rethink an assumption.
