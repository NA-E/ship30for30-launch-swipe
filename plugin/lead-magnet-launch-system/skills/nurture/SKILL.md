---
name: nurture
description: >
  Write a complete 6-email onboarding welcome sequence for a newsletter: 1 welcome email, 4 value/resource emails, and 1 upsell/graduation email. Each email links to existing newsletter content and follows a proven framework for reducing churn, delivering value, and bridging to a paid product. Uses a guided workflow: analyze each resource, agree on the angle, then write. Trigger on "onboarding sequence", "welcome sequence", "welcome series", "onboarding emails", "write my welcome emails", "new subscriber emails", "email onboarding", "reduce churn emails", "6-email sequence", "write onboarding for my newsletter", or any request to create emails that onboard new subscribers using existing content. Also trigger when writing emails that link to newsletter articles, building a welcome flow, or creating emails segmented by reader goals/archetypes.
---

# Email Onboarding Welcome Sequence

Write a complete 6-email onboarding welcome sequence that turns new subscribers into engaged readers and paying customers — using your existing newsletter content as the value engine.

---

## The System

This skill creates a 6-email sequence with 3 distinct email types:

| # | Type | Job |
|---|------|-----|
| 0 | **Welcome + Free Asset** | Set expectations, deliver a quick win, invite them to a survey/next step |
| 1-3 | **Value Emails** | Each targets a sub-problem within their bigger goal, links to a curated newsletter issue |
| 4 | **Upsell / Graduation** | Celebrate progress, recap the 3 resources, bridge to a paid product |

Each email type has its own template, structure, and writing rules. See the reference files for detailed templates:

- `references/welcome-email.md` — Template and rules for Email 0
- `references/value-email.md` — Template, analysis process, and rules for Emails 1-3
- `references/upsell-email.md` — Template and rules for Email 4

**Read the relevant reference file before writing each email type.**

---

## How to Use This Skill

### Step 1: Gather Inputs

When triggered, ask the user for the following:

> To build your onboarding sequence, I need:
>
> 1. **Newsletter name & description** — What's your newsletter about? Who's it for?
> 2. **Subscriber archetype** — What goal did this subscriber indicate? (e.g., "I want to grow my audience")
> 3. **Sender name(s)** — Who signs the emails? (e.g., "Dickie & Cole")
> 4. **Welcome asset** (for Email 0) — A free resource to deliver immediately (name + link)
> 5. **3 curated newsletter issues** (for Emails 1-3) — The articles you want to link to. For best results, paste the full content of each article. At minimum, provide the title, link, and a description of what's inside.
> 6. **Paid product** (for Email 4) — Name, description, key benefit, and link
> 7. **Any key links** — Archive, prompt library, product page, free trial, etc.

If the user wants to work through emails one at a time (guided mode), collect inputs incrementally as needed. If they want to batch, collect everything upfront.

### Step 2: Choose Workflow Mode

Ask the user:

> How would you like to work through these?
>
> **Guided** — We'll tackle one email at a time. For each value email, I'll analyze the content, we'll agree on the angle, then I'll write it.
>
> **Batch** — Give me everything and I'll write all 6 in one pass.

Default to guided if the user doesn't specify — it produces better results.

### Step 3: Write the Emails

**For the Welcome Email (Email 0):**
- Read `references/welcome-email.md`
- Write using the template and rules provided

**For each Value Email (Emails 1-3) in Guided Mode:**
- Read `references/value-email.md`
- Run the analysis process on the newsletter content
- Present the analysis to the user and agree on the sub-problem
- Then write the email using the template

**For each Value Email in Batch Mode:**
- Read `references/value-email.md`
- Run the analysis internally, pick the strongest sub-problem, and write
- Note: results are good but guided mode gives the user more control

**For the Upsell Email (Email 4):**
- Read `references/upsell-email.md`
- Write using the 3 completed value emails as context

### Step 4: Deliver

Output each email with:
- Subject line (+ 1-2 alternatives)
- Preview text
- Full email body
- Day number label (e.g., "Email 0: Welcome" / "Email 1: Value" / etc.)

---

## Writing Style Guidelines (Apply to ALL Emails)

These rules apply across every email in the sequence:

**Voice & Tone:**
- Friendly, educational, conversational, explanatory
- Walk the reader through logic clearly
- Explain what things mean in plain terms
- Give context and reasoning — it should feel like teaching, not pitching
- Confident but not pushy. Encouraging but not cheesy.

**Flow & Transitions:**
- Use connecting words to pull the reader sentence-to-sentence: "More specifically," "With that in mind," "While," "Which means," "But," "Because," "In other words," "And," "So," "Now," etc.
- Smooth transitions between paragraphs — each sentence should make you want to read the next
- Avoid choppy signpost phrases like "Here's the thing:", "The real reason?", "Here's the problem:"
- Avoid direct accusatory "You keep doing X" statements
- Write actual flowing sentences, not announcement-style copy

**Formatting:**
- Maximum 3 lines per paragraph
- One idea per paragraph
- Bold key phrases for scannability
- Use "•" or "-" for bullet points
- Strategic line breaks for readability
- Emojis: sparingly (0-2 max per email, only if it fits)
- Links should be clearly visible, not buried in paragraphs

**What to AVOID:**
- AI slop: "game-changer," "unlock," "elevate," "leverage" (as a verb for non-physical things), "deep dive," "at the end of the day," "it's important to note"
- Corporate newsletter voice — this is an email from a person
- Pressure tactics or artificial urgency
- Overusing exclamation points
- Long paragraphs that feel overwhelming
- Making them feel bad if they don't buy

**Sign-off pattern (all emails except the upsell):**

```
Chat soon,

{Sender Name}
```

---

## Quality Criteria

The complete sequence must:

- **Feel cohesive** — Each email references the subscriber's stated goal and builds on the last
- **Deliver real value** — Every value email gives them something actionable, not just a teaser
- **Reduce churn** — By immediately helping them with their #1 problem, they stay subscribed
- **Bridge naturally to paid** — The upsell email should feel like a logical graduation, not a sales pitch
- **Be ready to send** — Copy/paste directly into your email platform (Kit, Substack, ConvertKit, etc.)
- **Sound like a real person** — Not a marketing automation. A human who remembers what you told them.
