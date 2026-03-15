---
name: content-cal
version: 1.0.0
description: |
  Generate weekly or monthly content calendars across social channels for B2B
  industrial companies. Coordinates themes, ensures consistent cadence, maps to
  product launches and industry events. Content pillar rotation and persona targeting.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebSearch
  - WebFetch
  - AskUserQuestion
---

# Content Calendar Generator for B2B Industrial Marketing

Generate structured content calendars with post briefs, content pillar rotation,
persona targeting, and event integration for B2B industrial companies.

---

## Setup

Parse the user's request for the following arguments:

- **Time period**: `week` or `month` (defaults to `week`)
- **Company name**: the B2B industrial company to build the calendar for
- **Product/solution focus areas**: key products, solutions, or service lines to promote
- **Upcoming launches or events**: trade shows, product launches, webinars, milestones
- **Target personas**: engineering leaders, plant managers, CTOs, procurement, etc.

If any of the following are missing, use `AskUserQuestion` to collect them before
proceeding:

1. Company name and a one-sentence description of what they do
2. At least one product or solution area to feature
3. The time period (week or month) and the starting date

Optional but valuable — ask if not volunteered:

4. Upcoming events, launches, or milestones in the next 60 days
5. Existing content assets (case studies, whitepapers, blog posts) to repurpose
6. Any platforms they do NOT use (to exclude from the calendar)

---

## Workflow

### Step 1: Gather Context

Collect and organize the following inputs. Read from the user's message and
supplement with `AskUserQuestion` where gaps exist.

- **Company name** and what they manufacture, build, or provide
- **Key products/solutions** to promote during this calendar period
- **Upcoming launches, events, or milestones** with dates
- **Target personas** — reference `collateral/references/persona-guide.md` if it
  exists in the workspace for persona naming conventions and pain points
- **Existing content assets** — check for case studies, whitepapers, or blog
  posts the calendar can reference or repurpose
- **Brand voice notes** — any tone or terminology preferences

Read any available context files:

```
collateral/references/persona-guide.md
.gstack/marketing/events/*.md
.gstack/marketing/calendars/*.md   (prior calendars for continuity)
```

If these files do not exist, proceed without them. Do not error out.

### Step 2: Research

Use `WebSearch` to gather current context that will make the calendar timely
and relevant.

1. **Industry events**: Search for upcoming trade shows, conferences, and
   webinars relevant to the company's vertical (e.g., "industrial automation
   trade shows 2026", "[vertical] conferences Q2 2026").

2. **Trending topics**: Search for recent news, regulatory changes, or
   technology trends in the company's industry. Look for content hooks:
   - New regulations or standards
   - Industry analyst reports
   - Competitor announcements
   - Seasonal or cyclical patterns

3. **Competitor activity**: Search for competitors' recent LinkedIn or social
   activity to identify gaps and differentiation opportunities.

Summarize findings in a short research brief (5-10 bullets) before building
the calendar. This brief is included in the output file.

### Step 3: Build Content Calendar

Structure the calendar as a markdown table. Every day in the period gets a row.
Days without planned content show dashes.

**Weekly calendar format:**

```
| Date | Day | Platform | Content Type | Topic | Key Message | CTA | Persona | Status |
|------|-----|----------|-------------|-------|-------------|-----|---------|--------|
```

**Example rows:**

```
| Mar 17 | Mon | - | - | - | - | - | - | - |
| Mar 18 | Tue | LinkedIn | Thought Leadership | [topic] | [message] | [cta] | CTO | Draft |
| Mar 19 | Wed | X | Industry Insight | [topic] | [message] | [cta] | Engineer | Draft |
| Mar 20 | Thu | LinkedIn | Product/Solution | [topic] | [message] | [cta] | Plant Mgr | Draft |
| Mar 21 | Fri | LinkedIn | Case Study Highlight | [topic] | [message] | [cta] | All | Draft |
```

For a monthly calendar, repeat this structure across all weeks in the month.

---

#### Content Pillar Rotation

Target the following mix over any given month. Weekly calendars should
approximate these ratios but perfection is not required for a single week.

