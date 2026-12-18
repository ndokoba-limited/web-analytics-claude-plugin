---
name: gtm-datalayer
description: GTM dataLayer implementation and validation — dataLayer.push() timing/syntax, canonical experiment/build-variant signals, scroll-depth and custom events, GTM Preview validation before deploy. Use when wiring analytics into a new page, debugging a GTM/dataLayer issue, or validating a GTM/GA4 tracking gate before deploy, creating a GA4 property and web stream (Admin setup notes), or testing a consent banner with a real container on localhost (7-test sequence).
---

# GTM DataLayer Skill

## Purpose
Ensures every page correctly pushes your canonical tracking signals to `dataLayer`, verified via GTM Preview before any deploy — not just assumed to work because the container script loads.

Key fact this skill exists to protect: **in a true multi-page app (MPA), every navigation is a full page reload, not a persistent SPA session.** `dataLayer` resets on every navigation. Any variable that needs to persist across pages (an experiment flag, a build-variant signal, a user segment) must be explicitly re-pushed on every single page load, not assumed to carry over from a prior page.

Scope: the rules below are for an MPA. They do not cover SPA tracking (route-change or virtual page view events). For the SPA baseline and the SPA versus MPA comparison, use mpa-funnel-analysis.

---

## Activation Protocol (run before any GTM/dataLayer work)
1. Check your project's own tracking plan/blueprint for what signals actually need to be present on each page
2. Check your project's own troubleshooting log for any previously-deferred GTM/dataLayer validation items
3. Confirm the container ID and measurement ID actually deployed match what you expect — don't assume from memory or an old screenshot

---

## Decision Tree — when/where each dataLayer event gets pushed
```
├─ A canonical experiment/build-variant signal (if your project has one) →
│   push BEFORE the GTM container snippet loads, in <head>, so Tag Manager
│   has it at container init — pushing after container load queues it,
│   doesn't guarantee it's read first
├─ page_view → fires via GTM's default trigger on a real full page load in
│   an MPA; still push explicitly on every page load to guarantee any
│   companion signal (like the experiment flag above) rides along
├─ Scroll depth or similar engagement events → Intersection Observer or
│   scroll listener, discrete event per threshold, same implementation
│   across every page it's needed on
└─ Any new custom event → dataLayer.push({event: 'name', ...params}), event
    name lowercase, parameter names snake_case, must exactly match the GTM
    Custom Event trigger name (case-sensitive)
```

---

## GTM/DataLayer Gate — run before tracking is considered validated

| # | Check | Requirement | Status |
|---|---|---|---|
| 1 | Canonical signal push timing | Pushed before the GTM container script tag, not after (if your project has one) | — |
| 2 | Canonical signal value | Correct, consistent value on every relevant route, never omitted | — |
| 3 | Re-declared per page | In a true MPA, `dataLayer` resets on every navigation — confirm every page's own script does its own push, not relying on a value set on a prior page | — |
| 4 | Naming consistency | Same variable name used identically across all pages, never a mixed variant | — |
| 5 | `dataLayer` never overwritten | Only `dataLayer.push()` used — grep for any `window.dataLayer =` reassignment | — |
| 6 | Engagement events fire | Scroll-depth or equivalent events actually reach `dataLayer` on real pages, confirmed via GTM Preview, not just confirming the script loads | — |
| 7 | GTM Preview run | Connected to a real preview/staging URL, `page_view` and custom events observed firing with correct parameters | — |
| 8 | Custom dimension registration (optional) | Any custom parameter registered in GA4 Admin if GA4 UI/Explore reporting on it is ever needed | — |
| 9 | Hit-level check for click events | Each new event's hit card in the G- tab shows the expected ep.* values, page_render_mode and tt, not only a fired tag in the container tab | — |

Cannot mark tracking validated with blank rows — each is "done" or "deferred: <reason>".

---

## What NOT to do (per Google's own dataLayer guidance)
- Do not overwrite `window.dataLayer` after initialization — always `push()`
- Do not assume a variable persists across page loads in a true MPA the way it might in an SPA — full page reload means full `dataLayer` reset, re-push every time
- Do not treat "GTM container script returns HTTP 200" as proof events are firing — that only confirms the script loaded, not that any event reached `dataLayer`
- Do not use inconsistent casing or naming for the same variable across pages
- Do not leave a RegEx Table on its defaults when it is used as a lookup: untick Full Matches Only and the replace option first, then read the value in the Variables tab
- Do not Submit or publish a container to test: Preview runs the draft

---

## Method Reference

| Technique | Serves | Source |
|---|---|---|
| Push a canonical signal before the container snippet | Guarantees Tag Manager has it at container init, not queued after | Google dataLayer documentation |
| snake_case parameters, lowercase event names | GA4 naming convention alignment | Google GA4 event parameters docs |
| Re-declare persistent variables on every page | MPA full-reload resets `dataLayer`; SPA persistence assumptions don't carry over | Google dataLayer documentation (multi-page guidance) |
| GTM Preview mode before every deploy | Only way to confirm real event firing, not just script reachability | Google Tag Manager documentation |

