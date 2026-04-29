# Each AI Lives in Its Own World

*Part of [GEO & AEO research](../README.md) by [Reachd.ai](https://reachd.ai)*

A common assumption in GEO and AEO is that optimizing for one AI assistant will carry over to others. The data paints a very different picture.

## Position correlation is near zero

We compared the ranking position of the same business for the same prompt across different providers. The correlation coefficients:

| Provider pair | Correlation | Sample pairs |
|--------------|-------------|-------------|
| Google AI vs Grok | 0.363 | 1,400+ |
| Grok vs Perplexity | 0.290 | 2,200+ |
| ChatGPT vs Google AI | 0.285 | 1,200+ |
| Google AI vs Perplexity | 0.278 | 1,400+ |
| ChatGPT vs Grok | 0.217 | 2,000+ |
| ChatGPT vs Perplexity | 0.208 | 1,700+ |
| Claude vs Grok | 0.171 | 1,500+ |
| Claude vs Google AI | 0.159 | 950+ |
| Claude vs Perplexity | 0.155 | 1,400+ |
| **ChatGPT vs Claude** | **0.000** | **1,200+** |

ChatGPT and Claude have essentially no correlation. Ranking #1 in one tells you very little about the other.

## They cite different sources

We compared the top 100 most-cited domains for each provider. The overlap (Jaccard similarity):

| Provider pair | Shared domains (of ~200 combined) | Overlap |
|--------------|-----------------------------------|---------|
| Google AI vs Perplexity | 66 | 49% |
| Claude vs Google AI | 59 | 42% |
| Google AI vs Grok | 58 | 41% |
| Claude vs Perplexity | 54 | 37% |
| Grok vs Perplexity | 52 | 35% |
| Claude vs Grok | 51 | 34% |
| ChatGPT vs Google AI | 38 | 23% |
| ChatGPT vs Perplexity | 34 | 20% |
| ChatGPT vs Grok | 32 | 19% |
| ChatGPT vs Claude | 31 | 18% |

ChatGPT stands apart from everyone. It shares fewer than 1 in 5 of its top sources with other providers. Even the most similar pair (Google AI and Perplexity) disagree on half their sources.

## Being #1 somewhere doesn't guarantee being found elsewhere

When a business is ranked #1 by one provider, how often do other providers even find it?

| If #1 in... | Also found by Grok | ChatGPT | Perplexity | Claude | Google AI |
|-------------|-------------------|---------|------------|--------|--------|
| ChatGPT | 91.0% | - | 76.5% | 59.9% | 52.1% |
| Claude | 89.6% | 75.2% | 80.0% | - | 55.2% |
| Google AI | 90.0% | 68.7% | 81.3% | 64.0% | - |
| Grok | - | 55.6% | 63.1% | 49.6% | 42.9% |
| Perplexity | 90.9% | 64.6% | - | 69.5% | 57.1% |

Grok is the most "generous" provider (highest found rate at 37.6%), but when Grok ranks a business #1, other providers confirm it less than half the time in some cases. Google AI is the hardest to crack: even if you're #1 in ChatGPT, Google AI will find you only 52% of the time.

## Cross-provider agreement

Out of thousands of prompt groups tested across 3+ providers:

- **5.6%**: all providers recommended the business
- **35.8%**: some providers found it, some didn't
- **58.5%**: no provider found the business

> The average number of providers finding a business per prompt: **1.06 out of ~5**. Full agreement across all AI engines happens in fewer than 1 in 17 cases.

## Each provider cites different volumes

| Provider | Total citations | Unique domains |
|----------|----------------|----------------|
| Grok | 120,000+ | 16,000+ |
| Google AI | 108,000+ | 24,000+ |
| Perplexity | 97,000+ | 20,000+ |
| ChatGPT | 30,000+ | 9,700+ |
| Claude | 29,000+ | 7,000+ |

Google AI cites the most diverse set of sources (24,000+ unique domains). ChatGPT and Claude cite fewer sources overall, which may explain why they have lower found rates and less overlap with others.

## What this means

There is no single "AI ranking." Optimizing for ChatGPT visibility might do nothing for Google AI. This is fundamentally different from SEO, where Google is the dominant search engine and ranking well there covers most of the market.

For businesses looking to improve AI visibility, this means presence across multiple independent sources matters more than perfecting any single channel.

---

*Research by [Reachd.ai](https://reachd.ai) — AI visibility platform that helps businesses get recommended by ChatGPT, Google AI, and Perplexity.*