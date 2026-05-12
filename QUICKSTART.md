# IntentAligner — Quick Start Guide

Get started with IntentAligner in 5 minutes.

---

## Step 1: Download the Tool

Download `intentaligner.html` from the repository:
- **Option A (Easiest):** Click [here](https://github.com/MrLee1021/Intentaligner-whitelabel-HTML/raw/main/intentaligner.html) to download
- **Option B (GitHub):** Go to repo → `intentaligner.html` → Download

---

## Step 2: Open in Browser

1. Open the downloaded `intentaligner.html` file in your browser (Chrome, Firefox, Safari, or Edge)
2. The tool will load immediately — no installation needed

---

## Step 3: Add Your API Key

1. **Get an API key** from [Anthropic Console](https://console.anthropic.com/settings/keys)
   - Create a free account
   - Generate an API key
   - Copy it

2. **Paste into IntentAligner**
   - Paste your API key in the **top-right field** (looks like: `sk-ant-...`)
   - Your key stays on your machine — never sent to our servers

---

## Step 4: Analyze Content

### Option A: Load Sample
- Click **Sample** to load a demo article
- See how IntentAligner works with real content

### Option B: Paste Your Own
1. Click in the **Content Input** area (left panel)
2. Paste your article, landing page, documentation, or any content
3. Click **Analyze content →**

---

## Step 5: Review Results

IntentAligner will show you:

- **Extractability Score** (0–100) — how well your content will extract for AI
- **Section Cards** — each paragraph/section labeled with:
  - **Intent** (workflow, comparison, definition, decision, informational, edge-case)
  - **Issue** — why this section might not extract well
  - **Recommendation** — what structure would work better

---

## Step 6: Restructure Content

For any section card:

1. **Click "Apply restructure"** — AI will rewrite it in the optimal format
2. See the restructured content appear on the **right panel** (Optimized Output)
3. **Copy markdown** — grab the formatted version
4. **Copy HTML** — or get an HTML-formatted version

---

## Step 7: Generate & Export Schema

1. **Click "Generate schema"** on any section card
2. See the JSON-LD markup appear in the **Schema Markup** tab
3. **Copy schema** — grab the `<script>` tag
4. **Download .json** — or export all schema as a bundled file

Paste this into your HTML `<head>` tag for AI answer engines to recognize your content.

---

## Tips & Tricks

### Custom Instructions
Use the **Instructions** bar to guide the AI:
- "B2B SaaS audience, formal tone"
- "Focus on numbered steps"
- "UK English, avoid jargon"

IntentAligner will apply these preferences to its recommendations.

### White-Label Customization
Click **⚙ White-Label** in the header to:
- Change tool name and branding
- Customize colors
- Add your logo
- Toggle features on/off
- Export a branded version for your clients

### Intent Types Explained

| Intent | Example | Best Structure |
|---|---|---|
| **workflow** | "How to set up X" | Numbered steps (HowTo schema) |
| **comparison** | "X vs Y" | Table or bullet comparison |
| **definition** | "What is X?" | Opening sentence + clarifying bullets |
| **decision** | "Should I use X?" | Pros/cons table or decision matrix |
| **informational** | "Why X matters" | Structured paragraphs with topic sentences |
| **edge-case** | "When does X break?" | Q&A / FAQ pairs |

### Cost Management
- Each analysis costs ~$0.02–$0.08
- You pay Anthropic directly
- Set spending limits in your Anthropic account
- You control the API key — disable it anytime

---

## Frequently Asked Questions

**Q: Is my content safe?**  
A: Yes. Your API key and content stay on your machine. API calls go directly to Anthropic. We never store or see your data.

**Q: Do I need an account?**  
A: No account needed. Just download, open, and add your API key.

**Q: Can I use it offline?**  
A: You can download and open it offline, but you'll need internet to call Claude's API.

**Q: How do I get more API credits?**  
A: Visit [Anthropic Console](https://console.anthropic.com) and add a payment method. You set the spending limits.

**Q: Can I customize it for my agency?**  
A: Yes. Click **⚙ White-Label** to rebrand and export a standalone file for your clients.

**Q: Which browsers work?**  
A: Chrome, Firefox, Safari, Edge — any modern browser (ES6 support required).

---

## Next Steps

1. **Try the sample** — Click Sample to see it in action
2. **Test with your content** — Paste a real article and analyze
3. **Export and compare** — See how the restructured version performs
4. **Monitor results** — Pair with [Profound](https://profoundlabs.com), [Otterly](https://www.otterly.ai), or manual searches to track citations

---

## Support

- **GitHub Issues:** [Report a bug](https://github.com/MrLee1021/Intentaligner-whitelabel-HTML/issues)
- **Documentation:** Check [README.md](README.md)
- **ELPRICE LLC:** [elpricellc.com](https://elpricellc.com)

Happy optimizing! 🚀
