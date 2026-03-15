---
name: event-plan
version: 1.0.0
description: |
  Plan trade show and event participation end-to-end. Pre-event preparation,
  booth strategy, speaking proposals, partner co-marketing, post-event follow-up.
  Produces comprehensive event playbook for B2B industrial events.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebSearch
  - WebFetch
  - AskUserQuestion
---

# /event-plan

Plan trade show and event participation from first announcement through post-event
ROI measurement. Produces a comprehensive, actionable playbook tailored to B2B
industrial events -- data centers, energy, HPC/AI, bitcoin mining, telecom.

## Setup

Parse the user's request to extract the following parameters:

| Parameter       | Required | Example                              |
|-----------------|----------|--------------------------------------|
| Event name      | Yes      | Data Center World 2026               |
| Dates           | Yes      | March 16-19, 2026                    |
| Location        | Yes      | Austin Convention Center, TX         |
| Booth size/type | Yes      | 10x10 inline, 20x20 island, tabletop |
| Goals           | Yes      | lead gen, brand awareness, partnership, product launch |
| Budget range    | Yes      | $15,000-$25,000 all-in               |
| Team size       | Yes      | 4 people attending                   |
| Products/focus  | No       | Immersion cooling, liquid CDUs       |
| Target personas | No       | Data center ops managers, CTOs       |
| Speaking intent | No       | Yes/No -- want to submit a talk?     |
| Partners        | No       | Joint booth or co-marketing partners |

If any required parameter is missing, use `AskUserQuestion` to collect it before
proceeding. Ask in a single consolidated prompt rather than one question at a time.

Example prompt:

```
I need a few details to build your event plan:
1. What are the event dates?
2. What booth size are you planning (e.g., 10x10, 20x20, tabletop)?
3. What is your primary goal: lead gen, brand awareness, partnership, product launch?
4. What is your approximate all-in budget?
5. How many team members are attending?
```

## Workflow

### Step 1: Event Research

Use `WebSearch` to research the event thoroughly. Run these searches:

1. **Event overview**: `"[Event Name] [Year]"` -- official site, dates, venue, schedule
2. **Past editions**: `"[Event Name] [Year-1] recap"` -- blog posts, attendee reviews
3. **Exhibitor list**: `"[Event Name] [Year] exhibitors"` or `"[Event Name] exhibitor list"`
4. **Speaker tracks**: `"[Event Name] [Year] speakers"` or `"[Event Name] call for speakers"`
5. **Competitor presence**: Search for known competitors + event name
6. **Co-located events**: Check if other conferences run alongside this one

From this research, compile:

- **Attendee profile**: typical titles, industries, company sizes
- **Estimated attendance**: total attendees and exhibitors
- **Competitor exhibitors**: list every direct competitor with booth presence
- **Speaking deadlines**: CFP open/close dates, notification timeline
- **Key hashtags**: official event hashtag plus any community tags
- **Venue logistics**: convention center details, parking, nearby hotels
- **Co-located events**: adjacent conferences that share attendees

If `WebSearch` does not return sufficient detail, use `WebFetch` on the event's
official website to pull schedule, exhibitor, and registration pages.

Document all findings in the research section of the output plan.

### Step 2: Pre-Event Plan (T-8 to T-1 weeks)

Generate a comprehensive, time-phased pre-event plan. Every action item must
include an **owner placeholder** (`[Owner: ___]`) and a **deadline** relative
to event start (`T-N weeks` or `T-N days`).

#### Collateral Preparation (T-8 to T-4 weeks)

- [ ] Booth graphics and signage designed and ordered `[Owner: ___]` `[T-8w]`
  - Key messages (max 3, readable from 10 feet)
  - Product visuals / hero images
  - QR codes linking to landing page, demo scheduler, digital card
- [ ] Printed materials ordered `[Owner: ___]` `[T-6w]`
  - Product datasheets (1-pager per product/solution)
  - Company brochure or capabilities overview
  - Case studies (2-3 relevant to event audience)
  - Reference `/collateral` skill outputs if available
- [ ] Digital assets prepared `[Owner: ___]` `[T-5w]`
  - Updated pitch deck tailored to event audience
  - Demo environment tested and stable
  - Product video reel (60-90 seconds)
  - Landing page for event with UTM tracking
