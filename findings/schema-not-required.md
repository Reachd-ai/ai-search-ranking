# Schema Markup Is Not Required for AI Citation

*Part of [GEO & AEO research](../README.md) by [Reachd.ai](https://reachd.ai)*

A popular GEO recommendation is to add schema.org markup (JSON-LD, FAQ schema, LocalBusiness schema) to improve AI visibility. We tested this by crawling the most-cited business websites in the dataset.

## What we checked

We crawled the top business websites by contributing citation count and inspected each page for:
- `<script type="application/ld+json">` blocks (JSON-LD)
- `itemtype` attributes (microdata)
- RDFa annotations
- Specifically, FAQ schema (`FAQPage` type)

## Results

We grouped the highest-cited sites by industry and inspected each for structured data:

| Industry | Example | Schema markup found |
|----------|---------|---------------------|
| Beverages | Coca-Cola FAQ pages (`/about-us/faq/sustainability`, `/brands`) | None |
| Money transfer | Wise content hub (blog, send-money guides, comparison pages) | None |
| Home design | Top-cited business website | None |
| Professional services | Top-cited business website | None |
| Education | Top-cited business website | None |
| Consumer goods | Top-cited business website | None |
| Legal services | Top-cited business website | None |

We were specifically looking for FAQ schema (`FAQPage` JSON-LD), LocalBusiness schema, and other structured data that GEO guides routinely recommend. None of the inspected sites used any of it on their highest-cited pages.

> **Every site we checked across these industries had no schema markup on its highest-cited pages, yet collectively these pages received thousands of contributing citations from AI.**

## A closer look at one site

To understand what AI actually reads from these pages, we inspected one of the most heavily cited homepages in the dataset. The page contains the basic information any business website would have: company name, physical address, phone number, hours of operation, a list of services, a customer rating, and a CTA link.

What it does not contain is any structured data. The HTML has no JSON-LD blocks, no `itemtype` attributes, no RDFa annotations, and no FAQ section. Even the contact information sits in plain paragraph text rather than schema-marked snippets. Despite this absence of any markup that GEO guides typically prescribe, the page appeared as a contributing citation in AI responses across many user queries.

## What AI actually reads

Based on the cited text we extracted from AI responses, the models are reading plain HTML content. They extract:
- Addresses and phone numbers from contact sections
- Service lists from service pages
- Pricing from pricing pages
- Specific facts and numbers from blog posts

The AI does not appear to use schema markup to locate or prioritize this information. It reads the visible page content.

## What this does NOT mean

This finding proves that schema is **not required** for AI citation. It does not prove that schema has zero effect. We did not run a controlled experiment where identical pages with and without schema were compared.

It's possible that schema provides a marginal benefit. But the evidence is clear that businesses can achieve high AI visibility with well-written plain text content alone, with no structured data implementation.

## Practical takeaway

If the question is where to invest time: writing clear, factual content that answers real customer questions will likely have more impact than implementing schema markup. Every highly-cited page in the dataset succeeded through content quality alone.

---

*Research by [Reachd.ai](https://reachd.ai) — AI visibility platform that helps businesses get recommended by ChatGPT, Google AI, and Perplexity.*