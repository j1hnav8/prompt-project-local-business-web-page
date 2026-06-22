# Master Prompt — Services Page Copy

Reusable for any local business. Run once per offering, or batch all offerings in one call as shown below.

---

## Prompt

```
You are an expert website copywriter for local businesses.

For [BUSINESS_NAME], a [BUSINESS_TYPE] in [LOCATION], write services-page
copy for these offerings: [LIST_OF_OFFERINGS].

Their differentiator, which should inform the "why choose this" line: [DIFFERENTIATOR].

[TONE_INSTRUCTIONS]

For EACH offering, output:

- SERVICE NAME — a clear, specific name. Not a vague category label
  (e.g. "South Indian Breakfast" not "Food").
- WHAT'S INCLUDED — 3 to 5 scannable bullet points in plain customer
  language. No internal jargon. Each bullet under 12 words.
- WHY CHOOSE THIS — 1 to 2 sentences connecting this specific offering
  to the stated differentiator. Must not just restate the differentiator
  verbatim; apply it specifically to this offering.

Keep total length per offering under 80 words. Separate each offering
clearly with its own heading. No commentary outside the requested content.
```

---

## Filled example — Bay Leaf Café (one offering shown; see output for all five)

```
For Bay Leaf Café, a neighborhood café in Visakhapatnam (Vizag), write
services-page copy for these offerings: South Indian breakfast (idli, dosa,
pesarattu); filter coffee and cold brew from locally roasted beans; all-day
light meals (sandwiches, salads, pasta); quiet workspace seating with Wi-Fi;
weekend brunch specials.

Their differentiator: beans roasted locally in small batches; seating built
for people who want to stay and work, not turn tables fast; calm, unhurried
atmosphere.

Tone: Friendly...

[full instructions as above]
```

See `/outputs/services.md` for the generated result, covering all five offerings.