- [ ] Giveaways and swag ordered `[Owner: ___]` `[T-6w]`
  - Prioritize practical items: USB-C hubs, phone chargers, cable organizers
  - Avoid generic tchotchkes -- they get thrown away
  - Premium tier for hot leads: branded Yeti, wireless charger
  - Estimate quantities: 2x expected booth visitors
- [ ] Business cards printed `[Owner: ___]` `[T-4w]`
  - Include QR code linking to digital card or calendar booking link
  - Order 150% of expected need (they go fast)

#### Social Campaign (T-4 to T-1 weeks)

Plan and schedule the following posts. Use the event hashtag and company hashtag
on every post.

**T-4 weeks: Announcement phase**
- [ ] "We're attending [Event]" announcement post (LinkedIn + X) `[Owner: ___]`
- [ ] LinkedIn event page created (or RSVP to official event page) `[Owner: ___]`
- [ ] Internal Slack/Teams announcement to rally team engagement `[Owner: ___]`

**T-3 weeks: Preview phase**
- [ ] "Here's what we're bringing" preview post `[Owner: ___]`
- [ ] Behind-the-scenes content: booth design preview, packing, etc. `[Owner: ___]`

**T-2 weeks: Engagement phase**
- [ ] Speaker announcement post (if applicable) `[Owner: ___]`
- [ ] Partner co-promotion posts (tag partner companies) `[Owner: ___]`
- [ ] "Book a meeting" CTA post with calendar link `[Owner: ___]`

**T-1 week: Final push**
- [ ] Booth number reveal: "Find us at booth #___" `[Owner: ___]`
- [ ] Daily posting schedule drafted for event week `[Owner: ___]`
- [ ] Photo/video assets prepped for real-time posting `[Owner: ___]`

**Hashtag strategy**:
- Always use: `#[EventHashtag]` + `#[CompanyHashtag]`
- Add vertical tags: `#DataCenter`, `#AI`, `#HPC`, `#Energy`, etc.
- Create event-specific tag if running a campaign: `#[Company]At[Event]`

#### Outreach (T-4 to T-1 weeks)

- [ ] Target account list built `[Owner: ___]` `[T-4w]`
  - Identify 20-50 accounts you want to meet
  - Cross-reference with exhibitor and attendee lists
  - Prioritize by deal stage, fit score, or strategic value
- [ ] Email campaign launched `[Owner: ___]` `[T-3w]`
  - **Template 1 -- Meeting request**: "We'll be at [Event]. Can we meet?"
  - **Template 2 -- See-you-there**: "Looking forward to connecting at [Event]"
  - **Template 3 -- Partner coordination**: "Let's align our presence at [Event]"
  - **Template 4 -- Customer invite**: "Join us for dinner during [Event]"
- [ ] LinkedIn outreach started `[Owner: ___]` `[T-3w]`
  - Connect with speakers and exhibitor contacts
  - Personalize with event context: "I see you're speaking at [Event]..."
- [ ] Key meetings pre-scheduled `[Owner: ___]` `[T-2w]`
  - Block 30-minute slots on team calendars
  - Confirm meeting location (booth, coffee area, offsite)
- [ ] Customer dinner/reception planned `[Owner: ___]` `[T-3w]`
  - Venue booked (near convention center)
  - Invitations sent to top 10-15 customers and prospects
  - Budget allocated: $100-150/person for dinner

#### Logistics (T-3 to T-1 weeks)

- [ ] Travel booked `[Owner: ___]` `[T-3w]`
  - Flights for all team members
  - Hotel near venue (check event block rate)
  - Ground transportation (rental car, rideshare budget)
- [ ] Booth setup plan finalized `[Owner: ___]` `[T-2w]`
  - Move-in date and time slot confirmed
  - Electrical, internet, and furniture orders placed with venue
  - Booth layout diagram completed
  - Union labor requirements checked (some venues require it)
- [ ] Materials shipped `[Owner: ___]` `[T-1w]`
  - Ship to venue advance warehouse (not hotel)
  - Include packing list and setup instructions
  - Track all shipments with confirmation numbers
- [ ] Team roles assigned `[Owner: ___]` `[T-2w]`
  - **Booth lead**: overall coordination, VIP handling
  - **Demo specialist**: runs live product demos
  - **Lead qualifier**: works the front of booth, captures leads
  - **Content person**: photos, social posts, note-taking
