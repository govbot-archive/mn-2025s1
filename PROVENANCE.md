# Provenance: Minnesota 2025, First Special Session

This repo is the archive of one finished legislative session: **Minnesota 2025, First Special Session**
(OpenStates session id `2025s1`, 2025-06-08 to 2025-12-31). It holds only that session's folder:

    country:us/state:mn/sessions/2025s1/

| | |
|---|---|
| Bills | 48 |
| Bills with roll-call votes | 16 |
| Roll-call votes | 50 |
| Bills with extracted text | 47 |
| Checked against | OpenStates' API (2026-11-28): 48 bills, every one here. Votes not compared (no OpenStates export of this session); this repo has 50 |
| Scraped | run [47568576251](https://github.com/govbot-archive/mn-2025s1-scraper/actions/runs/47568576251), 2026-12-05, on Govbot's home runner (Ida): OpenStates' `mn` scraper, `bills` |
| Raw scrape | [`govbot-archive/mn-2025s1-scraper`](https://github.com/govbot-archive/mn-2025s1-scraper) @ [`1ef1a346`](https://github.com/govbot-archive/mn-2025s1-scraper/tree/1ef1a346c17866030536330ebe242017d6f4d23d) |
| Formatted | run [47568768365](https://github.com/govbot-archive/mn-2025s1/actions/runs/47568768365), Govbot's formatter (`actions/format`) at [`ced6dd05`](https://github.com/chihacknight/govbot/tree/ced6dd05796e185874487ecc8e3f12b2cf08d2f9) |
| Moved here | 2026-12-06: this repo from `govbot-data/mn-2025s1`, the scraper repo from `govbot-openstates-scrapers/mn-2025s1-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#430](https://github.com/chihacknight/govbot/pull/430)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/mn-2025s1-scraper` and `govbot-data/mn-2025s1`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2026-12-05 throughout.
- The extract-text workflow then downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