Sources:
- [Google Tag Manager dataLayer documentation](https://developers.google.com/tag-platform/tag-manager/datalayer)
- [GA4 event parameters documentation](https://developers.google.com/analytics/devguides/collection/ga4/event-parameters)
- [GA4 BigQuery Export documentation](https://support.google.com/analytics/answer/9358801)

---

## GA4 Admin setup notes (read on live GA4 screens and Google's pages, 2026-10-16)
No other skill covers GA4 Admin clicks. Check each against the live screen before telling the owner to click; Admin labels change.
- **Create a property in an existing account:** Admin, Create, Property. Four stages: Property creation (name, reporting time zone, currency; editable later), Business details (industry category, business size), Business objectives (Google recommends at most two), Data collection (Web, Android app, iOS app, or Skip for now). Create has no Terms prompt for an existing account (observed). Source: support.google.com/analytics/answer/9304153.
- **Web stream form:** https:// dropdown plus domain, stream name, an Enhanced measurement master switch with a gear for the individual events. Page views stays on whatever else is switched off (observed: only "Page views" shown as measuring). Decide each extra event against the site's Privacy table first; Scrolls duplicates a custom scroll_depth event. Whether Scrolls fires at about 90 percent is from a third-party guide, not Google (unverified).
- **Account details page:** Account Name, Country of Business (no Google page found describing what it affects; Data Processing Terms depend on where the business is established), four data sharing settings, Data Processing Terms acceptance. Data sharing: "Google products & services" makes Google an independent controller (Google's data sharing page); "Modeling contributions & business insights" is needed only for benchmarking (stated), predictive metrics and data-driven attribution mention it as a benefit (not a requirement); "Technical support" lets Google staff access data; "Recommendations for your business" shares account usage and users. Source: support.google.com/analytics/answer/1011397.
- **DPA administration page** (Account details, Manage DPA details): a legal entity and a primary contact (name, email, mailing address required) can be recorded there; acceptance itself is on Account details, not that page.
- **Where things are:** Data retention, Data filters (Internal Traffic filter shows state Testing or Active), BigQuery links under Product links (daily and streaming export choices, 1 million events a day limit shown), Custom definitions under Data display.
- **Navigation trap:** a guessed Admin URL can silently redirect to the Home report and the page text then shows the previous page. Click through the left navigation and screenshot to confirm the page.
- **Browser automation:** read-only review of Admin is safe with Claude in Chrome; never click Save on a settings panel opened only to read it.

---

## Localhost consent and GA4 test sequence (proven on ndokoba-web-v1, 2026-10-16)
Run this before any deploy of a site with a consent banner, once the real GTM container and GA4 property exist. A throwaway container ID cannot prove tests 3 to 7: without real tags nothing reaches GA4 and nothing rewrites cookies. Serve the static build (`npx serve out`), not dev mode. The container stays unpublished: GTM Preview runs the draft.

Setup rules
- GTM Preview (Tag Assistant) in a private window. On the owner's machine it has not connected from a regular session.
- Private windows share one session until all are closed. Close every private window between tests that need a clean state (no consent choice, no internal flag, no cookies).
- Flag the browser as internal only where a test needs it (`?internal=1` in the Preview URL). It is stored per browser and per site.
- Hit details: in Tag Assistant, select the G- ID in the top bar, pick the event in the left column, then Hits Sent and the hit card. The Data Layer tab shows the dataLayer, not what was sent. The Google tag's page_view sits under Initialization, not Container Loaded. Saved as PDF, the hit reads with `pdftotext -layout`; columns come out jumbled, so match values to rows by order.

| # | Test | Where | Pass when |
|---|---|---|---|
| 1 | First visit, no choice | Any browser, storage cleared | Banner shows; no GTM script, no Google requests, no cookies; dataLayer holds only the head-script push |
| 2 | Reject | Same | Choice stored as rejected; scroll to the bottom; still no GTM, no Google requests, no cookies, on a second page too |
| 3 | Accept, flagged (Preview, `?internal=1`) | Private window | Messages with the canonical signal and traffic_type come before Consent Initialization and Initialization; Google tag fires once; scroll events fire once per threshold; hits to the G- ID carry `ep.<signal>`, `epn.<threshold param>` and `tt` = internal; no name or email in any hit |
| 4 | Cookies after Accept | DevTools, Application, Cookies and Local storage | `_ga` and `_ga_<measurement id without G->` present; note real expiry (Chrome caps at 400 days, not Google's 2-year default); local storage holds the consent record and, if flagged, the internal flag |
| 5 | GA4 DebugView | GA4 Admin, DebugView (read-only) | Events listed with the custom parameters and their values; Realtime shows location level; use this to fill the Privacy "what we receive" list, not assumptions |
| 6 | Accept, not flagged | All private windows closed first | One head-script message only; the page_view hit has no `tt` row at all (an unset Data Layer Variable is left off, so no default value is needed) |
| 7 | Withdrawal | Same window as 6, Accept first | Footer cookie settings, Reject, page reloads, refresh the DevTools cookie list: only `__TAG_ASSISTANT` (Preview's own) remains |

Withdrawal lesson (test 7 failed first time). Deleting `_ga` and `_ga_<id>` and then reloading was not enough: GA4 was still running on that page and rewrote `_ga_<id>` while it unloaded (new value, later expiry), and after the reload nothing removed it. What worked: keep delete-and-reload on Reject, and also delete the analytics cookies on every page load where the stored choice is "rejected". GTM never loads on those pages, so the cookies stay gone. The timing explanation is an inference from the changed cookie value, not from Google's docs.

Other findings from the same run
- Put shared tag parameters (canonical signal, traffic_type) in a "Google Tag: Event Settings" variable and attach it to the Google tag and to every GA4 Event tag. Google: shared event settings apply only to the tag they are on.
- The Google tag trigger is "Initialization - All Pages" (Google's Tag Manager help).
- Console noise in the Preview window: "Slow network ... Fallback font" lines come from Tag Assistant's badge frame, not the site.

---

## Click events built in GTM, no site code (proven on ndokoba-web-v1, 2026-12-17)
Use when a link click (email, phone, WhatsApp, booking) must become a GA4 event without touching the site. Menu names below come from what was seen on screen in that session, not from Google's documentation.

Build order, all in the draft workspace:
1. Variables, Configure: enable the built-in Click URL and Click Text.
2. A RegEx Table variable on Click URL that returns a short label (email, phone, whatsapp).
3. A trigger of type Click - Just Links, set to Some Link Clicks, with a condition on Click URL.
4. A GA4 Event tag using the container's own Google tag Measurement ID, with that trigger.

Rules and traps found:
- Trigger operator: a pattern with `|` or `^` needs **matches RegEx**. **contains** reads it as literal text and never fires. Plain text such as a domain path uses **contains**.
- Do not name an event `click`: GA4's own outbound click uses it.
- RegEx Table, Advanced Settings: **Full Matches Only** is ticked by default. With it ticked, a prefix pattern such as `^mailto:` never matches a full URL and the variable returns `undefined`. Untick it.
- RegEx Table, **Enable Capture Groups and Replace Functionality**: when ticked, a partial match replaces only the matched part and keeps the rest of the input. In the ndokoba test the WhatsApp link came out as the whole URL with "whatsapp" swapped in. That cause is inferred from the result, not from Google's documentation. For a lookup that should return a label, untick it. Keep Ignore Case ticked.
- A lookup returning `undefined` in the Variables tab means no row matched. Check this before trusting the tag.
- Shared settings: a new GA4 Event tag has **Event Settings Variable** set to None. Set it to the shared variable (here {{Event Settings - GA4 shared}}, holding page_render_mode and traffic_type) on every event tag. The field sits under Event Parameters and shows only in edit mode, not in the read view. The tag showing "Google tag found in this container" does not attach it. After attaching, the hit carried ep.page_render_mode and tt. The hit before attaching was not observed.
- Parameter values: a custom page_path parameter did not appear as its own ep.page_path row on the hits. The path was sent as dp. Cause not checked.

## Reading what was sent (Tag Assistant)
- The tab for the container (GTM-...) shows which tags fired and what each variable held. Its Hits Sent tab saying "No hits were sent by this tag" is not a failure.
- The tab for the destination (G-...) lists the hits actually sent to GA4. Open a hit card and check ep.* parameters, tt (internal flag) and dp (page path).
- Preview hits are real hits. They go to google-analytics.com/g/collect with _dbg=1. They reach the GA4 property as debug traffic. With the flag set (?internal=1) they carry tt=internal and, while the Internal Traffic filter is in Testing, they stay in the data with a test label. GA4 may list the new events within about 24 hours before any publish.
- Preview shows "Not Connected" at the top when the link to the site tab has dropped. Clicks made then are not recorded. Start a new Preview and wait for "Connected" before clicking.
- A tel: link on a laptop does nothing, but the Link Click still fires. WhatsApp and booking links open a new tab: close it, send no message, book no slot.
- Preview runs the unsubmitted draft. Do not Submit to test.

---

## Note
Genericized from a project-specific build (an SPA-to-MPA site migration that used `page_render_mode: 'mpa'` as its canonical signal). That example is illustrative only — substitute whatever canonical tracking signal your own project actually uses.