- [ ] Emergency kit packed `[Owner: ___]` `[T-1w]`
  - Extension cords, power strips, tape, zip ties, markers
  - Backup printed materials (USB drive with all digital files)
  - Phone chargers, portable battery packs
  - Pain relievers, throat lozenges, hand sanitizer
  - Emergency contacts: venue, hotel, shipping carrier, team cell numbers

### Step 3: At-Event Plan

#### Booth Strategy

**Elevator pitches** -- prepare and rehearse:
- **30-second version**: Who we are, what we do, why it matters to this audience
- **2-minute version**: Problem we solve, how we solve it, proof point, CTA

**Demo script** -- step-by-step flow:
1. Hook: start with the pain point the audience cares about
2. Show: 60-second live demo of the core value prop
3. Proof: reference a customer result or benchmark
4. Ask: qualifying question to gauge fit and interest
5. Capture: scan badge, note key details, assign follow-up tier

**Qualifying questions** -- use these to identify hot leads:
1. "What's your current approach to [problem we solve]?"
2. "What's driving your evaluation timeline?"
3. "Who else is involved in this decision?"
4. "What would a successful outcome look like for you?"

**Lead capture workflow**:
1. Scan badge (or collect business card)
2. Add quick notes: pain points, products of interest, timeline, budget
3. Assign tier:
   - **Hot**: active project, decision-maker, clear timeline
   - **Warm**: interested, exploring options, no immediate timeline
   - **Cold**: general interest, early research, future potential
4. Photograph any hand-written notes for backup
5. Enter into CRM or lead spreadsheet same day

**Shift schedule**:
- Morning shift: [Person A] + [Person B] (setup to lunch)
- Afternoon shift: [Person C] + [Person D] (lunch to close)
- Overlap: all hands on deck during peak hours (typically 10am-12pm, 2pm-4pm)
- Rule: booth is NEVER unattended during show hours. Stagger breaks.

#### Networking Strategy

- [ ] Priority meetings attended (from pre-scheduled list)
- [ ] Walk the floor: visit competitor booths (take notes, not photos)
- [ ] Attend 2-3 relevant sessions/talks for market intelligence
- [ ] Evening events and receptions: identify must-attend vs optional
- [ ] Partner check-ins: brief daily sync with co-marketing partners
- [ ] Collect competitor collateral discreetly

**Target connection list**:
- Speakers whose topics align with your solution
- Adjacent exhibitors (potential partners, not competitors)
- Analysts and press covering your space
- Industry association leaders

#### Content Capture

**Daily posting schedule**:
- Morning: "Day N kicks off at [Event]" with booth photo
- Midday: Demo highlight, interesting session quote, or meeting photo
- Afternoon: Insight or takeaway from a session
- Evening: Wrap-up post summarizing the day

**Shot list**:
- [ ] Team photo at booth (before doors open -- clean background)
- [ ] Booth traffic during peak hours
- [ ] Live demo in action (with attendee permission)
- [ ] Meeting handshakes / conversations
- [ ] Keynote stage and crowd shots
- [ ] Venue exterior and signage
- [ ] Partner booth visits
- [ ] Team dinner / evening event

**Talking points for social posts**:
- Industry trends mentioned in keynotes
- Surprise announcements from competitors or partners
- Customer conversations (anonymized): "A [title] from [industry] told us..."
- Product-market fit signals: "The #1 question at our booth today was..."

### Step 4: Post-Event Plan (T+1 day to T+4 weeks)

#### Immediate Actions (T+1 day)

- [ ] Team debrief meeting `[Owner: ___]` `[T+1d]`
  - What worked well?
  - What would we change?
  - Top 5 conversations / leads
  - Competitor intelligence summary
  - Key market signals and trends
- [ ] Lead data cleanup `[Owner: ___]` `[T+1d]`
  - Consolidate all lead sources (badge scans, cards, notes)
  - Standardize data format
  - Import into CRM with event source tag
  - Verify tier assignments (hot/warm/cold)
- [ ] Social thank-you posts `[Owner: ___]` `[T+1d]`
  - "That's a wrap on [Event]!" with highlight photo
  - Thank partners, organizers, and visitors by tag
- [ ] Quick recap email to leadership `[Owner: ___]` `[T+1d]`
  - Leads collected: ___ (target was: ___)
  - Meetings held: ___ (target was: ___)
  - Top opportunities identified
  - Initial impressions and recommendations

#### Follow-Up Sequence

Design and execute a tiered follow-up cadence:

