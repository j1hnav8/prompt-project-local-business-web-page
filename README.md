# AI Website Copy Generator — Bay Leaf Café

A prompt-engineering system that generates conversion-focused, publish-ready website copy for local businesses. Built and demonstrated using **Bay Leaf Café**, an independent neighborhood café in Visakhapatnam (Vizag), Andhra Pradesh, as the real client.

This repo contains the reusable prompt system (`/prompts`) and the actual generated copy for Bay Leaf Café (`/outputs`).

---

## Business Chosen

**Bay Leaf Café**, Visakhapatnam — a real, independently-run café offering South Indian breakfast, locally roasted filter coffee, all-day light meals, and quiet work-friendly seating. Chosen because it currently has no real website (only a Google Business listing and Instagram), making it a realistic candidate for this exact type of work.

Full client details are in [`client-brief.md`](./client-brief.md).

---

## Tool Used

**Claude** (claude.ai) — used for all prompt runs in this repo. The prompts in `/prompts` are model-agnostic and were also spot-checked in ChatGPT to confirm portability.

---

## Prompt Logic

The system is built as **one reusable framework**, not one-off copy for one business. It has four parts:

1. **`tone_layer.md`** — a swappable tone block (Friendly / Professional / Confident-Simple). This gets pasted into every other prompt's `[TONE_INSTRUCTIONS]` placeholder. Changing only this block is enough to make the same three prompts sound correct for a salon, a clinic, or a coaching center instead of a café.

2. **`homepage_prompt.md`** — generates a Headline, Sub-headline, and Intro. The prompt forces specificity by banning generic words ("quality", "affordable", "best") and requiring at least one real detail from the client brief, so the output can't collapse into stock marketing language.

3. **`services_prompt.md`** — generates Service Name / What's Included / Why Choose This for every offering in one pass. The "Why Choose This" instruction explicitly requires connecting back to the business's stated differentiator *for that specific offering*, not just repeating the differentiator as boilerplate.

4. **`cta_prompt.md`** — generates three CTA types (booking, trust, urgency). The trust-building CTA is the most important piece most local-business sites skip entirely: it's instructed to directly address a hesitation a *first-time* customer would have, rather than just listing more features.

**Why this structure works as a system, not just a prompt:** every placeholder (`[BUSINESS_NAME]`, `[DIFFERENTIATOR]`, `[LOCAL_DETAIL]`, etc.) maps directly to a row in `client-brief.md`. To generate copy for a completely different business — a salon, a clinic, a coaching center — nothing in the prompt structure changes. Only the brief and the tone block change.

---

## Before / After: Why the AI Output Is Better Than Generic Placeholder Text

| Generic placeholder copy | What the prompt system produced |
|---|---|
| "Welcome to Bay Leaf Café — quality food, great service, affordable prices." | "Slow mornings and good coffee, right in your neighborhood." — names the actual feeling of the place instead of three meaningless adjectives. |
| "We offer the best coffee in town." | "Beans roasted in-house, in small batches, every week... roasted close to when you drink them, which is the whole point." — a specific, checkable claim instead of an unverifiable superlative. |
| "Contact us to book a table." | "Book your weekend brunch table before 11 AM." — names the exact action and the exact reason to act now, both pulled from the real brunch-demand detail in the brief. |

---

## Repository Structure

```
bayleaf-cafe-website-copy/
├── README.md
├── client-brief.md
├── prompts/
│   ├── homepage_prompt.md
│   ├── services_prompt.md
│   ├── cta_prompt.md
│   └── tone_layer.md
└── outputs/
    ├── homepage.md
    ├── services.md
    └── cta.md
```

---

## Reusing This System for a Different Business

1. Fill out a new `client-brief.md` for the new business.
2. Pick the matching tone block from `tone_layer.md`.
3. Run `homepage_prompt.md`, `services_prompt.md`, and `cta_prompt.md` with the new brief's details substituted into the placeholders.
4. Save results into a new `/outputs` folder.

No prompt structure needs to change — only the inputs.
