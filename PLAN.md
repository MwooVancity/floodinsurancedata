# PLAN: floodinsurancedata.com
Money first, inside truth and Google's rules. Rules: CLAUDE.md. History: git, state/reviews/. Full old plan, nothing deleted: docs/PLAN-archive-2026-11-29.md (ChatGPT rounds, edge cases, papers, guides, backlinks, zonemap watch).

## Goal and scoreboard
Most helpful flood page per US place. $1,500/month by 2027-11 (50,000 pageviews at $30 RPM, an unverified outside figure). Links are the lever.
- GSC 28 d to 11-27: 33 clicks, 7,870 impressions, CTR 0.4%, position 51.3 (to 11-19: 23, 4,480, 45.9).
- Ads OFF since 11-25 (owner); re-on: tools/tools_flags.json "ads": "all" + ship. Adsterra to 11-25: 0 flood impressions.

## Next
1. WAITING 2026-12-01: Actions reset. Re-enable 5 workflows (deploy, publish-counties, watch, refresh-data, map-status; `gh workflow enable`). Then Flood Map Age pull and $572 median check via tools/cloud_run.py. Move pull_mapstatus.py to msc.fema.gov first (LOMA layer 2).
2. WAITING 2026-12-03: read GSC and AdSense Sites list ("Getting ready" on 11-24; other 3 sites rejected "Low value content"). Do not re-apply or touch pages while pending. Ad retest needs page-speed check first.
3. WAITING 2026-12-04: Template batch, one release: county title tail cut (keep "flood zone map and flood insurance", unique, log old titles; judge 28 d),
   M1 meta "pay a premium, before fees, below FEMA's full-risk premium" (build_page.py, build_site.py), 5 truth-audit minors, ZIP page build-time answer, /data/ and /guides/ lines, privacy page drop Adsterra, Damage Over Coverage sentence split, state "How risky?" county count.
4. WAITING 2026-12-09: top-3 compare per keyword group. 12-12: NFIP authorization; if lapsed set `start` to [].

## Checkpoints
- 12-15 2+ referring domains; 01-15 5+; 03-01 15+. 01-20 review weakest 20% of counties (keep, no noindex).
- 01-04 unfreeze counties only if 5+ county pages have US non-brand impressions, 3+ top 30, 1+ click; cap 25 new pages/day. 01-05 .git size (1 GB: move built pages to a branch).
- 01-08 zone pages position 15; 01-29 /flood-zone-map/ 200+ impressions; 02-01 claims page 1 link or 100 impressions; 02-03 continue/consolidate/stop.

## Guides
New guide only when a live one shows GSC impressions. No new research papers. Queue and cuts: archive.

## Owner only
Decisions, sends, money, identity. Outreach #2 (UF/IFAS Hillsborough, state/outreach/pitches.md) text approval. Price Gap paper to index. B2B county report go/no-go. Whether "Is my quote or renewal normal here?" headings stay. GA internal-traffic mark. AdSense actions. Actions spend limit or public repo.

## Backlinks
One email per org ever, one live-read figure, tools/outreach_gate.py on send day, max 2 review passes, no paid links or swaps.

## Reference
- Datasets: NFIP Policies v3, Claims v3 (98/99 out), NRI, Disaster Declarations, Housing Assistance Owners (flood only), Community Status Book, IA Multiple-Loss, NOAA Sea Level, FEMA NFHL. Cut on purpose: card_spec.py.
- Address tool: never compute or store a zone; show FEMA's live answer as returned.
- Rules: one example is no rule; `recheck` re-reads live text; unreachable sources: state/manual-rule-read.json.
- S12: review.flags() pages need own PASS. `hater.py prep <round> <pages> --light`, `record`, `carry`.
- Nightly zonemap watch: repo MwooVancity/flood-lookup-watch (actions_check W1-W4).
- Never in copy: open vs closed claims; "denied"; period or base left out; AI-citation promise; IndexNow as indexing proof; premium estimate or rise.
- Paper harms H1-H16, edges E1-E31: `git show 0853000a2:PLAN.md`.
