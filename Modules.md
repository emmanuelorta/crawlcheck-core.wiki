# Modules

Each module is a reader: give it bytes, get back what the production scanner reads from the same bytes. None of them fetch, store, or score. Full API tables are in the [README](https://github.com/emmanuelorta/crawlcheck-core#readme).

## robots

`crawlerPolicy(txt, unreadable, path)` returns the per-agent policy for one robots.txt; `parseGroups`, `groupFor`, `pathAllowed`, `rootAllowed`, `shadowedGroups`, and the 92-agent `AGENTS` table are exported separately.

The defect worth knowing: a crawler obeys only its most specific group. Adding `User-agent: GPTBot / Allow: /` under a `User-agent: *` block that disallows `/wp-admin/` silently voids that disallow for GPTBot. `shadowedGroups()` lists each named group and the `*` rules it lost. Background: [how to block AI crawlers](https://crawlcheck.io/guides/how-to-block-ai-crawlers) · [user-agent group](https://crawlcheck.io/glossary#user-agent-group).

Deliberate limits (they match the service's readings exactly): `*` inside a rule path is stripped and prefix-matched, `$` anchors are not honoured, `Crawl-delay` and `Sitemap` are ignored. An empty or unreadable file is reported as `measured: false`, never as a policy.

## agents

`identifyBot`, `verifyBotIP`, `verifyLines`: token matching, IPv4/IPv6 range logic, and a three-state verdict (verified / forged / unverifiable) against a stored snapshot of the operator IP feeds. A claimed Googlebot from an address outside Google's published ranges is a forgery, not a bot.

## quotable

`quoteSignals(html)` and `quotable(html)` return the signals an answer engine is judged by: paragraphs, the lead, question headings, FAQ parity, quotable sentences. As of 0.5.0 the package returns `{ signals }` only. The thresholds, the section weight and the corpus figures those were set from live in the service.

## images

Alt text (missing vs empty is a different finding), pages with no images, format and priority observed but unscored, the row contract and the three-state verdict.

## surfaces

The Accept headers actually sent, one negotiation request and only one, soft-404 handling, and the wording of the agent-surface rows.

## jsonld

`ldGraphNodes`: the graph a page declares, including nodes buried in `@graph` and duplicates that share an `@id` (the same record twice, never two entities).

## rows

`tgt()` and `pctScore()`: the two helpers every report section is built from. The load-bearing idea is the third state — `ok: null` means *measured, not scored*, and an unmeasured component is never scored zero.
