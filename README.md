# Web Analytics Skills | Claude Plugin | Retail & Unified Commerce

How the five skills fit together: [ARCHITECTURE.md](ARCHITECTURE.md)

## Executive Summary
Five Claude skills that take a website from "the tag loads" to "the data can be trusted": GA4 and Google Tag Manager tracking, BigQuery reporting, funnel drop-off analysis, uptime monitoring and SEO for AI search. Each skill is a checklist-gated runbook written after a real build went wrong, then tested on live sites, including ndokobalimited.com. The rule behind all five: a tag firing is not proof of good data, so every check ends at the hit actually sent to GA4. Next, we are packaging the click-event and consent-testing patterns as worked examples and opening them to feedback.

## Business Problem
Small businesses and agencies often launch a site with analytics that looks fine and quietly misleads. A scroll event can be filed under the wrong parameter for weeks. A consent banner can leave cookies behind after a visitor withdraws. A contact link can be clicked all day without ever becoming a conversion. Owners then judge marketing spend on numbers that cannot be trusted. These skills give a Claude agent, and the person working with it, a repeatable way to build tracking that is checked at the level of the data, not the dashboard.

## Methodology
Each skill is a gated runbook built from real builds. A rule is added after a failure, then tested on a live site with GTM Preview, GA4 DebugView and the hits actually sent, not only a fired tag. Every gate row is marked done or deferred with a reason, and nothing is called validated with blank rows.

## Skills Demonstrated
- **Google Tag Manager and dataLayer:** push timing before the container loads, custom events, click events built without site code, GTM Preview validation, consent-banner test sequence.
- **Google Analytics 4:** property and stream setup notes, custom dimensions, key events, internal-traffic filtering, DebugView.
- **BigQuery:** GA4 export schema, UNNEST of event parameters, Bronze, Silver and Gold layers, dry-run cost checks.
- **Funnel analysis:** page-sequence drop-off across a multi-page site and the pitfalls found building it.
- **n8n automation:** scheduled uptime checks, dead-man's-switch heartbeats, Telegram and email alerts.
- **SEO and AI-search discoverability:** schema.org markup, metadata, robots and crawler rules, llms.txt.
- **Claude plugin and skill authoring:** one plugin, five skills, versioned.

## Results & Business Recommendations
**What the skills have already caught or proved**
- A scroll-depth tag sent its value under a GA4 built-in parameter name, so it was filed in the wrong place for weeks. It was invisible in GTM Preview and in standard reports.
- A first consent test failed on withdrawal: analytics cookies were rewritten while GA4 unloaded. The fix and the test sequence are now in the gtm-datalayer skill.
- Two click events, contact and booking, were built in GTM with no site code and checked at hit level on the live site: email, phone, WhatsApp and booking each arrived at GA4 with the right parameters and the internal-traffic flag.

**Recommendations for a business owner**
1. Treat "the tag fires" as the start of validation. Ask to see the hit that reached GA4.
2. Flag your own devices as internal before you switch any filter on, and keep the raw data until the reporting layer is built.
3. Register custom dimensions only after GA4 has received the parameter.

## Next Steps
- Add worked examples for the click-event and consent-test patterns.
- Add a short guide on reading the BigQuery export for a small site.
- Limits to know: the examples come from small, low-traffic sites, so figures are about whether tracking works, not about audience size. Consent rules and law vary by country, and this is not legal advice.
- Want to try these skills or give feedback? Email hello@ndokobalimited.com.

Built by Ndokoba Limited. Author: Anthony Chilaka
