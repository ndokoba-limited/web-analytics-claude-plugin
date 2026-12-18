---
name: mpa-funnel-analysis
description: Measures where visitors drop off across an MPA's page funnel, and compares that against an SPA baseline, using GA4 + BigQuery. Covers what to tag (and how, correctly, in GTM), how to run the actual Path/Funnel Exploration or BigQuery query once data is flowing, and real pitfalls found building this pattern the first time (dataLayer timing races, disconnected scroll triggers, silently mislabeled event parameters). Use when setting up drop-off/funnel tracking for a new MPA build, or comparing an MPA rebuild's engagement against its SPA predecessor.
---

# MPA Funnel Analysis Skill

## Purpose
Answers one specific question correctly: **at which page do visitors drop off, and did rebuilding as an MPA improve that over the SPA it replaced?** This is a session-path/funnel analysis segmented by render mode, not just a page-view count comparison — and getting it right depends on tagging decisions that are easy to get wrong in ways that look fine until you try to actually query the data.

This skill assumes GTM + GA4 + a GA4 BigQuery Export are already in place. If BigQuery Export isn't configured yet, or your GCP project's billing isn't active, none of the BigQuery-side analysis in this skill will have real data — verify that first (see `bigquery-gold` skill's Activation Protocol).

---

## Activation Protocol (run before any tagging or analysis work)
1. Confirm whether the SPA baseline is **historical** (already-collected data from before the MPA migration, in the same GA4 property) or **concurrent** (SPA and MPA both live at the same time, e.g. an A/B rollout) — this changes how segmentation works, see Decision Tree below
2. Check your project's own build plan for which pages/routes are in scope for the funnel (usually: landing page(s) → the real conversion or engagement pages, not every route)
3. Confirm your canonical render-mode signal's exact name and value (e.g. `page_render_mode: "mpa"`) against your project's own analytics code — don't assume it matches a prior project's naming
4. Read your project's own troubleshooting log for any previously-found GTM/dataLayer gaps before re-diagnosing from scratch

---

## Decision Tree — what actually needs tagging

```
├─ Canonical render-mode signal (e.g. page_render_mode) →
│   MUST ride on every page_view hit, not fire as a separate one-off event.
│   Implement as a Field to Set on the base GA4 config tag (Google Tag),
│   sourced from a dataLayer value pushed via a plain inline script placed
│   BEFORE the GTM container snippet in <head> — never from a React/Vue
│   useEffect or any post-hydration client code. See Pitfall 1 below for
│   why this distinction is load-bearing, not stylistic.
│
├─ SPA baseline, historical (SPA no longer running) →
│   No retroactive tag needed. The pre-migration date range in the same
│   GA4 property/BigQuery dataset IS the SPA baseline. Segment by
│   event_date (or a fixed migration-date cutoff), not by a render-mode
│   value, since historical events never carried one.
│
├─ SPA baseline, concurrent (SPA and MPA both live, e.g. staged rollout) →
│   Both must push the same canonical signal with different values
│   ("spa" / "mpa"), via the same Field-to-Set pattern, so a single
│   date-range query can segment cleanly by render mode instead of by URL
│   pattern guessing.
│
├─ Page-to-page drop-off itself →
│   No new custom event needed. GA4's automatic page_view already carries
│   session_id, page_location, landing_page, and event_timestamp — enough
│   to reconstruct per-session page sequences. The only requirement is
│   that page_render_mode/equivalent rides along on those same page_view
│   hits (see first branch above).
│
└─ Engagement-depth signal (e.g. scroll_depth) →
    Secondary signal, not required for page-to-page drop-off, but useful
    for within-page engagement comparison. If using GTM's built-in Scroll
    Depth trigger, confirm you're not also running redundant custom JS
    scroll-tracking code that nothing in GTM actually listens to — see
    Pitfall 2.
```

---

## Funnel-Readiness Gate — run before trusting any drop-off comparison

| # | Check | Requirement | Status |
|---|---|---|---|
| 1 | Canonical signal present on every page_view | Confirmed via GA4 DebugView or a direct BigQuery query — not assumed from the code looking correct | — |
| 2 | Signal timing verified | Pushed before the GTM container snippet initializes, confirmed the value isn't sometimes missing on the very first hit of a session | — |
| 3 | GA4 custom dimension registered | The signal is queryable in the GA4 UI (Admin > Custom definitions), not just present in BigQuery | — |
| 4 | SPA baseline scope confirmed | Historical-cutoff or concurrent-tag approach explicitly chosen (see Decision Tree), not assumed | — |
| 5 | Funnel steps defined | The actual page sequence being measured is written down (e.g. Home → Services → Contact), not "every route" | — |
| 6 | Bot/low-quality traffic filtered consistently | Same filter applied to both the SPA baseline period and the MPA comparison period | — |
| 7 | Sample size sanity-checked | Traffic volume in both periods is large enough that a percentage-point difference isn't noise — state the actual session counts before concluding anything | — |
| 8 | Click-trigger tags verified against the real codebase | For every conversion/intent click tag feeding the funnel (booking CTA, template CTA, etc.), the trigger's match condition (class/ID/text/URL) confirmed to exist in the actual live source, not just present as a configured trigger in GTM | — |

