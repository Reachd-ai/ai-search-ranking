# More Independent Sources = Higher AI Ranking Position

*Part of [GEO & AEO research](../README.md) by [Reachd.ai](https://reachd.ai)*

"Source resilience" measures how many unique, independent domains mention a business in AI responses. In this dataset, it's one of the clearest predictors of AI ranking position.

## Position correlates with source resilience

| Position | Avg source resilience | Share of found cases |
|----------|----------------------|---------------------|
| #1 | 1.55 | 65% |
| #2 | 1.21 | 15% |
| #3 | 1.05 | 9% |
| #4 | 1.02 | 7% |
| #5 | 0.80 | 4% |

Businesses in position #1 have nearly twice the source resilience of businesses in position #5. When a business does get recommended, it lands in the top spot about two-thirds of the time, and that top spot is consistently associated with the highest source resilience.

## Strong positions vs weak positions vs invisible

We grouped prompts by how many providers agreed on finding the business:

| Category | Avg source resilience | Avg position | % of prompts |
|----------|----------------------|-------------|-------------|
| All providers found | 1.81 | 1.38 | 5.6% |
| Mixed (some found, some not) | 1.23 | 2.00 | 35.8% |
| No provider found | 0.00 | - | 58.5% |

When every provider recommends a business, the average resilience is 1.81 and the average position is 1.38. When no provider finds it, resilience is zero.

## Contributing domains per business

Looking across all the businesses in the dataset, a clear pattern emerges between how many independent domains back a business and how often AI recommends it:

| Independent domains backing the business | Typical AI visibility rate |
|-------------------------------------------|---------------------------|
| Hundreds (e.g., a global consumer brand like Coca-Cola) | 70-85% |
| Dozens (e.g., an international fintech like Wise) | 75-85% |
| 10-20 | 25-65% |
| Fewer than 10 | 5-30% |
| 0 | Near 0% |

Businesses with zero contributing domains have near-zero visibility. Even a handful of independent domains backing a business can meaningfully improve AI visibility.

## Diversity of sources matters more than volume

More total citations from AI don't help. In fact, the total citation count slightly increases as position worsens (position #1: avg 7.6 citations, position #5: avg 9.0 citations). That's because lower-ranked businesses appear in responses that contain more competitors and more sources overall.

What matters is how many **independent domains** specifically mention your business, not how many total links appear in the AI response.

## Causation caveat

Source resilience correlates with position, but we can't claim it causes higher rankings. Larger, more established businesses naturally appear on more websites and also tend to rank higher in AI. The causal relationship could run in either direction, or both could be driven by a third factor (brand strength, market presence).

That said, the mechanism is plausible: AI models synthesize information from multiple sources, and a business mentioned across several independent websites provides stronger evidence for a recommendation than one mentioned on a single site.

## Practical takeaway

Getting a business mentioned on 2-3 independent, relevant websites appears to be a meaningful threshold. The jump from 0 to 2 contributing domains is where the biggest AI visibility gain occurs. After that, each additional domain provides diminishing returns unless competing in a highly contested category.

---

*Research by [Reachd.ai](https://reachd.ai) — AI visibility platform that helps businesses get recommended by ChatGPT, Google AI, and Perplexity.*
