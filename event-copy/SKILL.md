---
name: event-copy
version: 1.0.0
description: |
  Generate event-related marketing content: pre-event social campaigns, booth
  handouts, email sequences, event recaps, and follow-up emails. Tactical
  execution companion to /event-plan. Reads existing event plans for context.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebSearch
---

# Event Copy Skill

Generate polished, ready-to-use event marketing content for B2B industrial
companies. This skill produces five content types: pre-event social campaigns,
booth handouts, email sequences, event recap posts, and tiered follow-up emails.

## Setup

1. Parse the user request to identify:
   - Event name
   - Content type: `pre-event-campaign`, `booth-handout`, `email-sequence`,
     `recap-post`, or `follow-up-email`

2. Derive the event slug from the event name (lowercase, hyphens, no special
   characters). Check if an event plan exists:

```bash
cat .gstack/marketing/events/{event-slug}/plan.md
```

3. If an event plan exists, extract all relevant context from it:
   - Event name, dates, and location
   - Booth number
   - Key products and solutions being showcased
   - Target audience and personas
   - Messaging pillars and value propositions
   - Speaker sessions or demo schedule
   - Goals and KPIs

4. If no event plan exists, ask the user for the following before proceeding:
   - Event name and dates
   - Booth number (if applicable)
   - Key products or solutions to highlight
   - Target audience description
   - Any specific messaging or themes to emphasize
   - Company name and tagline

## Content Type Workflows

### 1. Pre-Event Social Campaign

Generate a 5-post sequence across LinkedIn and X, spaced from T-14 days to
T-1 day before the event.

**Post 1 -- T-14 days (LinkedIn): Attendance Announcement**

- Open with a direct statement: "We're attending [Event]"
- Mention booth number and hall/location if known
- Describe what you are showing and why it matters to the audience
- Close with a CTA: "Book a meeting" with a calendar link placeholder
- Include the event hashtag
- Format: use LinkedIn line breaks (one sentence per line) for readability
- Target length: 150-200 words

**Post 2 -- T-10 days (X): Teaser/Preview**

- Hint at what you will demonstrate without revealing everything
- Use the event hashtag and tag the event account if known
- CTA: "Stop by booth #[X]"
- Stay within 280 characters
- No emojis; use punctuation for emphasis

**Post 3 -- T-7 days (LinkedIn): Deep Content**

- Share a preview insight, data point, or trend related to your presentation
  topic or demo theme
- Position your team as thought leaders in the space
- Reference a specific stat or industry challenge
- CTA: "See our live demo at [Event]"
- Format: LinkedIn line breaks, 200-250 words
- Include the event hashtag

**Post 4 -- T-3 days (X): Countdown/Excitement**

- Lead with "3 days until [Event]"
- Highlight a specific session, demo time, or scheduled meeting opportunity
- Tag the event account
- Include the event hashtag
- Stay within 280 characters

**Post 5 -- T-1 day (LinkedIn): Final Push**

- Lead with "See you tomorrow at [Event]"
- Restate booth number and meeting booking link
- Suggest the user include team member photos or a booth preview image
- Mention specific times you will be available
- Format: LinkedIn line breaks, 100-150 words
- Include the event hashtag

**Tone and style rules for all posts:**

- B2B industrial tone throughout: no emojis, no hype language
- Technical credibility: reference specific capabilities, not vague promises
- Data-driven: include numbers, metrics, or quantified outcomes where possible
- Platform-specific formatting: LinkedIn line breaks for readability, X within
  character limits

### 2. Booth Handout

Generate a 1-page leave-behind document structured for 10-second scannability.

**Structure (top to bottom):**

1. **Header**: Company logo placeholder + tagline
2. **Headline**: The number-one problem you solve, stated as a question
   - Example: "Still losing 12% of production to unplanned downtime?"
3. **Three key messages**: Each is 1-2 sentences with a quantified benefit
   - Format as three distinct blocks or columns
   - Each block: bold claim + supporting sentence with a number
   - Example: "Cut mean time to resolution by 40%. Our platform identifies root
     cause in minutes, not hours."
4. **QR code placeholder**: Links to a landing page or digital content hub
   - Note: "QR code linking to [URL placeholder]"
5. **Customer proof point**: One metric from a real or representative case study
   - Format: "[Customer type] achieved [metric] within [timeframe]"
6. **Contact information**: Website, email, social handles
7. **Event badge**: "Booth #[X] at [Event] [Year]"

**Formatting notes for the user (include these in the output):**

- Design for standard US Letter (8.5 x 11 in) or A4
- Maintain generous white space -- this is not a wall of text
- Use large font sizes: headline at 24pt+, key messages at 14pt+
- Must be fully scannable in 10 seconds by someone walking a trade show floor
- Suggest brand colors for headers and accent elements
- Recommend a single product image or diagram if available

### 3. Email Sequence

Generate three emails: announcement, reminder, and last-chance.

**Email 1: Announcement (send T-3 weeks before event)**

- Subject line: provide 3 options
  - Option A: Question format (e.g., "Heading to [Event]? Let's connect.")
  - Option B: Benefit format (e.g., "See how [Company] cuts [problem] at [Event]")
  - Option C: Event-specific (e.g., "[Event] [Year]: Book your meeting with [Company]")
- Preview text: first 60 characters, optimized for mobile inbox display
- Body structure:
  - Opening: why this event matters to the recipient
  - Middle: what you are showing and one key benefit
  - CTA: book a meeting (button text + link placeholder)
- PS line: "Visit us at Booth #[X]"
- Target length: 150-200 words

**Email 2: Reminder (send T-1 week before event)**

- Subject line: provide 3 options
  - Include a new piece of information as the hook