**Hot leads (T+1 to T+3 days)**:
- Day 1: Personal email from the person they spoke with at the booth
- Day 2: LinkedIn connection request with personalized note
- Day 3: Send relevant case study or technical deep-dive
- Day 5: Phone call to schedule demo or next meeting
- Urgency: these leads are evaluating NOW -- speed matters

**Warm leads (T+3 to T+7 days)**:
- Day 3: Thank-you email with link to event recap content
- Day 5: Share relevant whitepaper or industry report
- Day 7: Invite to upcoming webinar or product demo
- Day 14: Check-in email with new content piece
- Nurture: keep them engaged without being pushy

**Cold leads (T+7 to T+14 days)**:
- Day 7: Generic thank-you email with company overview
- Day 14: Enroll in monthly newsletter or content drip
- Ongoing: quarterly check-in or re-engagement campaign
- Long game: these are future pipeline, not immediate deals

**Email templates for each tier**:
- Subject lines that reference the event: "Following up from [Event]"
- Personalize with booth conversation details
- Include one clear CTA per email
- Track opens and clicks to re-prioritize tiers

#### Content Production (T+1 to T+7 days)

- [ ] Event recap blog post `[Owner: ___]` `[T+3d]`
  - 800-1200 words covering key takeaways
  - Include 3-5 photos from the event
  - SEO-optimized for "[Event Name] recap [Year]"
- [ ] Photo gallery published `[Owner: ___]` `[T+2d]`
  - Select top 15-20 photos
  - Post to company blog and social channels
- [ ] Highlight reel video `[Owner: ___]` `[T+5d]`
  - 60-90 second cut from booth and event footage
  - Add captions and company branding
- [ ] Key insights thread on X `[Owner: ___]` `[T+2d]`
  - 5-8 tweet thread with top takeaways
  - Tag speakers and companies mentioned
- [ ] LinkedIn long-form post `[Owner: ___]` `[T+3d]`
  - Personal post from executive or team lead
  - Authentic tone: "3 things I learned at [Event]"
  - Tag relevant people and companies

#### ROI Measurement

Track these metrics and report at 30/60/90 days post-event:

| Metric                      | Target | Actual | Notes |
|-----------------------------|--------|--------|-------|
| Total leads collected       |        |        |       |
| Hot leads                   |        |        |       |
| Warm leads                  |        |        |       |
| Cold leads                  |        |        |       |
| Pre-scheduled meetings held |        |        |       |
| Impromptu meetings          |        |        |       |
| Speaking sessions delivered  |        |        |       |
| Social impressions (event week) |    |        |       |
| Social engagement rate      |        |        |       |
| Blog post views             |        |        |       |
| Pipeline generated (30d)    |        |        |       |
| Pipeline generated (60d)    |        |        |       |
| Pipeline generated (90d)    |        |        |       |
| Deals closed (attributed)   |        |        |       |
| Total event cost            |        |        |       |
| Cost per lead               |        |        |       |
| Cost per meeting            |        |        |       |

**Budget breakdown template**:

| Category              | Budgeted | Actual | Variance |
|-----------------------|----------|--------|----------|
| Booth space           |          |        |          |
| Booth build / graphics|          |        |          |
| Travel (flights)      |          |        |          |
| Hotel                 |          |        |          |
| Meals & entertainment |          |        |          |
| Shipping              |          |        |          |
| Printed materials     |          |        |          |
| Swag / giveaways      |          |        |          |
| Sponsorship add-ons   |          |        |          |
| Miscellaneous         |          |        |          |
| **Total**             |          |        |          |

### Step 5: Speaking Proposal (if applicable)

If speaking is a goal, generate a complete submission package:

**Title options** -- provide three styles:
1. **Provocative**: challenges conventional wisdom or states a bold position
   - Example: "Why Your Data Center Cooling Strategy Is Already Obsolete"
2. **Data-driven**: leads with a metric or research finding
   - Example: "Cutting PUE by 40%: Lessons from 12 Immersion Deployments"
3. **Question-based**: poses the question the audience is asking
   - Example: "Can Liquid Cooling Handle the Next Generation of AI Workloads?"

