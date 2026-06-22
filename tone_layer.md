# Tone Adaptation Layer

This is a reusable instruction block. It does not run on its own — it gets pasted into the `[TONE_INSTRUCTIONS]` placeholder inside the Homepage, Services, and CTA prompts. Swapping this block is how the same three prompts produce correctly-toned copy for a completely different business type.

---

## Friendly (use for: salon, café, casual restaurant)
```
Tone: Friendly. Write like a warm, conversational human talking to a regular customer.
Use contractions ("you'll", "it's"). Use second person ("you"). Light personality and
the occasional small joke are welcome, but never at the cost of clarity. Avoid corporate
words like "leverage", "solutions", "experience the difference".
```

## Professional (use for: clinic, dental office, agency)
```
Tone: Professional. Write with calm precision. Short, declarative sentences. No slang,
no exclamation marks, no forced enthusiasm. Prioritize credibility and clarity over
personality. Every claim should sound like it could be said in person by a competent
specialist, not a marketer.
```

## Confident-Simple (use for: coaching institute, freelancer, consultant)
```
Tone: Confident but simple. Plain words only — no jargon, no buzzwords. Short sentences.
State outcomes directly ("You'll improve your score" not "Unlock your potential").
Confidence comes from specificity, not adjectives.
```

---

### How to use this layer
1. Identify the business type from the client brief.
2. Copy the matching tone block above.
3. Paste it wherever `[TONE_INSTRUCTIONS]` appears in `homepage_prompt.md`, `services_prompt.md`, and `cta_prompt.md`.
4. Run all three prompts with the same tone block for consistency across the full copy set.

**For Bay Leaf Café:** Friendly tone block is used throughout this repo's `/outputs`.
