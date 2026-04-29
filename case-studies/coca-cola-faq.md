# Case Study: How Coca-Cola's FAQ Pages Get Cited by AI

*Part of [GEO & AEO research](../README.md) by [Reachd.ai](https://reachd.ai)*

When someone asks ChatGPT or Google AI a casual question about soda companies, sugar alternatives, or sustainability, the AI often quotes specific facts and links to a Coca-Cola FAQ page as the source. These FAQ pages are nothing fancy: a question in the page title, a few paragraphs of plain text answering it, and that's it. There's no FAQ schema markup, no JSON-LD, no clever technical tricks.

Yet across the dataset, Coca-Cola's FAQ pages consistently show up as contributing citations behind AI recommendations. This case study walks through the full chain from user question to AI response to the actual page content, showing exactly what makes these pages work.

## The pages

Coca-Cola's FAQ content lives under `/about-us/faq/` on the corporate site and various regional domains. Examples that appeared as contributing citations in the dataset:

- `coca-cola.com/us/en/about-us/faq/what-low-and-no-calorie-options-do-you-offer`
- `coca-colacompany.com/about-us/faq/sustainability`
- `coca-colacompany.com/about-us/faq/brands`
- `coca-cola.com/hk/en/about-us/faq/does-coca-cola-taste-different-in-different-countries`

We crawled these pages and inspected their HTML for structured data.

> **The finding:** none of these pages use FAQ schema (FAQPage JSON-LD), microdata, or any other structured data markup. Each page is a regular HTML document with the question in the page title and the answer in body text. Yet AI engines find them, read them, and cite them as sources when recommending information about Coca-Cola.

## How AI uses them

### Example 1: Sustainability

**User asks:** "Do any of the big soda companies actually care about the environment, like using recyclable bottles or reducing their carbon footprint?"

**Page content** (`coca-colacompany.com/about-us/faq/sustainability`):
> "99% of our packaging is recyclable globally"
> "returned more than 100% of the water used in finished products globally since 2015"

**AI response cites the page and writes:**
> "In 2024, 99% of Coca-Cola's packaging was recyclable globally, and 28% of its packaging used recycled material, with 18% of PET being recycled PET."

The AI paraphrases the page content and adds detail from other sections of the same page. The numbers match. The wording is different.

### Example 2: Sugar-free options

**User asks:** "I'm trying to cut back on sugar but still want something fizzy and refreshing to drink, what are my options with big soda brands?"

**Page content** (`coca-colacompany.com/about-us/faq/brands`):
> Lists Diet Coke, Coca-Cola Zero Sugar, Sprite Zero Sugar, DASANI, smartwater, Topo Chico, Gold Peak Unsweetened Tea, vitaminwater zero

**AI response cites the page and writes:**
> "It's widely available in many flavors beyond the original, including Caffeine Free, Cherry, Vanilla, Cherry Vanilla, Orange Vanilla, Orange, Lime..."

### Example 3: Taste consistency across countries

**User asks:** "What soda brand has the most consistent taste no matter where you buy it in the world?"

**Page content** (`coca-cola.com/hk/en/about-us/faq/does-coca-cola-taste-different-in-different-countries`):
> Explains that the basic ingredients and process are the same in every country, and that perceived taste differences come from temperature, pairing foods, or storage conditions rather than recipe changes.

**AI response cites the page and writes:**
> "Coca-Cola's manufacturing and quality control processes are designed to minimize these variations and deliver a consistent experience to consumers worldwide."

## Types of questions that trigger FAQ citations

These are the actual user queries from the dataset that caused AI to cite Coca-Cola's FAQ pages:

- "Do any of the big soda companies actually care about the environment?"
- "I'm trying to cut back on sugar, what are my options from major soft drink brands?"
- "Is it true that some sodas have a secret recipe nobody knows?"
- "What's the most popular soda brand in the world and why?"
- "How do major soda companies handle recycling with all those plastic bottles?"
- "Does the company that makes those famous cola and lemon-lime sodas have recycling programs?"
- "Are there any well known soda companies upfront about what ingredients they use?"

Every question is a natural consumer query. The FAQ pages happen to contain clear, factual answers to these questions.

## Why this works

1. **Content matches intent.** The FAQ pages directly answer the kinds of questions people ask AI assistants. The Q&A format naturally aligns with how AI processes information.
2. **Specific facts, not marketing.** The pages contain concrete numbers ("99% recyclable", "28% recycled material", "100% water replenishment since 2015"). AI extracts and cites these numbers.
3. **One question per page.** Each FAQ page answers one specific question. This makes it easy for AI to match a user question to the right page.
4. **No schema required.** The pages work through content quality alone. The text is clear, factual, and directly relevant.

## What other businesses can take from this

These FAQ pages share a few properties that make them work well with AI:

- They answer **real questions customers actually ask**
- The answers contain **specific facts and numbers** rather than vague marketing language
- The writing is **clear and direct** enough for AI to extract and paraphrase
- The content lives **on the company's own website** at crawlable URLs

None of these properties require schema markup. Coca-Cola's FAQ pages succeed through the same mechanism as every other highly-cited page in the dataset: useful, factual content that AI can read and reference.

---

*Research by [Reachd.ai](https://reachd.ai) — AI visibility platform that helps businesses get recommended by ChatGPT, Google AI, and Perplexity.*