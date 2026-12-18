---
name: seo-geo
description: SEO and GEO (AI search discoverability) work — schema.org markup, meta tags, heading structure, robots.txt crawler permissions, llms.txt, geographic/service-area discoverability, niche positioning. Use when scaffolding or reviewing any page's SEO/GEO checklist, or when robots.txt, structured data, area-served targeting, or AI-crawler discoverability comes up.
---

# SEO/GEO Skill

## Purpose
Ensures every page passes both classic SEO (Google ranking/crawlability) and GEO (discoverability via AI answer engines — Google AI Overviews, Claude's Claude-User/Claude-SearchBot, ChatGPT's OAI-SearchBot) before being marked complete. Positioning should reflect your own actual niche — state it explicitly in the site's own copy, don't default to generic positioning language.

Build strategy: where Google's and OpenAI's own docs differ on a technique, build for the superset, not the minimum either one requires. Neither vendor's docs say a technique *hurts* — only whether it's required.

---

## Activation Protocol (run before any SEO/GEO work)
1. Check your project's own content/route plan for what's being built and its current status
2. Check your project's own troubleshooting log for any open SEO/GEO findings (Lighthouse SEO score, crawler-permission gaps, structured-data issues)
3. Confirm which page is being worked on and whether it's new content or a revision to already-shipped content

---

## Decision Tree — schema.org type per page category
```
├─ Home / About                → Person + ProfilePage (or Organization, if a business)
├─ Case studies / portfolio items → CreativeWork per item
├─ Services                     → Service (+ areaServed — see Geographic Discoverability below)
├─ Products / templates          → Product or CreativeWork (assess per item)
├─ Blog / articles               → Article / BlogPosting
└─ Contact                       → ContactPage
```

---

## Geographic discoverability

Two distinct signals — not interchangeable, don't blend them into one line of copy
or one schema value:

- **A region acronym or broad area name** (e.g. "EMEA," "the Midwest") — plain-language
  positioning copy only (hero line, meta description). Not a real resolvable place —
  schema.org's `areaServed` property and Google Business Profile's service-area list
  both expect actual geographic entities. A region acronym does no structural work in
  either and must never be used as an `areaServed` value.
- **Real, named locations** (cities, states, or regions you actually serve) — these ARE
  resolvable places:
  - Use them literally in a `Service` schema's `areaServed` property (confirmed:
    `Service` supports `areaServed` natively; the `ProfessionalService` type is
    deprecated — don't use it)
  - List them in Google Business Profile as a **Service Area Business** (SAB) if you
    have no public-facing physical location — up to 20 areas allowed, no signage
    required (confirmed via Google's own docs; this is a distinct GBP business type
    from a storefront listing, which does require physical signage — don't conflate
    the two)
  - Write a real "Areas I/we work with" section naming your actual service areas
    explicitly — schema alone doesn't satisfy GEO's answer-first/extractable-plain-text
    requirement; both are needed

---

## SEO/GEO Gate — run before a page is marked complete

| # | Check | Requirement | Status |
|---|---|---|---|
| 1 | Crawlable `<h1>` | Present, sr-only only if visually redundant | — |
| 2 | Heading hierarchy | H1 → H2 → H3, no skipped levels | — |
| 3 | Answer-first opening | Core fact/value stated plainly in first 80–100 words | — |
| 4 | Positioning (home/about/services pages) | Opening explicitly states your actual niche/value prop, not generic filler copy | — |
| 5 | Alt text | Every image, descriptive, not decorative filler | — |
| 6 | Title + meta description | Static tags, `"{Page} — {Brand}"`, description <160 chars | — |
| 7 | schema.org JSON-LD | Type per Decision Tree above, matches visible content exactly — required, not optional (OpenAI's own docs say it raises citation odds; costs nothing with Google) | — |
| 8 | Internal links | Descriptive anchor text, never "click here" | — |
| 9 | Page experience | Mobile responsive, fast load — Lighthouse Performance ≥85 | — |
| 10 | robots.txt — full crawler list | `Googlebot`, `ClaudeBot`, `Claude-User`, `Claude-SearchBot`, `GPTBot`, `OAI-SearchBot`, `ChatGPT-User` all explicitly listed, not just covered by the wildcard `Allow: /` | — |
| 11 | llms.txt entry | Optional/low-priority — no engine's own docs confirm it's read, Google explicitly says skip it; include only once all routes are final and low-cost to add | — |
| 12 | Geographic discoverability | `Service` schema carries `areaServed` with your real named locations (never a region acronym); a real "Areas we work with" section exists; the acronym appears only as plain positioning copy elsewhere | — |

A page cannot be marked done with blank rows — each is "done" or "deferred: <reason>".

---

## What NOT to do (per Google's and OpenAI's own guidance)
- Do not rewrite or "chunk" content specifically to please AI crawlers — write for the human reader first; every engine's own docs converge on this
- Do not treat llms.txt as a hard requirement — Google explicitly says it isn't, and no engine confirms reading it
- Do not add schema.org types you're not eligible for — incorrect markup is worse than none
- Do not skip a crawler's search-specific bot (Claude-SearchBot, OAI-SearchBot) just because its training-bot counterpart (ClaudeBot, GPTBot) is already allowed — they're independently controlled and serve different purposes
- Do not use a region acronym as an `areaServed` value or a GBP service area — it isn't a resolvable place and does no structural work there
- Do not use the deprecated `ProfessionalService` schema type — use `Service`

---

## Method Reference

| Technique | Serves | Source |
|---|---|---|
| Answer-first, 80–100 word opening | Google AI Overviews extraction + OpenAI "comprehensive answers" criteria | Google AI-optimization guide, OpenAI Publishers FAQ |
| Clear H1→H2→H3, semantic HTML | All three engines independently | Google, OpenAI docs |
| schema.org JSON-LD (Article/FAQPage/HowTo types especially) | Not required by Google, but OpenAI's own docs say it raises ChatGPT citation odds | Google Search Central, OpenAI Publishers FAQ |
| robots.txt — allow all named crawlers | Claude search visibility (Claude-SearchBot), ChatGPT search visibility (OAI-SearchBot), plus each engine's training bot | Anthropic crawler docs, OpenAI crawler docs |
| Unique, non-commodity expert content | Google quality systems + AI Overviews eligibility | Google AI-optimization guide |
| llms.txt | Unconfirmed value across all three engines; low-cost, low-priority addition | No official requirement found from Google, Anthropic, or OpenAI |
| `Service` schema `areaServed`, real named places (never a region acronym) | schema.org and GBP both require real resolvable geographic entities to function structurally | schema.org `Service`/`areaServed` documentation |
| Google Business Profile — Service Area Business (SAB) | Legitimate, Google-sanctioned way to list service areas with zero physical-presence requirement | Google Business Profile documentation |

Sources:
- [Google's Guide to Optimizing for Generative AI Features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Anthropic crawler documentation](https://support.claude.com/en/articles/8896518)
- [OpenAI Publishers and Developers FAQ](https://help.openai.com/en/articles/12627856)
- [OpenAI crawler documentation](https://developers.openai.com/api/docs/bots)
- [schema.org Service documentation](https://schema.org/Service)
- [Google Business Profile — Service Area Business](https://support.google.com/business/answer/2853879)

---

## Note
Genericized from a project-specific build (a personal portfolio site positioned around "AI automation practitioner with a data analytics background," targeting 11 named Nigerian cities plus EMEA). Replace the niche/positioning and named-locations guidance above with your own actual specifics.
