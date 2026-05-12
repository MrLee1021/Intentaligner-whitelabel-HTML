# IntentAligner

**AEO Content Structuring & Schema Markup Tool**  
Built by [ELPRICE LLC](https://elpricellc.com) · Providence, RI

---

## What It Is

IntentAligner is a browser-based Answer Engine Optimization (AEO) tool that helps content creators structure their writing so it gets cited and surfaced by AI answer engines — Google AI Overviews, Perplexity, ChatGPT, Bing Copilot, and similar platforms.

Most AEO tools are monitoring tools. They tell you whether your content is being cited. IntentAligner works upstream — it diagnoses *why* a section isn't extractable and restructures it before you publish.

The core argument: answer engines don't look for keyword density. They look for content shaped to match the *type* of need behind a query. A workflow question needs numbered steps. A definition query needs a clean declarative block. A comparison query needs a table. IntentAligner detects which intent each section serves, then applies the right structure automatically.

---

## How It Works

1. **Paste content** — article, landing page, documentation, or any long-form copy
2. **Analyze** — Claude classifies each section by user intent and scores the piece 0–100 on extractability
3. **Review** — each section card shows the detected intent, a structural diagnosis, and a specific recommendation
4. **Apply** — one click restructures a section into the correct format (numbered steps, comparison table, definition block, FAQ pairs, etc.)
5. **Generate schema** — JSON-LD markup is generated per section, matched to intent type, and exported as a paste-ready `<script>` tag
6. **Export** — optimized content in Markdown or HTML; schema as individual blocks or a bundled `.json` file

---

## Intent Types

| Intent | Optimal Structure | Schema Type |
|---|---|---|
| `workflow` | Numbered steps with action verbs | HowTo |
| `comparison` | Markdown table with clear column headers | ItemList |
| `definition` | Declarative opening sentence + clarifying bullets | DefinedTerm / Article |
| `decision` | Decision matrix or pros/cons table | FAQPage |
| `informational` | Structured paragraphs with clear topic sentences | Article |
| `edgecase` | Q: / A: FAQ pairs | FAQPage |

---

## Files in This Project

| File | Description |
|---|---|
| `intentaligner-whitelabel.html` | Full application — open locally in any browser. Includes the complete White-Label Settings panel for agency delivery. |
| `intentaligner-launch-strategy.html` | Interactive marketing launch strategy document — 8-section go-to-market plan with pricing, channel strategy, messaging framework, 10-week calendar, KPIs, and risk register. |
| `README.md` | This file. |

---

## Setup

IntentAligner requires no installation, no server, and no account.

1. Download `intentaligner-whitelabel.html`
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge)
3. Enter your [Anthropic API key](https://console.anthropic.com/settings/keys) in the top-right field
4. Click **Sample** to load a demo article, or paste your own content
5. Click **Analyze content →**

API calls go directly from your browser to Anthropic. Your key stays on your machine.

---

## White-Label Delivery

IntentAligner is designed to be reskinned and delivered under a client or agency brand in under an hour.

Click **⚙ White-Label** in the header to access the settings panel:

- **Branding** — tool name, tagline, logo URL, support link, color pickers (primary, background, surface), watermark text, page `<title>`
- **Defaults** — pre-filled instructions bar, default output format, optional baked-in API key, custom sample content
- **Feature visibility** — toggle schema tab, score card, instructions bar, sample button, watermark, the settings panel itself, and the API key field on or off
- **Export** — click *Download white-label .html* to generate a standalone file with all settings baked in via a localStorage injection

The exported file opens directly in a client's browser with your branding from first load. No server, no configuration required on the client side.

---

## Pricing (Live Tiers)

| Tier | Price | Audience |
|---|---|---|
| Solo | $29 / mo | Individual creators, bloggers |
| Pro | $79 / mo | Content marketers, SEO professionals |
| Agency White-Label | $249 / mo | Agencies delivering AEO services under their own brand |

---

## Technical Notes

- **Model:** `claude-sonnet-4-20250514`
- **API calls per full analysis:** 1 (analysis + scoring). Additional calls per restructure (1 each) and per schema generation (1 each).
- **Estimated cost per full session:** ~$0.02–$0.08 depending on content length and number of sections restructured
- **No dependencies:** zero npm, zero frameworks, zero build step — single `.html` file
- **Schema output:** valid JSON-LD conforming to schema.org HowTo, FAQPage, ItemList, Article, and DefinedTerm types

---

## Competitive Position

IntentAligner occupies a gap between content optimization platforms (Frase, Surfer SEO) and AEO monitoring tools (Profound, Meltwater). It is the only tool in the category with intent classification driving structural recommendations, per-section schema export matched to intent type, and a white-label delivery layer.

It does not do post-publish citation monitoring. For that, pair it with Profound, Otterly, or manual queries across ChatGPT, Perplexity, and Google AI Overviews after publishing.

---

## Built By

**ELPRICE LLC**  
Video-first creative production company operating at the intersection of commercial photography, AI video generation, and productized workflow systems.  
[elpricellc.com](https://elpricellc.com)

---

*IntentAligner is part of the ELPRICE LLC product suite alongside Blog2Script, CANDID, DEPTH, and ProfileBrew.*