Cannot present a funnel comparison with blank rows — each is "done" or "deferred: <reason>".

---

## How to actually run the analysis, once data is flowing

### Option A — GA4 UI, Path Exploration
1. Explore > Path exploration > starting point = the funnel's first page (or "Session start" for a fully open-ended path)
2. Add a comparison: `page_render_mode` (or your equivalent custom dimension) = `mpa` vs a second comparison card for the historical/concurrent SPA scope
3. Read the branching tree — the page where the "drop off"/session-end node has the highest share at each step is your drop-off point, compared side by side

### Option B — GA4 UI, Funnel Exploration (better for a fixed, known page sequence)
1. Explore > Funnel exploration > define each step as an explicit page (`page_location` contains `/step-path`)
2. Set "Show elapsed time" on to also catch time-based drop-off, not just count-based
3. Apply the same render-mode/date-range comparison as above per step

### Option C — BigQuery, session-level SQL (most control, needed for the Gold-layer pattern)
```sql
-- Per-session page sequence with drop-off (exit) page identified,
-- segmented by the canonical render-mode signal.
WITH session_pages AS (
  SELECT
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'session_id') AS session_id,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'page_render_mode') AS page_render_mode,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'page_location') AS page_location,
    event_timestamp,
    ROW_NUMBER() OVER (
      PARTITION BY user_pseudo_id, (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'session_id')
      ORDER BY event_timestamp DESC
    ) AS rn_from_exit
  FROM `PROJECT.DATASET.events_*`
  WHERE event_name = 'page_view'
    AND _TABLE_SUFFIX BETWEEN 'YYYYMMDD' AND 'YYYYMMDD'
)
SELECT
  page_render_mode,
  page_location AS exit_page,
  COUNT(DISTINCT session_id) AS sessions_exited_here
FROM session_pages
WHERE rn_from_exit = 1
GROUP BY page_render_mode, exit_page
ORDER BY page_render_mode, sessions_exited_here DESC;
```
Dry-run this first (per the `bigquery-gold` skill's cost gate) and confirm `page_render_mode` actually appears as a populated value before trusting the output — an empty/null column here means Gate check #1 above was never really satisfied.

---

## Pitfalls found building this pattern for real (MPA-web-clone-v2, 2026-09)

**Pitfall 1 — dataLayer push timing race, silently drops the signal on some hits.**
The canonical signal was pushed via a React `useEffect` in a component mounted in the root layout, while the GTM container script used Next.js's `strategy="afterInteractive"`. Both fire in roughly the same post-hydration window with no guaranteed order — meaning the base GA4 config tag's own automatic `page_view` could fire before the custom signal ever reached `dataLayer`, silently sending that hit with no render-mode value at all. Fix: push the canonical signal via a plain synchronous inline script placed in `<head>` *before* the GTM container's own script tag, not from any framework lifecycle hook. This guarantees the value exists in `dataLayer` before GTM initializes, on every single page load (which is every navigation, in a true MPA).

**Pitfall 2 — a tag can be "firing correctly" and still be reading the wrong source.**
A `scroll_depth` GA4 event tag was confirmed firing in GTM Preview and treated as validated. It later turned out its trigger was GTM's own **built-in "Scroll Depth" trigger type** (GTM's native scroll listener, firing on its own internal `gtm.scrollDepth` event) — completely disconnected from this project's actual custom JS scroll-tracking code, which pushed its own `scroll_depth` event to `dataLayer` that nothing in GTM was ever listening for. The real data reaching GA4 was correct by coincidence (GTM's native tracking is a reasonable substitute), but the custom application code was dead weight the whole time. Check the trigger's **type**, not just its name or whether it fires, before assuming a custom event pipeline is the one actually feeding a tag.

