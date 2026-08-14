# Amazon AI Content Publisher

Turn Amazon AI research into concise, evidence-backed SEO content for any consumer-product category.

Amazon AI tools such as Alexa or Rufus can surface models, variants, buyer questions, and useful comparison angles. They are not publication-ready sources. This Codex skill turns those answers into a controlled editorial workflow: use AI to discover, verify important facts against primary sources, then deliver a focused article and its SEO package.

## What It Produces

- Brand reports, product reviews, comparisons, buying guides, category pages, and news posts.
- A short research summary with unresolved questions.
- CMS-ready Markdown or HTML, plus SEO title, meta description, URL slug, H1, focus keyword, and internal-link ideas.
- A compact list of publication-safe sources.

## The Workflow

1. Classify the page and collect only the product, market, and decision context needed.
2. Ask Amazon AI one structured question about models, differences, compatibility, trade-offs, and official documents to verify.
3. Continue independent research while it responds. Do not poll; return after at least 15 seconds and read the completed answer once.
4. Treat the response as leads. Verify material specifications, warranty, certification, price, and availability against official pages, manuals, regulators, or reliable retailers.
5. Write for the buyer's decision and include limitations, regional constraints, and uncertainty where relevant.

## Why This Is Different

The skill makes a hard distinction between discovery and evidence:

| Use Amazon AI for | Verify before publishing |
| --- | --- |
| Models, variants, comparison dimensions, and buyer questions | Features, compatibility, warranty, certifications, price, and availability |
| Possible official documents to inspect | Any claim that changes a buyer's decision |

Amazon AI answers and marketplace reviews are never cited as factual sources. Editorial conclusions are presented as assessments supported by verified facts.

## Use It

Install the skill in your Codex skills directory, then invoke it directly or describe an applicable content task.

```text
Use $amazon-ai-content-publisher to create a U.S. buying guide for compact countertop ice makers. Use Amazon AI for discovery, verify critical claims against primary sources, and return the article with Rank Math fields.
```

```text
Use $amazon-ai-content-publisher to compare [Product A] and [Product B] for buyers in [market]. Focus on fit, ownership trade-offs, and verifiable differences rather than a specification dump.
```

## Publishing Guardrails

- Do not cite Amazon AI as a source.
- Do not treat reviews as universal evidence.
- Keep voltage, warranty, dimensions, and availability tied to the relevant market.
- Omit or qualify claims that cannot be verified.
- Do not publish or schedule a CMS post without explicit approval.

## Included Files

- `SKILL.md`: the lean, executable workflow.
- `agents/openai.yaml`: Codex interface metadata and a default prompt.