- Preview text: first 60 characters
- Body structure:
  - Opening: reference new information (speaker slot, partner announcement,
    specific demo times)
  - Middle: reinforce the meeting CTA
  - Add scarcity if applicable: "Limited meeting slots remaining"
- CTA: book a meeting or add to calendar
- PS line with booth number
- Target length: 120-150 words

**Email 3: Last Chance (send T-2 days before event)**

- Subject line: provide 3 options (urgency-focused)
  - Example: "Last chance to book a meeting at [Event]"
- Preview text: first 60 characters
- Body structure:
  - Opening: final push, reference specific days/times available
  - Middle: walk-in welcome message for those who cannot pre-book
  - CTA: direct calendar link (button text + link placeholder)
- PS line: booth number and team availability
- Target length: 100-120 words

**For each email, output these elements:**

- Subject line (3 options labeled A, B, C)
- Preview text
- Body (with clear section breaks)
- CTA button text
- PS line

All emails follow B2B industrial tone: professional, direct, no fluff.

### 4. Event Recap Post

Generate a blog post structure for post-event content marketing.

**Title format:** "[Event] [Year]: [X] Key Takeaways for [Industry]"

**Structure:**

1. **Introduction** (2-3 sentences)
   - What the event was, where it took place, your level of participation
   - Set the stage for the takeaways

2. **Takeaway sections** (3-5 sections, one per takeaway)
   Each section contains:
   - **Subheading**: concise takeaway statement
   - **Observation**: what you saw, heard, or experienced on the floor
   - **Implication**: what this means for the industry or the reader's business
   - **Your perspective**: how your solution or approach relates (keep this
     proportional -- do not turn every takeaway into a sales pitch)
   - **Image placeholder**: "[Photo: description of suggested image]"

3. **Quote block**
   - A quote from a team member or a conversation partner (with permission note)
   - Format as a pull quote for visual interest

4. **Conclusion** (2-3 sentences)
   - Forward-looking statement about the industry direction
   - Tie back to your company's role

5. **CTA**
   - Link to related content (whitepaper, case study, product page)
   - Or: "Talk to our team about [topic]"

**Tone:** analytical and authoritative. Report on the industry, not just on your
booth traffic. Demonstrate that your team is plugged into market trends.

**Target length:** 800-1200 words.

### 5. Follow-Up Email

Generate three tiered follow-up emails based on lead quality.

**Hot Lead** (requested demo, pricing, or scheduled meeting at the event)

- Subject: personal, reference the specific conversation
  - Example: "Following up on our [topic] conversation at [Event]"
- Body:
  - Opening: "Great meeting you at [Event]. As discussed, [specific thing]..."
  - Reference what was talked about using personalization placeholders
  - Attach relevant collateral: case study, datasheet, or pricing guide
  - CTA: specific next step -- schedule a call, send a proposal, grant trial
    access
- Send timing: T+1 day (within 24 hours of event close)
- Target length: 80-120 words
- Personalization placeholders: [name], [company], [topic discussed],
  [specific product], [agreed next step]

**Warm Lead** (stopped by booth, asked questions, showed interest)

- Subject: value-add, not salesy
  - Example: "A resource on [topic] from [Event]"
- Body:
  - Opening: "Good connecting at [Event]. Thought you'd find this relevant..."
  - Include one piece of valuable content (case study, whitepaper, benchmark
    report)
  - Brief description of why this content is relevant to their situation
  - CTA: "Happy to walk through this in more detail"
- Send timing: T+3 days
- Target length: 80-100 words
- Personalization placeholders: [name], [company], [topic discussed]

**Cold Lead** (badge scan only, minimal or no conversation)

- Subject: educational, low-pressure
  - Example: "Thanks for visiting us at [Event] -- here's a quick read"
- Body:
  - Opening: "Thanks for stopping by our booth at [Event]."
  - Include one broadly relevant piece of content
  - No reference to specific conversations (there were none)
  - CTA: soft -- "If you'd like to learn more, we're here"
- Send timing: T+7 days
- Target length: 60-80 words
- Personalization placeholders: [name], [company]

**For all tiers:** B2B industrial tone. No exclamation marks. No "I hope this
email finds you well." Direct and respectful of the recipient's time.

## Output

1. Create the output directory:

```bash
mkdir -p .gstack/marketing/events/{event-slug}/copy/
```

2. Write the content to the appropriate file based on content type:
   - `pre-event-campaign.md` for social campaign posts
   - `booth-handout.md` for the leave-behind document
   - `email-sequence.md` for the 3-email pre-event sequence
   - `recap-post.md` for the event recap blog post
   - `follow-up-emails.md` for the tiered follow-up emails

3. Output the primary content to the conversation so the user can review
   immediately.

4. Confirm the file path where content was saved.

## Important Rules

- Always include the event hashtag in every social media post.
- Email subject lines: always provide exactly 3 options labeled A, B, and C.
- Booth handout: design every element for 10-second scannability. If it takes
  longer to read, it is too long.
- Follow-up emails: use personalization placeholders for [name], [company],
  and [topic discussed] so the sales team can customize before sending.
- All content follows B2B industrial tone: professional, technically credible,
  no emojis, no hype, data-driven where possible.
- Reference the booth number consistently across all content types.
- If an event plan exists at `.gstack/marketing/events/{event-slug}/plan.md`,
  pull all details from it. Do not re-ask the user for information that is
  already documented in the plan.
- When generating multiple content types in one session, maintain consistency
  in messaging, booth number, product descriptions, and CTAs across all pieces.
- Use WebSearch to look up the event website for accurate dates, venue details,
  and hashtags if the user has not provided them.
