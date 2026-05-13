# ChatGPT and Claude Never Cite YouTube

*Part of [GEO & AEO research](../README.md) by [Reachd.ai](https://reachd.ai)*

Across the entire dataset, ChatGPT and Claude did not cite a single YouTube URL in their responses. Not as background reference, not as supporting evidence, not at any position in any response we analyzed.

The other three providers do cite YouTube, but rarely. And when they do, those citations almost never back the business actually being recommended.

## YouTube share of citations by provider

| Provider | YouTube share of all citations |
|----------|--------------------------------|
| ChatGPT | 0.00% |
| Claude | 0.00% |
| Google AI | 0.66% |
| Grok | 0.56% |
| Perplexity | 2.22% |

Even the highest share, Perplexity at 2.22%, is small. And across all five providers combined, only about 0.4% of YouTube citations are contributing, meaning the AI actually used the YouTube source to support its recommendation. The rest are background links that do not move the answer. The per-provider breakdown behind that aggregate is in the next section.

## Google AI is the only provider where YouTube ever supports a recommendation

Of the three providers that cite YouTube at all, only Google AI has any contributing YouTube citations. Grok and Perplexity link to YouTube but never quote it as supporting evidence for the business being recommended.

| Provider | Contributing rate within YouTube citations |
|----------|--------------------------------------------|
| Google AI | ~2% |
| Grok | 0% |
| Perplexity | 0% |
| ChatGPT | n/a (no YouTube citations) |
| Claude | n/a (no YouTube citations) |

Even at ~2%, this is a low rate, and Google AI's overall YouTube share is still under 1% of its citations. Worth noting that Google owns YouTube and indexes video transcripts in Google Search, which likely explains why Google AI is the one provider that occasionally treats a YouTube transcript as quotable evidence. Readers can decide how much weight to give that.

## When YouTube does help, the video is about the business

The handful of contributing YouTube citations share one pattern. In every case, the cited video features the specific business being recommended.

- A money transfer brand was recommended after Google AI cited a Spanish-language video that explicitly praises its real-exchange-rate model.
- A global beverage brand was recommended after Google AI cited videos covering its brand history and marketing legacy.
- A small private school was recommended after Google AI cited a local video discussing the school by name.

## Why ChatGPT and Claude likely show zero

The most plausible explanation is how each provider does web search. ChatGPT and Claude use search backends that appear to exclude video as a result type, so YouTube URLs never reach the citation list. Google AI, Perplexity, and Grok index video transcripts and surface them as web sources.

This is a finding about what AI **cites in its responses**, not about what AI **knows**. ChatGPT and Claude were trained on data that includes a substantial volume of YouTube transcripts and video descriptions, so video content can still influence what these models say about a brand. The narrower point is that AI search engines do not show YouTube to end users as a source for business recommendations, with two of the five major providers excluding it entirely.

## Does this mean YouTube is not worth doing?

No. The data narrows the role YouTube plays in AI visibility, but it does not eliminate it.

One reason to keep producing video content when budget and time allow, outside the scope of this dataset but worth keeping in mind: **training-data influence.** Frontier models continue to ingest large volumes of public video transcripts. A brand that shows up consistently in informative video content can become part of the model's background knowledge, even if no live citation ever points to YouTube.

The data does suggest a clear reprioritization. If a brand has limited budget and is choosing between a YouTube production strategy and getting reviewed on Yelp, mentioned on Reddit, or published in a comparison article, the comparison-content path moves AI recommendations much faster.

## What this changes about GEO strategy

Most GEO checklists rank YouTube alongside Google Business Profile and structured data as foundational. In actual measurement, no provider cites GBP at all, and two of the five providers cite YouTube zero times. The platforms that consistently appear next to actual recommendations are different: Yelp, Facebook and Instagram pages, Reddit threads, and the business's own website.

YouTube content remains worth producing if resources allow. It is not the channel to start with for AI visibility.

---

*Research by [Reachd.ai](https://reachd.ai). AI visibility platform that helps businesses get recommended by ChatGPT, Google AI, and Perplexity.*