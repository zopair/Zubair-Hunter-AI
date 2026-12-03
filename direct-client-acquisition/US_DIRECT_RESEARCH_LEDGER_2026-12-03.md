# US Direct Demand — research ledger, 2026-12-03

Method: public read-only capture. Reddit communities were paged through their /new listings (no login) until posts older than 2026-11-26 appeared; every candidate post was then opened in full via its permalink. Hacker News was searched through its public Algolia API. Search engines were tried for discovery but returned almost no recent Reddit posts, so engine hits were not used as evidence for anything.

## Source-by-source

| # | Source | Coverage achieved | Raw posts | Qualified | Excluded / notes | Next useful query |
|---|---|---|---|---|---|---|
| 1 | r/forhire /new (all flairs) | Full, 2026-11-26 → 12-03 (11 pages) | 84 | 0 | ~26 buyer posts; all outside our 4 categories (VA, social media, writers, designers, voice, label design, HR) | Repeat daily; our categories appear there in bursts |
| 2 | r/slavelabour /new | Full, 2026-11-26 → 12-03 (5 pages) | 43 | 1 | 1 qualified (US-DD-2026-12-03-01); 1 excluded (commission-only HubSpot sales) | Repeat daily; highest signal-per-post of any source |
| 3 | r/excel /new | Full, 2026-11-26 → 12-03 (4 pages) | 40 | 0 | 2 Class-D inferred needs retained separately; all other posts are free-help questions | Weekly sweep for "willing to pay" phrasing only |
| 4 | r/wordpress /new | Full, 2026-11-26 → 12-03 (4 pages) | 32 | 0 | Support questions, no hire intent found | Weekly sweep |
| 5 | r/shopify /new | Full, 2026-11-26 → 12-03 (3 pages) | 36 | 0 | Merchant support questions; none asked to hire | Weekly sweep |
| 6 | r/smallbusiness /new | Full, 2026-11-26 → 12-03 (17 pages) | 172 | 0 | 1 excluded (Montreal, advice-seeking); rest are discussion posts | Low yield for demand; drop to weekly |
| 7 | r/googlesheets /new | Partial (2 pages, back to ~11-19) | ~19 | 0 | Free-help community, same profile as r/excel | Merge with r/excel sweep |
| 8 | r/Entrepreneur /new | Partial (2 pages, back to ~11-17) | ~20 | 0 | Discussion/promotion posts | Drop unless other sources dry up |
| 9 | r/bookkeeping /new | Partial (2 pages, back to ~11-14) | ~18 | 0 | Practitioner Q&A | Drop |
| 10 | r/ecommerce /new | Partial (2 of ~4 pages; one fetch failed) | ~14 | 0 | — | Re-run fully next pass |
| 11 | HN "Ask HN: Freelancer? Seeking freelancer? (December 2026)" via Algolia API | Full thread (26 comments) | 26 | 0 | No Excel/WordPress/Shopify/automation requests in thread | Check the January 2027 thread when posted |
| 12 | Web search (site:reddit.com + service queries, after 2026-11-20) | 6 queries | ~40 results | 0 | Search engine surfaces almost no recent Reddit posts; job-aggregator spam instead (getfreelancer, remotenex, wfhbeacon — scraped listing sites, not original buyers) | Not useful for this brief |

## Blocked sources (free/no-account rule)

- Facebook Groups: content requires login. Not searched.
- LinkedIn: posts require login. Not searched.
- X/Twitter: search requires login. Not searched.
- Reddit search API (search.json): timed out on every attempt (6 tries), so discovery used full /new paging instead — which is actually more complete.

## Stop rule applied

r/smallbusiness and r/excel produced zero qualified posts across two independent passes (listing capture + keyword filter), matching the brief's stop condition for those query families. r/slavelabour and r/forhire remain the two sources worth re-running daily.

## Totals

- Unique raw posts captured: **478**
- Opened in full and checked against the qualification standard: all 31 buyer-flavored posts ([Hiring]/[TASK]/hire-intent phrasing)
- Qualified explicit buyer requests in our categories: **1** (budget stated, posted within 24h, open)
- Class-D inferred needs retained separately (never to be labeled as requests): 2
- Nothing was posted, sent, or created. No accounts exist.

Prepared by Aly's Instinct agent, 2026-12-03.