**Pitfall 3 — a working tag can silently send data under the wrong parameter name, and it's invisible until you try to register a custom dimension.**
The same `scroll_depth` tag's Event Parameter field was set to `percent_scrolled` instead of the intended `scroll_depth_threshold`. `percent_scrolled` is the event parameter that populates GA4's built-in "Percent scrolled" dimension (`percentScrolled` in the Data API), the one Enhanced Measurement's scroll event fills ([Data API dimensions](https://developers.google.com/analytics/devguides/reporting/data/v1/api-schema), read 2026-12-01). It was not on the reserved-name lists in [Event naming rules](https://support.google.com/analytics/answer/13316687) or the [Measurement Protocol reference](https://developers.google.com/analytics/devguides/collection/protocol/ga4/reference#reserved_names) on that date; the first page says its list is not exhaustive. So real values were reaching GA4 the whole time — just filed under GA4's native parameter name instead of a distinct custom one. This was invisible in GTM Preview (the tag fires, the value looks right) and invisible in GA4's standard reports. It only surfaced when trying to register a custom dimension for `scroll_depth_threshold` and finding GA4's own parameter picker had never heard of it. **Fast diagnostic for this whole pitfall class:** GA4 Admin > Custom definitions > Create custom dimension > Event parameter picker only lists parameters GA4 has actually received. If your intended parameter name isn't there, the data either never arrived or arrived under a different name — search both possibilities before assuming the pipeline is broken.

**Pitfall 4 — a click trigger can be built against a DOM structure that was never actually implemented.**
A `portfolio_click` tag existed with a trigger of type "Click - All Elements," condition "Click Classes contains portfolio." It looked complete in GTM — real tag, real trigger, real GA4 event name. A full codebase search for any element with a CSS class containing the substring "portfolio" found zero matches, anywhere. The trigger could never fire; not a "not clicked during this test" gap, a structurally dead tag from the moment it was created — likely built against an assumed element (a "View Portfolio" button, a specific card class) that was renamed, never built, or belonged to an earlier draft of the page. **Fast diagnostic:** for any Click-trigger tag, grep the actual live codebase for the literal class/ID/text string the trigger matches on, before trusting that "the tag exists in GTM" means "the tag can ever fire." A tag firing zero times in GTM Preview is ambiguous (not clicked vs. can't ever match); a codebase search resolves it definitively.

---

## What NOT to do
- Do not treat "GTM Preview shows the tag fired" as proof the tag is reading the source you think it is — check the trigger type and the exact Event Parameter names, not just fire/no-fire
- Do not push a canonical cross-page signal from application-framework lifecycle code (`useEffect`, `mounted()`, etc.) if it needs to be present before the GTM container's own automatic hits — use a plain inline script before the container snippet
- Do not assume a "historical SPA baseline" needs a retroactive tag — if the SPA already sent real traffic to the same property, the pre-migration date range already is the baseline
- Do not build a Funnel/Path Exploration or BigQuery query before confirming the segmenting dimension is actually populated (Gate check #1) — a clean-looking report built on an empty dimension will confidently show nothing

---

## Method Reference

| Technique | Serves | Source |
|---|---|---|
| Canonical signal as a Field to Set on the base config tag | Guarantees the signal rides on every automatic `page_view`, not just a manually-fired custom event | Google Tag Manager / GA4 configuration documentation |
| Inline script before the container snippet, not framework lifecycle code | Removes the race condition between the signal push and the container's own initialization | Google `dataLayer` documentation; this skill's sibling `gtm-datalayer` skill |
| GA4 Path Exploration / Funnel Exploration | Purpose-built GA4 UI reports for exactly this question, no BigQuery required for a first pass | Google Analytics 4 Explorations documentation |
| Session-level `ROW_NUMBER() ... ORDER BY event_timestamp DESC` in BigQuery | Reconstructs each session's actual exit page from raw export data | GA4 BigQuery Export schema documentation |
| Checking GA4's own Custom Dimension parameter picker as a diagnostic | Fast, no-query way to confirm whether a parameter has ever actually reached GA4, and under what name | Observed working pattern, this project |

Sources:
- [GA4 BigQuery Export schema documentation](https://support.google.com/analytics/answer/7029846)
- [Analytics 4 Explorations (Path/Funnel) documentation](https://support.google.com/analytics/answer/9317498)
- [Google Tag Manager dataLayer documentation](https://developers.google.com/tag-platform/tag-manager/datalayer)

---

## Note
Built from a real, first-time build of this exact pattern on `MPA-web-clone-v2` (anthonychilaka.com), an SPA-to-MPA portfolio-site migration. All four pitfalls above were genuinely hit and fixed during that build, not hypothetical. Project-specific names (container ID, table names) were replaced with placeholders — confirm your own project's actual values via this skill's Activation Protocol rather than assuming they match.
