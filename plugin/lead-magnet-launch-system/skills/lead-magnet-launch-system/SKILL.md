---
name: lead-magnet-launch-system
description: >
  Orchestrate a complete lead magnet launch from start to finish using an 8-phase guided workflow. Takes a piece of published content and walks through ideation, naming, mockup visuals, landing page copy, a visual landing page mockup, a 6-email onboarding sequence, a viral giveaway email, and building the actual lead magnet asset. Each phase builds on the last with human checkpoints between phases. Trigger on "lead magnet launch", "launch system", "build a lead magnet end to end", "full lead magnet workflow", "run the launch system", "lead magnet pipeline", or any request to go from content to a complete lead magnet launch. Also trigger when the user wants to run multiple lead magnet skills in sequence or asks for "the whole thing."
user-invocable: true
---

# Lead Magnet Launch System — Router

An 8-phase guided workflow that takes a piece of published content and produces everything you need to launch a lead magnet: ideas, a name, mockup visuals, landing page copy, a visual page mockup, a 6-email onboarding sequence, a viral giveaway launch email, and the lead magnet asset itself.

---

## The Pipeline

| Phase | Name | What it produces | Skill |
|-------|------|-----------------|-------|
| 1 | **Ideate** | 10 lead magnet ideas by effort level | `../ideate/SKILL.md` |
| 2 | **Name** | 15 high-converting names in 3 categories | `../name/SKILL.md` |
| 3 | **Visualize** | 3 mockup image prompt variations | `../visualize/SKILL.md` |
| 4 | **Convert** | Headlines, sub-headlines, CTAs | `../convert/SKILL.md` |
| 5 | **Mockup** | Visual landing page mockup (for review) | `../mockup/SKILL.md` |
| 6 | **Nurture** | 6-email onboarding welcome sequence | `../nurture/SKILL.md` |
| 7 | **Promote** | Viral giveaway email newsletter | `../promote/SKILL.md` |
| 8 | **Build** | The actual lead magnet asset | `../build/SKILL.md` |

---

## Routing

**Full pipeline** ("lead magnet launch", "run the whole thing", "build a lead magnet end to end"):
Run in order: ideate > name > visualize > convert > mockup > nurture > promote > build

**Individual skills:**

| Intent | Skill |
|--------|-------|
| "brainstorm ideas", "lead magnet ideas", "ideate" | `../ideate/SKILL.md` |
| "name my lead magnet", "generate names" | `../name/SKILL.md` |
| "mockup images", "product mockup", "visualize" | `../visualize/SKILL.md` |
| "landing page copy", "write my headline", "convert" | `../convert/SKILL.md` |
| "page mockup", "show me the page", "preview layout" | `../mockup/SKILL.md` |
| "email sequence", "onboarding emails", "nurture" | `../nurture/SKILL.md` |
| "giveaway email", "launch email", "promote" | `../promote/SKILL.md` |
| "build the lead magnet", "create the asset", "write the deliverable" | `../build/SKILL.md` |

If the user says a specific trigger, go directly to that skill. If they say something broad like "lead magnet launch," check the Launch Brief first — if it exists and has progress, resume from the next pending phase. If starting fresh, begin with Phase 1 and move through the pipeline step by step.

---

## How This Workflow Operates

### Core Principles

1. **Human checkpoint between every phase.** Never auto-advance. After each phase, present the output, ask the user to pick their winner or approve, and confirm before moving on.

2. **Context carries forward.** Decisions from earlier phases become inputs to later phases. The user should never have to re-state something they already decided. Track all decisions in the Launch Brief (see below).

3. **The user can start anywhere.** If they already have a name and just need emails, let them jump to Phase 6. If they only want Phases 1-4, that's fine. The pipeline is sequential by default but modular by design.

4. **Use the actual skills.** For every phase, read the corresponding SKILL.md and follow its process. This router orchestrates the skills — it doesn't replace them.

---

## Workflow

### Step 0: Kickoff & Launch Brief

When the user triggers this workflow, start by collecting foundational context that carries through all 8 phases:

> Let's build your complete lead magnet launch. To get started, I need a few things:
>
> 1. **Your content** — Paste the full post, newsletter, article, or transcript we're building the lead magnet from
> 2. **Target audience** — Who is this content for?
> 3. **Business model** — How does your email list tie to revenue? (courses, coaching, SaaS, etc.)
> 4. **Sender name(s)** — Who signs the emails? (e.g., "Dickie & Cole")
> 5. **Newsletter name** (if you have one) — For the email phases later
> 6. **Paid product** (for the upsell email) — Name, description, key benefit, and link

Then ask:

> Do you want to go through all 8 phases, or jump to a specific one?

Create a **Launch Brief** that you maintain throughout the workflow. This is your running document of decisions. After each phase, update it with the user's selection.

**Launch Brief format:**

```
# Launch Brief

## Foundation
- Content: [title/topic]
- Audience: [target audience]
- Business model: [how list ties to revenue]
- Sender: [name(s)]
- Newsletter: [name]
- Paid product: [name + link]

## Decisions
- Phase 1 — Chosen idea: [pending]
- Phase 2 — Chosen name: [pending]
- Phase 3 — Chosen visual direction: [pending]
- Phase 4 — Approved headline: [pending]
- Phase 4 — Approved sub-headline: [pending]
- Phase 4 — Approved CTA: [pending]
- Phase 5 — Mockup approved: [pending]
- Phase 6 — Email sequence approved: [pending]
- Phase 7 — Giveaway email approved: [pending]
- Phase 8 — Lead magnet asset built: [pending]
```

---

### Phase 1: Ideate

**Use skill:** `../ideate/SKILL.md`

Read the skill's SKILL.md and follow its process. The foundational context from Step 0 provides the required inputs (content, audience, business model).

**After the skill produces 10 ideas:**

Present all 10 organized by effort level. Then ask:

> Which idea do you want to move forward with? Pick a number, or tell me what you like from multiple ideas and I'll combine them.

**Update the Launch Brief** with their choice. Then confirm:

> Great — moving to Phase 2: Naming. Ready?

---

### Phase 2: Name

**Use skill:** `../name/SKILL.md`

The skill requires 4 inputs. Auto-fill from the Launch Brief:
- **Who is this for?** → audience from Step 0
- **What single problem does it solve?** → extract from the chosen idea
- **What format is it?** → extract from the chosen idea
- **What does this prepare them to do next?** → paid product from Step 0

Confirm these with the user before generating, in case they want to adjust.

**After the skill produces 15 names:**

Present all 15 in their 3 categories. Then ask:

> Which name do you want to go with? Or give me feedback and I'll generate more.

Allow iteration. When they pick one, **update the Launch Brief** and confirm:

> Locked in: "{chosen name}". Moving to Phase 3: Visualize. Ready?

---

### Phase 3: Visualize

**Use skill:** `../visualize/SKILL.md`

Auto-fill from the Launch Brief:
- **Lead magnet name** → from Phase 2
- **Lead magnet type** → from Phase 1 (chosen idea's format)
- **What's inside** → from Phase 1 (chosen idea's description)

Ask the user for the remaining optional inputs:
- Brand colors
- Style preference
- AI image tool preference

**After the skill produces 3 variations:**

Present all 3. Then ask:

> Which visual direction do you prefer — A (Clean Product Shot), B (Lifestyle Context), or C (Device Mockup)? This will inform the landing page mockup in Phase 5.

**Update the Launch Brief** with their visual direction choice.

---

### Phase 4: Convert

**Use skill:** `../convert/SKILL.md`

Auto-fill from the Launch Brief:
- **Lead magnet title** → from Phase 2 (chosen name)
- **Description** → from Phase 1 (chosen idea)
- **Target audience** → from Step 0
- **#1 objection** → ask the user (this is the one input that can't be auto-filled)

Follow the skill's sequential process: 20 headlines → user picks → 20 sub-headlines → user picks → 20 CTAs → user picks.

**Update the Launch Brief** with the approved headline, sub-headline, and CTA.

---

### Phase 5: Mockup

**Use skill:** `../mockup/SKILL.md`

This phase takes the approved copy from Phase 4 and the visual direction from Phase 3 and renders a visual landing page mockup as a React artifact.

Auto-fill everything from the Launch Brief — no new inputs needed.

The mockup is for review only — the user will build the real page elsewhere (Substack, Carrd, ConvertKit, etc.). The goal is to let them see how the copy looks on a page before they commit.

