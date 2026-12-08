---
name: seo-geo
description: "SEO and GEO (generative engine optimization) checklist for every documently.in guide: rank in Google and be read, understood and quoted by Google AI Overviews/AI Mode, ChatGPT, Perplexity, Gemini and Claude. Use before publishing or refreshing any guide in content/guides/, and when reviewing a guide's search or AI-answer readiness. Triggers: 'SEO', 'GEO', 'AI search', 'get cited', 'guide checklist', 'refresh a guide'."
---

# SEO + GEO checklist for documently.in guides

One guide = one problem = one India query, answered so well that Google ranks it and an AI answer engine can lift a sentence from it and cite us. Every rule below applies to a **new guide and to a refresh**. Items marked **[auto]** are enforced by `scripts/validate-guides.mjs` (before build) or `scripts/postbuild.mjs` (after build); the build fails if they break. Everything else is on you, and you confirm it in the self-review.

This skill sits on top of two others; when they conflict, the stricter wins:
- `PLAN.md` §1 Non-Negotiables (no false claims, verified specs only, no thin or mass pages).
- `.claude/skills/aeo/SKILL.md`: its documently rules and "First-party test data" table (the only numbers we may quote as "in our tests").

## What the engines actually reward (read once)

- **Google's AI Overviews and AI Mode use normal Search.** Google says a page must be indexed and eligible for a snippet to be shown as a supporting link, that no special "AEO/GEO" markup, `llms.txt` or chunking is needed, and that the scaled content abuse policy still applies ([AI features and your website](https://developers.google.com/search/docs/appearance/ai-features), updated 2 Dec 2026). So good SEO *is* the Google GEO strategy, and **getting indexed comes first**. A growth check on 8 Dec 2026 found none of our guides in Google's index yet.
- **Rich results are limited for us.** Google shows FAQ rich results only for well-known government and health sites (Aug 2023) and dropped HowTo rich results (Sept 2023). We still output FAQPage and Article JSON-LD because it states the page's facts in a machine-readable way; that it helps AI engines is an **inference**, not a documented Google rule. Structured data must match what is visible on the page.
- **Statistics, quotes and cited sources help in AI answers; keyword stuffing does not.** The GEO paper (Aggarwal et al., KDD 2024, [arXiv 2311.09735](https://arxiv.org/abs/2311.09735)) found adding quotations and statistics raised a source's visibility in generative answers by up to roughly 40% on their test engine, while keyword stuffing performed below baseline. Real engines differ; treat this as direction, not a guarantee (**inference**).
- **ChatGPT search, Copilot and others lean on Bing**, so IndexNow and Bing matter (**inference** from public statements; not officially documented for every engine). Perplexity runs its own crawler. Our `robots.ts` already welcomes all of them; don't change it.
- **`llms.txt`**: Google says it neither helps nor harms. We keep it because it is free and some tools read it (**unproven**). It lists every guide automatically [auto].

## 1. Pick the query (before writing)

1. One **primary India query** a real person types, in `primaryKeyword` [auto: required, unique across guides].
   - Check it with WebSearch: the results should be how-to/problem pages, not shops or a government login page. If Google answers it fully in a box, pick a narrower problem.
   - Prefer the long-tail, problem-shaped version ("photo size should be between 20kb and 50kb error") over head terms ("compress photo").
2. **Search intent:** decide in one line what the reader wants to *do* after reading (usually: use one tool with the right setting). Everything that doesn't serve that goes.
3. **No overlap.** If an existing guide, tool page or preset page already answers this intent, don't publish; improve that page instead or skip [auto: near-duplicate text check across guides].

## 2. Title, description, slug

- `title` ≤ 60 characters [auto], leads with the query phrased naturally, plus the payoff ("…: Fix", "…(Phone Guide)"). Keywords in it, not stuffed. Most important words in the first 40 characters, because Google truncates long titles (convention, not a Google rule).
- The primary keyword's words must appear in the title + opening paragraph [auto: ≥ 75% of its non-filler words].
- `description` 110–155 characters [auto]: the answer in one sentence + what the reader can do on the page. Google may rewrite it; write it anyway, it is also our AI summary in `llms.txt`.
- Slug: lowercase-kebab, ≤ 60 characters [auto], the query's words, no dates or years (years go stale). Never change a published slug.

## 3. Structure an answer engine can lift

- **Answer first.** The paragraph before the first `##` is the direct answer in 1–3 sentences, 15–80 words [auto], and links the main tool [auto: the `tool` page is linked in the opening or first section]. A reader who stops there has solved the problem.
- **H2s are the questions people ask** ("How do I…?", "What size…?"). At least two `##` [auto]; `###` only under a `##`; no `#` in the body [auto].
- **One idea per paragraph, 2–4 sentences.** Each key passage must make sense on its own when quoted out of context: name the thing ("The IBPS PO 2026 photo"), never start with "It/This/They".
- **Quotable fact sentences.** Put each hard fact in one short declarative sentence with its number, unit and source: "The NEET UG 2026 bulletin asks for a photo between 10 KB and 200 KB." Not "it can be around 10–200 kb as per rules".
- **Steps as a numbered list, comparisons as a table.** At least one numbered list or table per guide [auto]. Use a table whenever 3+ exams, sizes or formats are compared.
- **FAQ:** 2–5 questions [auto], each ending in "?" [auto], phrased as typed (Hinglish allowed for Hinglish-intent queries), answered in the first sentence, ≤ 60 words [auto]. Don't repeat a body H2 word for word.
- 700–1,400 words (validator allows 600–1,800 [auto]). Length is not a ranking factor; completeness for the one problem is.

## 4. Facts, sources, dates (E-E-A-T for a site with no famous author)

- Every exam/portal/government figure comes from the **official** page or notification PDF you fetched and read: `.gov.in`, `.nic.in`, the exam body's own domain or its official PDF. No blogs, no competitors.
- **State the source and its date next to the figure** in the body ("IBPS CRP PO/MT-XVI notification, 30 Jun 2026"), and list it in `sources` [auto: https URL and label]. Each source must be **dated** [auto, strict for guides updated from 9 Dec 2026]: either the label carries the document's year, or the source has `checked: YYYY-MM-DD` (the day you read it). Use both when you can.
- Specs that differ by exam or year: give the official figure, its year, and tell readers to check the current notification.
- **Experience signal:** where it helps, one "in our tests" result from the AEO skill's first-party table, quoted exactly with its input. Never invented numbers, user counts, testimonials or "studies show".
- `date` and `updated` are required [auto]. Change `updated` only on a material change (a fact, a step, a new section), never for a typo or link tweak. The page shows the updated date and the Article schema's `dateModified` uses it [auto: template].
- Author is the Documently organisation in schema; don't invent a person or credentials.

## 5. Links (this is how new guides get found and indexed)

- **Out:** the main tool in the opening or first section [auto], plus 1–3 other tools, verified preset pages or guides that genuinely help. All internal links must exist [auto]. At least one tool link [auto].
- **In:** after writing, add a natural link *to the new guide* from 1–2 older related guides (a sentence where it helps, not a "related posts" dump). This is a link-only edit: don't change their `updated` date. Tool pages list related guides automatically through `tool`/`related`, so set those accurately.
- Use descriptive anchor text ("[compress the PDF to 500 KB](/compress-pdf/to-500kb/)"), never "click here".
- External links only to official sources.

## 6. Images

Guides are text-only today: the validator rejects image paths as unresolved links, and the page uses the site's OG image. Don't add images; if a human later enables them, each must be a real screenshot or diagram with descriptive alt text of at least 5 characters [auto] and a file under 100 KB. Until then, a clear numbered list or table does the explaining.

## 7. Schema and machine-readable files (template-driven, don't hand-write)

The guide template outputs these from frontmatter; you only keep the frontmatter correct:
- `Article` JSON-LD (headline, description, `datePublished`, `dateModified`, `citation` = source URLs, `inLanguage: en-IN`) [auto: postbuild checks it is present].
- `FAQPage` JSON-LD from `faqs` [auto], `BreadcrumbList` [auto].
- Canonical, `og:title`, `og:image`, one H1 [auto: postbuild].
- `sitemap.xml` entry with `lastmod` = `updated`, and an `llms.txt` line with the description [auto: postbuild checks both include every guide].

Never add schema for things not visible on the page (ratings, reviews, prices, authors).

## 8. Thin, duplicate and scaled content (the biggest risk for a daily cadence)

- One guide per run, maximum. Skip a day rather than publish filler.
- Each guide must add something the tool page and other guides don't: a specific error, a specific exam's rule, a phone-specific workflow.
- No template sentences reused across guides; the validator flags guides whose text overlaps another guide heavily [auto].
- Banned filler and false claims are rejected [auto: banned phrase list].

## 9. After publishing

1. Confirm `https://documently.in/guides/<slug>/` returns 200, then run IndexNow (content-agent step 7).
2. In the run report, ask a human to **request indexing** for the new URL in Google Search Console (URL Inspection → Request indexing). An agent can't do this; it is the fastest fix for our indexing gap.
3. Monthly (growth agent's job, not yours): check which guides are indexed and which get impressions; refresh or merge guides that stay unindexed after 60 days.

## Self-review before you commit (answer each yes/no)

1. Does the opening paragraph alone solve the problem and name the tool?
2. Is every number sourced and dated, simple arithmetic you show, or "in our tests"?
3. Could each key paragraph be quoted alone and still make sense?
4. Is there a step list or table, and do the H2s read as real questions?
5. Did you add a link to this guide from 1–2 older guides?
6. Would a stressed student on a phone feel this was written for them, and is there anything to cut?

Any "no" means fix it before shipping.
