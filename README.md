# GEO & AEO 2026: How AI Search Engines Recommend Businesses

Data-driven research on Generative Engine Optimization (GEO) and AI Engine Optimization (AEO), based on 50,000+ AI responses across ChatGPT, Google AI, Perplexity, Claude, and Grok. Published by [Reachd.ai](https://reachd.ai), an AI visibility platform that helps businesses get recommended by ChatGPT, Google AI, and Perplexity.

Most GEO advice online builds on intuitions borrowed from traditional SEO: add FAQ schema, optimize for featured snippets, claim your Google Business Profile. Reasonable guesses, but until someone checks the actual data, that's all they are.

We spent several months monitoring how five major AI assistants respond to real customer questions across 15+ industries ("best running shoes for flat feet", "cheapest car insurance for new drivers", "good Italian restaurants in Manhattan", "best CRM for a small business"). The dataset includes 350,000+ citations, covering response content, cited sources, and the actual text AI extracted from those sources.

## Five findings that contradict mainstream GEO advice

> ChatGPT and Claude do not cite a single YouTube URL in their responses. Of the three providers that do cite YouTube, only Google AI ever uses a video to support a business recommendation.

> Google Maps and Google Business Profile URLs do not appear as cited sources in any AI response we analyzed. Not once across the entire dataset.

> ChatGPT and Claude show essentially zero correlation in ranking positions. Being #1 in one tells you almost nothing about the other.

> Across the highest-cited business websites we crawled, including Coca-Cola's FAQ pages, none of them use schema markup of any kind.

> AI rankings stay the same in roughly 88% of repeated checks. The popular assumption that "AI gives different answers every time" does not hold up in the data.

Each finding is detailed below with the data and methodology behind it.

## Key Findings

### 1. [ChatGPT, Google AI, and Perplexity recommend different businesses](findings/providers-disagree.md)

Position correlation between providers is weak to nonexistent. The strongest pair in the dataset (Google AI vs Grok) only reaches r=0.363. Most pairs are below r=0.3, and some (like ChatGPT vs Claude) show near-zero correlation.

The providers also cite different sources. ChatGPT shares only 18-23% of its top cited domains with other providers. Google AI and Perplexity have the most overlap at 49%, and even that means half the sources are different.

> **Against conventional wisdom:** In traditional SEO, there's one algorithm. In AI search, there are five largely independent systems with weak correlation between their rankings. A business dominating ChatGPT may be invisible in Google AI.

### 2. [Schema markup does not affect AI search rankings](findings/schema-not-required.md)

We crawled the most-cited business websites in the dataset and checked for structured data. Most of them had no schema.org markup at all: no JSON-LD, no microdata, no FAQ schema. These include sites across different industries, from money transfer to legal services to home design.

Collectively, these sites receive thousands of contributing citations from AI despite having zero structured data.

> **This contradicts standard GEO advice.** "Add schema markup" appears in virtually every GEO checklist. In this dataset, the top-performing sites across every category succeed through content alone.

### 3. [FAQ content gets cited by ChatGPT. FAQ schema is not required.](case-studies/coca-cola-faq.md)

Coca-Cola maintains FAQ pages at URLs like `/about-us/faq/sustainability`. These pages have no FAQ schema markup. They are plain HTML with questions and answers in regular text.

AI actively cites these pages. When a user asks "Do any big soda companies actually care about the environment?", ChatGPT and Google AI pull specific facts from Coca-Cola's FAQ page and paraphrase them:

- **Page says:** "99% of our packaging is recyclable globally"
- **AI cites:** "In 2024, 99% of Coca-Cola's packaging was recyclable globally, and 28% of its packaging used recycled material"

AI reads text, understands it, and rephrases it in its own answer. The Q&A format of the content helps AI match questions to answers. The absence of schema markup makes no difference.

### 4. [What sources does AI actually cite when recommending a business](findings/what-gets-cited.md)

> **Your own website is the #1 source.** 61% of all contributing citations come from the business's own website. Third-party platforms account for the remaining 39%.

When AI quotes content from a page, it consistently picks specific, verifiable facts: prices and fees stated as concrete numbers, percentages and statistics, dates and timelines, and detailed service descriptions. Brand stories, mission statements, and marketing language without supporting facts rarely appear in citations.

### 5. [How to rank higher in AI search results](findings/source-resilience.md)

"Source resilience" measures how many unique, independent domains mention a business in AI responses. The relationship with position is consistent:

| Position | Avg source resilience |
|----------|-----------------------|
| #1 | 1.55 |
| #2 | 1.21 |
| #3 | 1.05 |
| #5 | 0.80 |

In simple terms: businesses mentioned on 2+ independent websites tend to get recommended by AI. Businesses with zero external mentions are almost never recommended.

### 6. [Are AI search rankings consistent or random?](findings/position-stability.md)

One of the most common objections to GEO is "ChatGPT gives a different answer every time, so why bother optimizing?" Consecutive runs of the same prompts tell a different story. 87.7% of the time, the found/not-found status stays the same. Among cases where the business appeared both times, 80.1% kept the exact same position.

> **The data tells a different story.** AI rankings look random on the surface because the phrasing varies between queries. But the underlying recommendations are driven by sources, and sources are stable. The positions are earned.

### 7. [What content strategy works for AI search optimization](case-studies/content-that-works.md)

One of the best examples from the dataset is a business that created dedicated pages for specific customer concerns:
- `/italian-cabinets-miami-humidity-climate` (150+ citations) answers "will Italian cabinets handle Florida humidity?"
- `/custom-italian-cabinets-non-standard-layouts` (90+ citations) answers "what if my kitchen has an awkward shape?"
- `/how-long-italian-cabinets-miami/` (65+ citations) answers "how long is the wait?"

These topic-specific pages collectively drive more contributing citations than the homepage. A money transfer company takes a similar approach with comparison posts (`/blog/revolut-vs-wise`, `/blog/quickest-international-money-transfer`) and reaches 80%+ AI visibility across all providers.

### 8. [Does YouTube help with AI visibility?](findings/youtube-invisible.md)

ChatGPT and Claude did not cite a single YouTube URL across the dataset. Google AI, Grok, and Perplexity do cite YouTube, but rarely (between 0.5% and 2.2% of their citations). Among those YouTube citations, only Google AI ever uses a video to support an actual business recommendation, at a rate of around 2% of its YouTube citations.

> YouTube remains worth producing as a long-term investment in AI-search visibility, mainly through its influence on how AI models are trained (outside the scope of this dataset).

### 9. [Does Yelp, Instagram, or Google Business Profile help AI visibility?](findings/platform-effects.md)

When AI recommends a business, it pulls supporting information from specific platforms. We looked at which platforms appear in responses where the business actually gets recommended:

| Platform | Business gets recommended |
|----------|--------------------------|
| Yelp | 67.8% of the time |
| Instagram | 64.9% |
| Facebook | 55.3% |
| LinkedIn | 32.1% |
| Reddit | 26.6% |
| *(baseline, no specific platform)* | *22.8%* |

Some platforms that seem like they should matter, don't:

- **Instagram**: AI cites business profile pages (`instagram.com/businessname`) and specific reels and posts as sources when recommending a business.
- **Facebook**: AI cites business pages (`facebook.com/businessname`) and specific posts with facts. AI also picks up third-party posts *about* the business, not just the business's own page.
- **YouTube**: ChatGPT and Claude do not cite YouTube at all. Google AI, Grok, and Perplexity cite YouTube rarely, and almost never as supporting evidence for a business recommendation. See the [dedicated finding](findings/youtube-invisible.md) for the per-provider breakdown.
- **Google Maps / Business Profile**: not a single Google Maps URL appeared in AI citations across the entire dataset. GBP may still matter indirectly (through AI training data), but AI search engines do not cite it as a web source.

> **The platforms most GEO guides focus on are not the ones AI relies on.** Google Business Profile and YouTube get the most attention in mainstream advice. The data suggests Yelp, Instagram, and Facebook are far more associated with AI recommendations.

## SEO vs GEO: Key Differences

| | SEO | GEO (our data)                            |
|---|------|-------------------------------------------|
| Algorithms | 1 (Google) | 5 loosely correlated engines              |
| Schema markup | Helps ranking signals | Not required for citation                 |
| Google Business Profile | Critical for local | Not cited explicitly as a source          |
| What content works | Keyword-optimized long-form | Specific facts that help customers decide |
| Result format | Link to your site | Recommendation to buy or visit            |
| Stability | Fluctuates with updates | 80%+ position stability                   |

## Methodology

Data collected using [Reachd.ai](https://reachd.ai), an AI visibility monitoring platform. The dataset covers **50,000+** AI responses, **350,000+** extracted citations across 5 providers (ChatGPT, Google AI, Perplexity, Claude, Grok), and **15+ business categories** with geographic focus on the US and Europe.

"Contributing citation" means a source that the AI cited while recommending the specific business being tracked. Only ~6% of all citations qualify as contributing. The rest reference competitors, general information, or unrelated sources.

We report correlations and observations, not causal claims. When we say "businesses with Yelp citations have higher found rates," the causation could run in either direction. For detailed methodology and limitations, see [methodology.md](methodology.md).

## About Reachd

[Reachd.ai](https://reachd.ai) is an AI visibility platform that tracks how ChatGPT, Google AI, Perplexity, Claude, and Grok see and recommend businesses. The platform monitors AI ranking positions, traces which sources AI cites, and identifies what to fix to get more customers from AI search.

To check how AI sees a specific business: [reachd.ai](https://reachd.ai)

For inquiries or questions about this research: [hello@reachd.ai](mailto:hello@reachd.ai)

## License

[CC BY 4.0](LICENSE). Free to share and adapt with attribution.