**After presenting the mockup:**

> Here's how your landing page could look. This is a visual mockup — you'll build the real page in your platform. Does the layout and copy feel right, or do you want to adjust anything before we move to the emails?

Allow iteration on copy or layout. When approved, **update the Launch Brief**.

---

### Phase 6: Nurture

**Use skill:** `../nurture/SKILL.md`

Auto-fill from the Launch Brief:
- **Newsletter name & description** → from Step 0
- **Subscriber archetype** → ask the user (what goal did this subscriber indicate?)
- **Sender name** → from Step 0
- **Welcome asset** → the lead magnet itself (name + landing page link from Phase 4)
- **Paid product** → from Step 0

**Remaining inputs the user must provide:**
- 3 curated newsletter issues (title + link, or full content for better results)
- Any key links (archive, product page, free trial, etc.)

Nudge them to paste full article content for best results.

Follow the skill's process (guided or batch mode, per user preference).

**Update the Launch Brief** when the sequence is approved.

---

### Phase 7: Promote

**Use skill:** `../promote/SKILL.md`

Auto-fill from the Launch Brief:
- **Lead magnet name** → from Phase 2
- **What's inside** → from Phase 1
- **Target audience** → from Step 0
- **Big outcome/promise** → from Phase 4 (the approved headline captures this)
- **Sender name** → from Step 0
- **Link URL** → landing page URL if available

Ask for credibility/social proof if not already captured.

**After the email is written:**

Present it with subject line alternatives and preview text. When approved, **update the Launch Brief**.

---

### Phase 8: Build

**Use skill:** `../build/SKILL.md`

Auto-fill from the Launch Brief:
- **Lead magnet name** → from Phase 2
- **Format** → from Phase 1 (chosen idea's format)
- **Target audience** → from Step 0
- **"What's inside" bullets** → from Phase 1 (chosen idea's contents)
- **Core outcome** → from Phase 4 (the approved headline captures the transformation)
- **Source content** → the original content from Step 0

Follow the skill's process: confirm the build plan, write the content, deliver the file.

**Update the Launch Brief** when the asset is complete.

---

### Completion: Launch Package Summary

When all phases are complete (or whichever phases the user chose), present a summary:

> ## Your Lead Magnet Launch Package
>
> **Lead Magnet:** {name} ({format})
> **Audience:** {target audience}
>
> **What you've got:**
> - Phase 1: Idea selected from 10 options
> - Phase 2: Name — "{chosen name}"
> - Phase 3: Mockup image prompts (3 variations)
> - Phase 4: Landing page copy (headline, sub-headline, CTA)
> - Phase 5: Visual landing page mockup
> - Phase 6: 6-email onboarding sequence
> - Phase 7: Viral giveaway launch email
> - Phase 8: Lead magnet asset (ready to deliver)
>
> **Next steps:**
> 1. Generate your mockup image using the prompts from Phase 3
> 2. Build your landing page using the copy and mockup from Phases 4-5
> 3. Set up your email sequence in your ESP (Kit, Substack, ConvertKit, etc.)
> 4. Send the giveaway email to your list
> 5. Connect the lead magnet file to your delivery system
>
> Want me to export any of this as a document?

---

## Handling Edge Cases

**User wants to skip phases:** Let them. Ask which phase they want to start at and what decisions are already made (e.g., "I already have a name — it's The Hook Vault"). Fill in the Launch Brief with what they give you and pick up from there.

**User wants to redo a phase:** Go back. Re-run the relevant skill with new inputs or feedback. Update the Launch Brief.

**User provides feedback mid-phase:** The skills have their own iteration loops (especially Phases 2 and 4). Let those run. Don't rush past the skill's built-in checkpoints.

**User runs out of time:** Summarize where they are, show the Launch Brief with completed/pending items, and tell them they can pick up where they left off next session by sharing the brief.

---

## Quality Criteria

The complete workflow must:
- **Feel like one project, not 8 disconnected tasks** — the Launch Brief is the connective tissue
- **Never ask for info the user already provided** — auto-fill aggressively from the Launch Brief
- **Produce ready-to-use outputs** — every deliverable should be copy-paste ready
- **Respect the user's time** — move efficiently between phases, don't over-explain
- **Let the skills do their jobs** — this workflow orchestrates; the skills execute
