# AI Visibility Checklist (GEO & AEO)

*Part of [GEO & AEO research](README.md) by [Reachd.ai](https://reachd.ai)*

A practical checklist for improving AI visibility, based on data from 50,000+ AI responses. Each item links to the supporting evidence.

## Your website

- [ ] **Basic business info is clearly visible on your homepage**: name, address, phone, hours, services. AI consistently extracts this information from contributing citations. [Evidence](findings/what-gets-cited.md)

- [ ] **Each service has its own page.** Dedicated service pages get cited when AI matches them to specific queries. A "swimming lessons" page gets cited for swimming queries; a "services" page listing 20 things rarely does. [Evidence](case-studies/content-that-works.md)

- [ ] **Create pages that answer real customer questions.** "How long does delivery take?", "Do your products work in humid climates?", "How much does it cost?" Topic-specific pages collectively drive more contributing citations than generic homepages. [Evidence](case-studies/content-that-works.md)

- [ ] **Include specific numbers and facts.** AI extracts concrete data: prices, timelines, statistics, certifications. "We've completed 200+ projects" gets cited. "We're industry leaders" does not. [Evidence](findings/what-gets-cited.md)

- [ ] **Write comparison content.** "X vs Y" blog posts are among the most-cited content types. Comparison pages have a 24% contributing rate, second only to About pages and Yelp listings. [Evidence](case-studies/content-that-works.md)

- [ ] **Publish case studies with outcomes.** Case study pages had a 100% contributing rate in the dataset. Include specific results: revenue growth, time saved, problems solved. [Evidence](case-studies/content-that-works.md)

- [ ] **Write FAQ content with real answers** (schema markup optional). FAQ pages with clear factual answers get cited regardless of whether they use FAQ schema markup. The content format matters more than the markup. [Evidence](case-studies/coca-cola-faq.md)

## Third-party presence

- [ ] **Claim and complete your Yelp listing.** Yelp has the highest correlation with AI visibility among third-party platforms (67.8% found rate vs 22.8% baseline). [Evidence](findings/platform-effects.md)

- [ ] **Maintain active Facebook and Instagram profiles.** Both have higher contributing rates than X/Twitter and YouTube. AI cites Instagram profiles and reels as business signals. [Evidence](findings/platform-effects.md)

- [ ] **Get mentioned on at least 2-3 independent websites.** Source resilience (unique domains backing your business) is the clearest predictor of AI ranking position. The jump from 0 to 2-3 sources matters most. [Evidence](findings/source-resilience.md)

- [ ] **Pursue Reddit and industry forum mentions.** Reddit threads appear in contributing citations across all providers. Genuine mentions in relevant subreddits provide independent source signals. [Evidence](findings/platform-effects.md)

## What you can skip

- [ ] ~~Implement schema markup as a priority.~~ Most of the highest-performing sites in the dataset have no schema markup at all, yet receive thousands of contributing citations. Content quality matters more. [Evidence](findings/schema-not-required.md)

- [ ] ~~Optimize for one AI and expect others to follow.~~ Position correlation between providers is weak to nonexistent. The strongest pair only reaches r=0.363, and most pairs are below r=0.3. [Evidence](findings/providers-disagree.md)

- [ ] ~~Treat YouTube as a top priority for AI visibility.~~ ChatGPT and Claude do not cite YouTube at all. Google AI is the only provider that occasionally uses YouTube as supporting evidence, and even then at a low rate. Worth producing only after the higher-leverage items above are in place. [Evidence](findings/youtube-invisible.md)

- [ ] ~~Worry about AI being random.~~ When a business appears in AI responses, it keeps the same position 80% of the time across repeated checks. Recommendations are driven by sources, not chance. [Evidence](findings/position-stability.md)

## How to verify

The only way to know actual AI visibility is to check whether the business appears in AI responses to real customer questions.

[Reachd.ai](https://reachd.ai) monitors this automatically across ChatGPT, Google AI, Perplexity, Claude, and Grok, tracking AI ranking positions and the sources AI cites over time.