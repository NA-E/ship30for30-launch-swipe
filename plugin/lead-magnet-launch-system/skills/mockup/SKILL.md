---
name: mockup
description: >
  Create a visual landing page mockup as a React artifact using approved copy and visual direction — so you can see how your lead magnet landing page will look before building it in your platform. Takes headline, sub-headline, CTA, and "what's inside" bullets and renders them into a clean, review-ready page layout. Trigger on "mockup my landing page", "show me the page", "landing page preview", "visual mockup", "page mockup", "see the layout", or any request to preview how landing page copy looks on an actual page.
user-invocable: true
---

# Landing Page Mockup

Create a visual landing page mockup as a React artifact — so you can see how your copy looks on a real page before building it in your platform (Substack, Carrd, ConvertKit, WordPress, etc.).

---

## Why This Works

Seeing copy in context changes everything. A headline that looks great in a Google Doc can feel weak on a page. A CTA that reads well might get lost in the layout. This mockup lets you catch hierarchy issues, copy length problems, and visual flow before you commit to building the real thing.

---

## How to Use This Skill

When triggered, ask the user for:

> To build your landing page mockup, I need:
>
> 1. **Headline** — Your main headline
> 2. **Sub-headline** — The supporting copy below the headline
> 3. **CTA button text** — What the button says
> 4. **Lead magnet name** — The name of the lead magnet
> 5. **"What's inside" bullets** — 3-6 key things people get
> 6. **Visual direction** (optional) — Clean Product Shot, Lifestyle Context, or Device Mockup
> 7. **Brand colors** (optional) — Any specific colors to use

If running as part of the Launch System, all of these should already be available from previous phases — auto-fill from the Launch Brief.

---

## What to Build

Create a React artifact (.jsx) that renders a single-page landing page mockup with the following sections:

### Above the Fold
- Headline (large, prominent)
- Sub-headline (smaller, below headline)
- CTA button
- A placeholder box representing where the mockup image would go, labeled with the visual direction chosen (e.g., "[Device Mockup Image — generate with your image prompts]")

### Below the Fold (optional but recommended)
- "What's inside" section with the lead magnet's key contents as bullet points
- Social proof placeholder (if the user mentioned credibility/proof)
- Secondary CTA

---

## Design Rules

1. **Default palette** (use unless the user specified different brand colors):
   - Orange accent: `#FF6719`
   - Dark text: `#2B2823`
   - White background: `#FFFFFF`
   - Warm gray secondary text: `#78716C`
   - Light warm background: `#FAFAF9`
   - Border: `#E7E5E4`
   - Pill-shaped buttons (border-radius: 980px)

2. **Typography:**
   - Use a serif for headlines (e.g., Georgia) to match an editorial feel
   - Use a clean sans-serif for body and UI elements (e.g., system sans-serif)
   - If the user has brand fonts, use those instead

3. **Layout:**
   - Max-width ~640px, centered — matches typical landing page / Substack content width
   - Generous padding and whitespace
   - Mobile-friendly (use clamp() for responsive font sizes)

4. **Image placeholder:**
   - Don't try to generate an actual image
   - Use a styled placeholder box with a label describing what goes there
   - Match the dimensions to the visual direction (e.g., device mockup is wider, product shot is more square)

5. **Keep it simple:**
   - This is a mockup for copy review, not a production build
   - No animations needed
   - Focus on hierarchy, spacing, and readability
   - The user should be able to look at this and say "yes, that's what I want" or "move the CTA up"

---

## Presenting the Mockup

After creating the artifact, present it and ask:

> Here's a visual mockup of your landing page using the copy we've got. This is for review — you'll build the real page in your platform.
>
> A few things to look at:
> - Does the headline hit hard enough at this size?
> - Is the sub-headline pulling its weight or could it be tighter?
> - Does the "What's inside" section make you want to opt in?
>
> What would you change?

---

## Iteration

If the user wants changes:
- **Copy changes** → update the artifact text and the Launch Brief
- **Layout changes** → adjust the artifact structure (move CTA, reorder sections)
- **Style changes** → adjust colors, fonts, spacing

When approved, update the Launch Brief and move to the next phase.

---

## Quality Criteria

The mockup must:
- **Look professional** — Clean, well-spaced, not cluttered
- **Put copy first** — The whole point is to review copy in context
- **Be honest** — Don't oversell with flashy design; show what the real page will feel like
- **Be easy to iterate** — Quick changes, not a rebuild every time
- **Work as a React artifact** — Renders cleanly in the artifact viewer
