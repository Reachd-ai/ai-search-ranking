# Which Platforms Influence AI Recommendations

*Part of [GEO & AEO research](../README.md) by [Reachd.ai](https://reachd.ai)*

When AI cites specific platforms alongside a business, the found rate changes significantly. The baseline found rate across all probes is 22.8%.

## Platform found rates

For reference, the baseline found rate (without any specific platform cited) is 22.8%.

| Platform | Found rate when cited | Notes |
|----------|----------------------|-------|
| Yelp | 67.8% | Strongest signal across all platforms |
| Instagram | 64.9% | Profile pages and reels both cited |
| Facebook | 55.3% | Business pages and posts about the business |
| LinkedIn | 32.1% | Moderate effect |
| Wikipedia | 31.6% | Moderate effect |
| Reddit | 26.6% | Slight effect |
| Trustpilot | 15.6% | Cited, but not associated with recommendations |
| BBB | 8.5% | Cited, but rarely associated with recommendations |

## Social media: contributing rates

Not all citations actually support the business being recommended. The "contributing rate" shows how often a platform citation directly backs the business:

| Platform | Contributing rate |
|----------|------------------|
| Facebook | 15.8% |
| Instagram | 10.2% |
| LinkedIn | 6.5% |
| X / Twitter | 1.9% |
| YouTube | 0.4% |
| TikTok | 0.0% |

Facebook and Instagram have meaningfully higher contributing rates than X/Twitter and YouTube. YouTube has a more nuanced story: ChatGPT and Claude do not cite it at all; Grok and Perplexity cite it but never as supporting evidence; Google AI is the only provider where YouTube ever contributes, and even there only ~2% of its YouTube citations actually back a recommendation. See the [dedicated YouTube finding](youtube-invisible.md) for the full per-provider breakdown.

## Google Business Profile

Across the entire citation dataset, no Google Maps or Google Business Profile URLs appear. None of `maps.google`, `google.com/maps`, or `business.google` show up among the cited domains in any AI response we analyzed.

**Important caveat**: this does not mean GBP has no influence on AI. AI models are trained on data that includes information from Google's ecosystem, so GBP content may be embedded in training corpora or surfaced through other sources. The narrower finding is that AI does not cite GBP as a web source when generating responses.

## What Yelp citations actually look like

When AI cites a Yelp listing, it typically extracts:
- Business name, address, and phone number from the listing
- Review snippets and star ratings
- Service categories and business hours

Example cited text from a Yelp listing:
> "bestbarbershop.com · Phone number · (954) 544-3333 · Get Directions · 310 N Federal Hwy Hallandale Beach, FL · Mens Haircut · Haircut · Barbershop for Men"

Yelp functions as a structured source of verified business information, which is exactly what AI needs to generate recommendations.

## What Instagram citations look like

AI cites Instagram profile pages and individual reels and posts. Interestingly, AI rarely quotes any text content from these citations even when captions and comments are full of relevant text. The presence of an active Instagram URL appears to function as a signal on its own.

Examples from the dataset across different industries:

- `instagram.com/miami_swimming_academy` (children's services / swimming school)
- `instagram.com/bestbarbershopfl` (personal care / barbershop)
- `instagram.com/reel/DVtnDpwjpfl` (consumer health / lactation supplements)
- `instagram.com/reel/DW5a0H_D9Tm` (specific product or service post)
- `instagram.com/p/CY1XDatsYGX` (specific business update post)

## Correlation caveats

Platform effects should be interpreted carefully:

1. **Confounding**: businesses with Yelp listings may be more established, and the visibility boost could come from establishment rather than the listing itself.
2. **Category bias**: Yelp is more common in some industries than others. The found rate increase may partly reflect category patterns rather than a Yelp-specific effect.
3. **Direction of causation**: AI might cite Yelp because it already decided to recommend the business, rather than recommending the business because it found a Yelp listing.

## Practical takeaway

Based on the data, the highest-value platforms for AI visibility appear to be:

1. **Yelp** - highest found rate correlation, structured business data that AI can extract
2. **Facebook and Instagram** - higher contributing rates than other social platforms
3. **Reddit** - modest lift, but Reddit threads are frequently cited across all providers
4. **LinkedIn** - minor effect, but not zero

YouTube and TikTok do not appear to contribute to AI business recommendations in any meaningful way based on this dataset.

---

*Research by [Reachd.ai](https://reachd.ai) — AI visibility platform that helps businesses get recommended by ChatGPT, Google AI, and Perplexity.*