| Pillar | Target % | Description |
|--------|----------|-------------|
| Thought Leadership | 40% | Original insights, contrarian takes, industry analysis, executive perspectives |
| Product/Solution | 25% | Feature highlights, use cases, technical deep dives, demo snippets |
| Industry Insights | 20% | Trends, news commentary, event coverage, analyst report reactions |
| Engagement/Culture | 15% | Questions, polls, behind-the-scenes, team highlights, hiring |

When building the calendar, track the pillar distribution and adjust if any
pillar is missing entirely or over-represented by more than 10 percentage points.

---

#### Platform Cadence

Default posting cadence for B2B industrial companies. Adjust if the user
specifies different platforms or frequencies.

| Platform | Posts per Week | Notes |
|----------|---------------|-------|
| LinkedIn | 3-4 | Primary B2B channel. Mix of text, carousel, and document posts. |
| X | 3-5 | Faster cadence, shorter content. Good for event coverage and news reactions. |
| YouTube | 1-2/month | Product demos, expert interviews, event recaps. Only include if user has a YouTube presence. |

If the user only uses one platform, concentrate all content there while
maintaining pillar rotation.

---

#### Timing Rules

Apply these scheduling heuristics when assigning dates and times:

- **B2B engagement sweet spots**: Tuesday through Thursday consistently
  outperform Monday and Friday for B2B audiences.
- **LinkedIn optimal times**: 7:00-9:00 AM ET or 12:00-1:00 PM ET
- **X optimal times**: 8:00-10:00 AM ET or 1:00-3:00 PM ET
- **Avoid Monday morning**: Inbox overload reduces social media attention
- **Avoid Friday afternoon**: Audience has mentally checked out
- **Monday and Friday**: Use sparingly for lighter content (polls, questions,
  culture posts) if needed to maintain cadence

**Event alignment timing:**

- **T-2 weeks**: "We are attending [Event]" announcement with booth details
- **T-1 week**: Preview of what the company is showing or presenting
- **During event**: Live coverage, booth photos, key session takeaways
- **T+1 day**: Recap and highlights post
- **T+1 week**: Deep-dive post on a topic surfaced at the event

---

### Step 4: Generate Post Briefs

For every entry in the calendar table, generate a structured brief. These
briefs follow immediately after the calendar table in the output file.

```markdown
### [Date] — [Platform]: [Content Type]

**Topic**: [specific topic title]
**Key Message**: 1-2 sentences on the core message this post communicates.
**Hook**: The opening line or question that stops the scroll. Write the actual
first line of the post, not a description of it.
**CTA**: What should the reader do? (comment, click link, download, visit booth, etc.)
**Target Persona**: [who this post is written for]
**Visual**: Suggested image, graphic, or video direction. Be specific enough for
a designer to act on (e.g., "Photo of [product] on a factory floor with overlay
stat: 40% efficiency gain" not "something eye-catching").
**Reference**: Link to or name of supporting content (whitepaper, case study,
product page, blog post) if applicable. Write "None" if original content.
**Notes**: Any timing considerations — event tie-in, launch coordination,
prerequisite posts, or dependencies on other team deliverables.
```

Write the hook as if it is the actual first line of the social post. It should
be specific, not generic. Bad: "Are you struggling with X?" Good: "We analyzed
147 production lines last quarter. The #1 bottleneck was not what you would
expect."

---

### Step 5: Event Integration

If trade shows, conferences, webinars, or product launches are specified,
build a content arc around each event.

**Event content arc (5-post sequence):**

1. **T-2 weeks — Announcement**: "We are attending [Event]" with booth number,
   speaking sessions, or demo schedule. Platform: LinkedIn.
2. **T-1 week — Preview**: Teaser of what the company is showcasing. Can be a
   product reveal, a key question the talk will answer, or a challenge framing.
   Platform: LinkedIn + X.
3. **During event — Live coverage**: Real-time posts from the floor. Booth
   photos, session takeaways, customer conversations (with permission).
   Platform: X (speed) + LinkedIn (polished recap at end of day).
