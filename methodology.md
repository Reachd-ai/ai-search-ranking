# Methodology

*Part of [GEO & AEO research](README.md) by [Reachd.ai](https://reachd.ai)*

## Data collection

Data was collected using [Reachd.ai](https://reachd.ai), an AI visibility monitoring platform, between January and April 2026.

### How monitoring works

The platform tracks AI responses to real customer queries across five providers. These are natural-language questions like "best running shoes for flat feet", "cheapest car insurance for new drivers", "good Italian restaurants in Manhattan", or "best CRM for a small business".

Each query goes to all five AI providers with web search enabled:

| Provider | Search capability |
|----------|------------------|
| ChatGPT (OpenAI) | Native web search |
| Google AI (Google) | `GoogleSearch` grounding |
| Perplexity | Native web search |
| Claude (Anthropic) | Web search tool |
| Grok (xAI) | Native web search |

Each response comes with citations. The platform analyzes the response to determine:

1. **Was the business found?** (mentioned and recommended in the response)
2. **What position?** (#1, #2, #3, etc., based on order of recommendation)
3. **What competitors were mentioned?**
4. **What sources were cited?** (URLs extracted from citations/annotations)

### Citation classification

Each citation URL is classified as "contributing" or "not contributing":

- **Contributing**: the citation directly supports the business being tracked (mentions the business by name, links to the business's own website or a profile page about the business)
- **Not contributing**: the citation references a competitor, provides general information, or is unrelated to the tracked business

This classification is done by matching citation content against the business's detection keywords (name, domain, known aliases).

### Source resilience

Source resilience counts the number of **unique domains** among contributing citations for a given business in a single probe. A business cited from `yelp.com` and its own website has a resilience of 2. A business cited only from its own website has a resilience of 1.

## Dataset

| Metric | Value |
|--------|-------|
| Total AI responses analyzed | 50,000+ |
| Total citations extracted | 350,000+ |
| Contributing citations | ~6% of total |
| Providers | 5 (ChatGPT, Google AI, Perplexity, Claude, Grok) |
| Business categories | 15+ |
| Unique domains cited | 50,000+ |
| Schema markup check | Top-cited business websites crawled |
| Time period | January to April 2026 |

### Industries in the dataset

The dataset spans a range of industries:

- Financial services
- Legal services
- Education and training
- Home and design
- Consumer brands
- Software and SaaS
- Professional services 
- Health and wellness
- Beauty and personal care
- Local services

The data reflects real monitoring runs from the [Reachd.ai](https://reachd.ai) platform.

## Limitations

### Sample size

The dataset is large enough to analyze citation behavior, source patterns, and provider characteristics (based on tens of thousands of individual probes across 15+ categories). It is not sufficient to draw conclusions about specific industries, cities, or business sizes. We explicitly avoid claims like "restaurants have X% visibility" because individual category samples are too small for that.

### Selection bias

The dataset includes both local services and international consumer brands across multiple industries. Results may differ for businesses in industries or geographies not represented in the sample.

### Correlation vs. causation

Throughout the findings, we report correlations and associations. We do not claim causal relationships unless explicitly stated. For example: "businesses with Yelp citations have higher found rates" does not mean "getting a Yelp listing will increase your AI visibility." Both could be caused by a third factor (business popularity, establishment, review volume).

### Schema markup

Our schema finding is that the most-cited sites don't use schema. We did not run a controlled experiment comparing identical pages with and without schema. The correct interpretation is "schema is not required," not "schema has no effect."

### Temporal scope

AI models and their search capabilities are evolving rapidly. These findings reflect behavior as of early-to-mid 2026. Provider behavior may change with model updates, search index changes, or new features.

## Reproducibility

The patterns described in this research can be independently verified by anyone monitoring AI responses for their own business or clients. [Reachd.ai](https://reachd.ai) offers a free scan to check AI visibility for any business. We encourage others to share their findings.