**Abstract** (200 words):
- Paragraph 1: The problem or trend (why this matters now)
- Paragraph 2: What the audience will learn (specific, actionable)
- Paragraph 3: Speaker credibility (why you're the one to give this talk)

**Speaker bio** (100 words):
- Current role and company (1 sentence)
- Relevant experience and expertise (2 sentences)
- Notable achievements or credentials (1 sentence)
- Personal angle or passion (1 sentence)

**Key takeaways** (3-4 bullets):
- Start each with an action verb: "Learn...", "Discover...", "Understand..."
- Be specific: include metrics, frameworks, or tools
- Align with event theme and track topics

**Audience relevance statement**:
- Who is this talk for? (titles, industries)
- What will they be able to do after attending?
- How does this fit the event's stated theme or focus areas?

**Technical requirements**:
- Slides (16:9 format, template if provided by event)
- Live demo: yes/no, internet required, backup plan
- Video playback: yes/no, format and length
- Handouts or QR code to downloadable resources

**Submission checklist**:
- [ ] Title selected
- [ ] Abstract written and reviewed
- [ ] Speaker bio current and tailored to event
- [ ] Headshot (high-res, professional)
- [ ] Key takeaways drafted
- [ ] Technical requirements documented
- [ ] Submission form completed before deadline

### Step 6: Partner Co-Marketing (if applicable)

If the user is co-marketing with partners at the event:

**Joint announcement template**:
- "[Company A] and [Company B] to showcase [joint solution] at [Event]"
- Include quotes from both companies
- Mention booth numbers and demo schedule
- Distribute via both companies' PR channels

**Co-branded asset checklist**:
- [ ] Joint solution brief (1-pager)
- [ ] Co-branded slide deck (both logos, shared content)
- [ ] Combined demo script showing integration
- [ ] Joint case study (if available)
- [ ] Approval from both marketing teams

**Social media cross-promotion plan**:
- Both companies share announcement post
- Tag each other in event-related content
- Share each other's speaking sessions
- Joint "visit us at booth #___" posts
- Post-event: shared recap content

**Approval workflow**:
1. Draft content created by lead company
2. Review by partner marketing team (allow 5 business days)
3. Legal review if needed (allow additional 3 days)
4. Final sign-off from both sides
5. Coordinated publish date and time

**Lead sharing agreement outline**:
- Define what constitutes a shared lead
- Agree on data fields to share
- Set timeline for lead handoff (within 48 hours post-event)
- Establish follow-up ownership rules
- NDA or data sharing agreement in place before event

## Output

Write the completed event plan to the project directory:

```bash
mkdir -p .gstack/marketing/events/{event-slug}
```

Write the plan to `.gstack/marketing/events/{event-slug}/plan.md`.

The `{event-slug}` should be a kebab-case version of the event name with the year,
e.g., `data-center-world-2026`, `otc-2026`, `sc-conference-2025`.

After writing the file, output a **summary timeline** to the conversation showing
the major milestones:

```
T-8w  Booth graphics and collateral design starts
T-6w  Print materials and swag ordered
T-4w  Social campaign begins, outreach starts
T-3w  Travel booked, logistics finalized
T-2w  Key meetings scheduled, team roles assigned
T-1w  Materials shipped, final prep
T-0   EVENT WEEK
T+1d  Team debrief, lead cleanup, thank-you posts
T+3d  Hot lead follow-up, recap blog post
T+7d  Warm lead nurture, insights thread
T+14d Cold lead enrollment, ROI initial report
T+30d Pipeline review, cost-per-lead calculation
T+90d Full ROI measurement and event retrospective
```

## Important Rules

1. **Every action item must have an owner placeholder and deadline.** Use
   `[Owner: ___]` and `[T-Nw]` or `[T+Nd]` format consistently.

2. **Include specific event hashtags.** Research and include the actual hashtags
   used by the event, not generic guesses.

3. **Reference competitor exhibitors by name.** The research step should identify
   real competitors and name them in the plan.

4. **Budget breakdowns where applicable.** Include cost estimates or ranges based
   on event research (booth cost, travel, etc.).

5. **All dates relative to event date.** Use T-minus (before) and T-plus (after)
   notation so the plan works regardless of specific dates.

6. **Practical over theoretical.** Every recommendation should be actionable.
   Include templates, checklists, and specific scripts -- not abstract advice.

7. **Tier your leads.** Always use the hot/warm/cold framework with different
   follow-up cadences for each tier.

8. **Never leave the booth empty.** The shift schedule must ensure continuous
   coverage during all show hours.

9. **Capture content daily.** Social posting should happen in real-time, not
   after the event. Plan for daily content creation.

10. **Measure everything.** Define targets before the event and track actuals
    against them. ROI measurement is not optional.