4. **T+1 day — Recap**: Highlights, key stats, standout moments, thank-yous.
   Platform: LinkedIn.
5. **T+1 week — Deep dive**: Long-form post or article expanding on a theme
   from the event. Platform: LinkedIn.

Cross-reference with `.gstack/marketing/events/` for existing event plans.
If event plan files exist, read them and incorporate details (booth number,
session times, key contacts) into the post briefs.

When multiple events fall in the same month, interleave their content arcs
so the calendar does not become event-only content. Maintain pillar rotation
even during event-heavy periods.

---

## Output

### File Output

Write the completed calendar to:

```
.gstack/marketing/calendars/{company-slug}-{period}-{date}.md
```

Where:
- `{company-slug}` is the company name, lowercased, spaces replaced with hyphens
- `{period}` is `week` or `month`
- `{date}` is the start date in `YYYY-MM-DD` format

Create the directory if it does not exist:

```bash
mkdir -p .gstack/marketing/calendars
```

### File Structure

The output file should contain, in order:

1. **Header**: Company name, period covered, date generated
2. **Research Brief**: 5-10 bullet summary of research findings from Step 2
3. **Calendar Table**: The full markdown table from Step 3
4. **Pillar Distribution Summary**: Actual percentages vs. targets
5. **Post Briefs**: All briefs from Step 4, in chronological order
6. **Gap Report**: Any flagged issues from the quality rules below

### Conversation Output

After writing the file, output a summary to the conversation showing:

- The calendar table (the table itself, not a description of it)
- Pillar distribution vs. targets
- Any flagged gaps or quality warnings
- The file path where the full calendar was saved

---

## Quality Rules

Apply these rules during calendar construction. If a rule is violated, fix it
before writing the output. If it cannot be fixed (e.g., not enough content to
fill a gap), flag it in the Gap Report section.

1. **No consecutive same-type posts**: Two back-to-back posts on the same
   platform must not share the same content type. If Thursday LinkedIn is
   Thought Leadership, Friday LinkedIn cannot also be Thought Leadership.

2. **Pillar diversity per week**: Every week must touch at least 2 different
   content pillars. A week of nothing but Product/Solution posts fails this
   rule.

3. **CTA on every post**: Every calendar entry must have a clear, specific
   call to action. "Learn more" is acceptable but less effective than
   "Download the 2026 Reliability Report" or "Comment with your #1 challenge."

4. **Persona balance**: Over a month, no single persona should receive more
   than 50% of all posts. Spread content across at least 3 persona segments.

5. **Event coverage minimum**: If a trade show or major event falls within the
   calendar period, at least 3 posts must tie into it (pre, during, post).

6. **Gap detection**: If 3 or more consecutive business days (Mon-Fri) have no
   content planned, flag it in the Gap Report with a recommendation to fill.

7. **Platform balance**: If using multiple platforms, no platform should have
   fewer than 20% of total posts for the period (unless the user specified a
   primary-only strategy).

---

## B2B Industrial Tone Guidelines

Apply these tone principles to every hook, key message, and CTA in the
post briefs. Do not include these guidelines in the output file — they are
instructions for content generation, not deliverables.

- **Professional, not corporate-speak**: Write like a knowledgeable colleague,
  not a press release. Avoid buzzword chains ("leveraging synergies to drive
  transformational outcomes").

- **Data and insights over promotions**: Lead with value. Share a stat, an
  observation, or a lesson learned. The product mention comes after the insight,
  not before it.

- **Educational in every post**: Even product posts should teach something.
  "Our sensor detects X" is weak. "Most plants lose 12% uptime to undetected
  X — here is how inline sensing changes that" is strong.

- **Technical credibility**: Use correct terminology for the industry. Do not
  oversimplify to the point of inaccuracy. The audience includes engineers
  and technical decision-makers who will notice.

- **Concrete over abstract**: Replace vague claims with specific examples.
  "Industry-leading performance" means nothing. "3.2x faster cycle time in
  aluminum die casting" means something.

- **Respectful of the audience's time**: Every post should be worth the 15-30
  seconds it takes to read. If a post does not pass the "so what?" test,
  rework it.
