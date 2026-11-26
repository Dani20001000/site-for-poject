# Brief — Visual Rebuild (React + Tailwind)

## Context
There's an existing multi-page HTML+CSS site (JamStack, minimalist) built by a free AI tool. Content, copy, and functionality are already in place — the client only wants the visual layer rebuilt. Read the provided source files first.

The current result reads like an internal grant report, not a commercial service: one flat blue background, the same workflow block repeated three times, a cat mascot staring from every screen, no real photography. We're rebuilding the visuals in **React + Tailwind**.

## Scope — read carefully
- Deliver **a small set of reusable React components** + **ONE showcase page** that assembles them into a single scrollable flow. Nothing else.
- This is a **prototype for our in-house designer**. Your job is structure, layout, rhythm, component anatomy, and animation behavior. Their job is final art direction, imagery, texture, polish. So build **deliberate, clearly-marked slots/placeholders** where the designer will drop photos and refine — do NOT try to be the final designer yourself.
- Frontend only. No backend code. Simulated submissions with visible error handling.
- Russian copy stays Russian. All your reasoning, comments, and placeholder labels in English.

## What "good" looks like
A previous attempt with this same brief produced the same AI-slop in different colors — cards, tables, even corners, safe grid. Don't repeat that. The client team must look at the result and go **"oh —"**.

> **Rule:** think what a tired customer with a broken laptop needs — they need to be **IMPRESSED**. We do magic on the visuals, but we're **lazy and skillful**: fewer, bolder, more effective moves. Air, life, surprise — not more blocks.

- Palette: **white + that blue (the project's main color)** as the foundation. **Copper** only as an accent. Breathing room comes from white — this should feel like a modern SaaS landing page, not a report. Not "warm amber / ink navy" moodboard clichés.
- No neon gradients, no glassmorphism, no Lucide icon dump where a real diagram belongs, no boilerplate hero patterns.
- Animations are welcome — ideally scroll-tied (reverse on scroll-back). Don't overdo it.
- The cat: it's been pasted everywhere staring at the camera. Demote it to a subtle accent at most, or drop it. The first screen should be more abstract than it is now.

## Audience (in priority order)
1. **Customers** — the severe ones. The whole sales flow is for them. They should want to book immediately.
2. **The grant commission** — student team, grant stage. They need budget/estimate information, but it belongs in an "About / For the commission" area, **not** in the main sales flow.
3. **Students** — barely matters. Glance-level only.

## Content constraints
- Do **not** rewrite copy or restructure the site's information architecture beyond what layout demands. Main goal is visual.
- No office address, no real contact form. Skip contact info if it can be skipped.
- No photos exist yet. **Do not generate images.** Type short English placeholder text inside the slot describing what should go there (e.g. "PHOTO: workspace close-up", "PHOTO: process detail").
- The 4.6M RUB budget / equipment line items: **remove from the main flow**, fold into the commission-facing section.
- Collapse the three near-identical "how to order" blocks into one strong moment.

## Deliverable
Clean, readable code the designer can edit. **Plan first (short), then build.**