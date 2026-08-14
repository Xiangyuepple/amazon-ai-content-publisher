---
name: amazon-ai-content-publisher
description: Turn Amazon AI marketplace answers into concise, evidence-backed SEO content for any consumer-product category. Use when researching or writing a brand report, product review, comparison, buying guide, category page, or news post with Amazon AI/Alexa/Rufus as a discovery aid, especially when the answer has a long wait time or the work needs SEO metadata and optional WordPress or Rank Math fields.
---

# Amazon AI Content Publisher

Treat Amazon AI as a discovery assistant, never as a publishable source. Work with any consumer-product category and any region.

## Classify

Choose one: `brand-report`, `product-review`, `comparison`, `buying-guide`, `category-page`, or `news`.

Ask only for information that cannot be inferred: target market, intended reader, and page type. Default to the product's stated market and an independent buyer-facing tone.

## Research Efficiently

Before using Amazon AI, collect the topic, exact model names or ASINs, target market, and intended comparison. Ask one compact, structured question rather than a chain of follow-ups:

```text
Research [topic] for [market]. Return only: current models/variants; meaningful feature differences; compatibility or fit constraints; warranty/service facts; likely buyer trade-offs; and official pages or documents I should verify. Flag uncertainty and do not invent specifications.
```

After submitting, do other independent work first: inspect official product pages, manuals, regulatory pages, and the site taxonomy. Do not poll the chat. Return after at least 15 seconds, then read the completed answer once. Ask one targeted follow-up only when an important decision is still unclear.

## Verify Claims

Build a private claim ledger while drafting:

| Claim | Source tier | Status |
| --- | --- | --- |
| Specific feature, compatibility, warranty, certification, price, or availability | Official product page, manual, regulator, or retailer | Verify before publication |
| Model names, variants, comparison dimensions, buyer questions | Amazon AI | Lead only |
| Inference or editorial assessment | Multiple verified facts | Label as assessment |

Omit or qualify facts that cannot be verified. Do not cite Amazon AI as a source. Do not convert marketplace reviews into universal claims. Keep region-specific availability, voltage, warranty, and dimensions tied to the relevant market.

## Write

Start with the buyer's decision, not brand history. Use concrete headings, short paragraphs, tables only when comparing three or more meaningful attributes, and a measured editorial voice. Cover limitations and who should not buy when relevant.

For every page, provide:

1. A brief research summary with unresolved questions.
2. The finished article in Markdown or CMS-ready HTML.
3. SEO package: focus keyword, SEO title (about 50-60 characters), meta description (about 140-160 characters), URL slug, H1, and 3-5 internal-link anchors or placement ideas.
4. A compact source list containing only publication-safe references.

For WordPress/Rank Math, provide fields separately; do not publish, schedule, or alter CMS settings without explicit approval.

## Keep Output Lean

Use the answer itself as working memory. Do not reproduce raw Amazon AI transcripts, exhaustive product specifications, keyword dumps, or a full claim ledger unless the user asks. Prefer one strong primary recommendation and a concise alternatives section over padded coverage.
