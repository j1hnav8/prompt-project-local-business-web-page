# 🚀 AI-Powered Local Business Copywriting Framework

Most local businesses—cafes, salons, clinics, coaching centers, and agencies—lose customers not because their service is bad, but because their website copy is unclear, the value proposition is weak, calls-to-action are confusing, or content feels generic and outdated. Hiring professional copywriters is expensive, and business owners often don’t know what to write.

This project demonstrates how **Prompt Engineering + AI website tools** create real business value. It features a structured, repeatable prompt system designed to generate high-quality, conversion-focused website copy for local businesses—the exact type of high-value work web agencies sell to clients.

---

## 🏬 Chosen Client: Bayleaf Cafe
*   **Business Selected:** Bayleaf Cafe
*   **Approach:** All assets have been designed as if this business is a real, paying client to ensure the work is realistic, portfolio-worthy, and completely sellable.

---

## 🧠 Prompt Logic & System Architecture

Instead of writing random, one-off content, this repository features a modular framework of repeatable prompts designed to produce conversion-focused copy. The architecture relies on cascading layers to guide the AI[cite: 1]:

1.  **Context Base (`client-brief.md`):** Establishes the foundational business data, client pain points, and specific unique selling propositions (USPs) for Bayleaf Cafe[cite: 1].
2.  **Persona Control (`prompts/tone_layer.md`):** Dictates the tone adaptation layer[cite: 1]. For this cafe, it enforces a **friendly** yet **confident and simple** language style, filtering out generic AI text in favor of business-specific vocabulary[cite: 1].
3.  **Component Generators:**
    *   `homepage_prompt.md`: Implements structural rules to generate a clear value-proposition headline, a target-benefit sub-headline, and a short intro section[cite: 1].
    *   `services_prompt.md`: Structured to generate service names, exact inclusions, and explicit "why choose us" differentiators[cite: 1].
    *   `cta_prompt.md`: Drives engagement using location-based urgency, trust-building copy, and clear booking prompts[cite: 1].

---

## 🛠️ Tools Used

### AI & Prompt Engineering Tools
*   **Google Gemini** (https://gemini.google.com)[cite: 1]
*   **ChatGPT** (https://chat.openai.com)[cite: 1]
*   **Claude** (https://claude.ai)[cite: 1]

### Production & Deployment Tools
*   **Lovable** (https://lovable.dev) — For converting the generated copy directly into a live, production-ready website application[cite: 1].
*   **Framer AI** (https://www.framer.com/ai) — For quick design execution and component layout[cite: 1].

---

## 📂 Repository Layout

This public repository contains the complete structured prompt system and the generated ready-to-publish outputs[cite: 1]:

```text
bayleaf-cafe-website-copy/
├── README.md                     # Project overview, tools, and prompt logic
├── client-brief.md               # Core client specifications for Bayleaf Cafe
├── prompts/                      # Structured, reusable prompt frameworks
│   ├── homepage_prompt.md        # Logic for Headline, Sub-headline, & Intro
│   ├── services_prompt.md        # Logic for benefit-driven service breakdowns
│   ├── tone_layer.md             # Rules for friendly, business-specific copy
│   └── cta_prompt.md             # Logic for urgency and location-based CTAs
└── outputs/                      # Final copy blocks ready for production deployment
    ├── homepage.md               # Generated landing page content
    ├── services.md               # Generated menu & service descriptions
    └── cta.md                    # Generated high-conversion action sections
<img width="1465" height="916" alt="Screenshot 2026-06-22 211638" src="https://github.com/user-attachments/assets/932147a6-8ec4-468f-ab31-a8bb07ac0723" />

