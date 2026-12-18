# Architecture

This plugin is five Claude skills. It has no scripts and no runtime: each skill is a `SKILL.md` that Claude loads when the task matches, and that tells Claude what to read first, which path to take, and which checks must pass before a result is trusted. This page shows where each skill sits in the path from a web page to a number you can trust.

## Where each skill sits

```mermaid
flowchart LR
    subgraph build [Page build]
        SEO["seo-geo<br/>schema, metadata, crawler rules"]
        PAGE["Site page"]
    end
    subgraph collect [Collection]
        DL["dataLayer<br/>pushed before GTM loads"]
        GTM["GTM container"]
        GA4["GA4 hits"]
    end
    subgraph store [Storage and analysis]
        EXP["GA4 BigQuery export"]
        BQ["Bronze, Silver, Gold"]
        FUN["Funnel drop-off<br/>by page and render mode"]
    end
    subgraph watch [Monitoring]
        N8N["n8n checks"]
        ALERT["Telegram and email alerts"]
        HC["Healthchecks.io heartbeat"]
    end

    SEO --> PAGE
    PAGE --> DL --> GTM --> GA4 --> EXP --> BQ --> FUN
    PAGE -. "uptime check" .-> N8N
    N8N --> ALERT
    N8N --> HC

    GTMS(["gtm-datalayer"]) -.-> DL
    GTMS -.-> GTM
    BQS(["bigquery-gold"]) -.-> BQ
    FUNS(["mpa-funnel-analysis"]) -.-> FUN
    N8NS(["n8n-uptime-monitoring"]) -.-> N8N
```

Solid arrows are the data path. Dotted lines mark the skill that guards each stage.

| Skill | Stage it guards | Gate rows |
|---|---|---|
| `seo-geo` | A page is crawlable and readable by search and AI answer engines before it is marked complete | see skill |
| `gtm-datalayer` | Events leave the page with the right names, timing and parameters, proven at the hit | 9 |
| `bigquery-gold` | Queries against the GA4 export use the live schema, a dry run and the right layer | 8 |
| `mpa-funnel-analysis` | A drop-off comparison is only presented when its inputs are checked | 8 |
| `n8n-uptime-monitoring` | A monitoring check is only called live after a deliberate failure test | 10 |

## The shape every skill shares

Each `SKILL.md` follows the same five parts, so Claude behaves the same way across all five:

1. **Activation protocol.** What to read before any work starts: the project's own plan, its troubleshooting log, and the live IDs. This stops a skill from working from memory or from another project's names.
2. **Decision tree.** One path per situation, such as which BigQuery layer to query or whether a source needs a polling check or can relay its own failure signal.
3. **Gate.** A table of checks. A result cannot be called validated while any row is blank. Each row is either "done" or "deferred" with a reason.
4. **What not to do.** The mistakes the skill exists to prevent, each tied to vendor documentation.
5. **Method reference.** Each technique with its reason and its source, so a reviewer can check the claim.

## Design decisions

- **Prove it at the hit, not the tag.** A tag firing in GTM Preview is the start of validation. The gate asks for the hit card in GA4 with the expected parameters. This is why a scroll event filed under the wrong parameter name for weeks was found only when a custom dimension could not be registered.
- **Push the canonical signal before GTM loads.** In a multi-page site `dataLayer` resets on every navigation, so the render-mode signal is pushed by a plain inline script in `<head>`, ahead of the container. A framework lifecycle hook raced the container and silently dropped the value on some hits.
- **Check the trigger type, not only its name.** A tag can fire from GTM's built-in trigger while the custom code beside it is dead.
- **Check that a click trigger can ever match.** For every click tag, search the live source for the class, ID or text the trigger matches. A tag that never fires in Preview is ambiguous until you do.
- **Dry run before every query.** Bytes scanned are reported first, and a successful scheduled query is not trusted until its row count is checked.
- **One notify path.** Every monitoring check routes through one shared Telegram and email sub-workflow. A per-job heartbeat is kept apart from the monitor's own heartbeat, so a workflow that silently becomes inactive is still caught.
- **Relay a native failure signal when one exists.** A direct HTTP check is built only for a source with no signal of its own.

## Where the skills depend on each other

- `mpa-funnel-analysis` assumes GTM, GA4 and the BigQuery export are already in place, and sends you to `bigquery-gold` to check them.
- `gtm-datalayer` covers multi-page sites only. For the single-page baseline and the comparison between the two, it sends you to `mpa-funnel-analysis`.
- `seo-geo` and `n8n-uptime-monitoring` stand alone and share only the gate convention.

## Limits

- The skills carry no project data. Where a skill needs your container ID, table names or plan, its activation protocol says to read them from your own project.
- The examples come from small, low-traffic sites. They show that tracking works, not what an audience looks like.
- Consent rules and law vary by country. This is not legal advice.
