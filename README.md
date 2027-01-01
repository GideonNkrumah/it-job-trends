# IT Job Market Tracker

[![daily snapshot](https://github.com/GideonNkrumah/it-job-trends/actions/workflows/daily.yml/badge.svg)](https://github.com/GideonNkrumah/it-job-trends/actions/workflows/daily.yml)

A small, fully automated data pipeline that answers one question every morning: **what is the IT job market actually hiring for right now?**

Three public sources, one snapshot a day, committed by a scheduled GitHub Action. No scraping, no fake data, no accounts.

| Source | What it contributes | Auth | Cadence |
| --- | --- | --- | --- |
| [Adzuna](https://developer.adzuna.com/) job search API | Live posting counts, salary samples and remote share for seven IT titles | free `app_id` + `app_key` | daily |
| [Hacker News](https://news.ycombinator.com/item?id=10313519) *Who is hiring?*, via [Algolia](https://hn.algolia.com/api) | Human-written job posts classified into IT tracks, plus tool mentions | none | continuously |
| [US Bureau of Labor Statistics](https://www.bls.gov/developers/) | Monthly JOLTS and CES figures for the information sector | none (v1 API) | monthly |

## Latest snapshot

<!-- BEGIN:GENERATED -->

_Updated **2027-01-01** · 42 snapshots collected · sources: Adzuna · Hacker News · US BLS_

### IT postings by title

_CA · postings from the last 30 days · 343 unique postings in the sample_

| Title | Postings | Median salary | Remote | Top employers |
| --- | ---: | ---: | ---: | --- |
| IT support | 1,552 | C$60,000 (n=19) | 12% | Broadstreet Properties LTD, Heritage Service Group Canada, Velocity Solutions, Techo-Bloc, iQmetrix |
| systems administrator | 1,532 | C$90,000 (n=26) | 8% | STACK IT Recruitment, Houle Electric Limited, Braze, Varite, Inc, Kastech Software Solutions Group |
| cloud engineer | 710 | C$142,400 (n=16) | 10% | Scotiabank, McKesson, Source Code, Deloitte, Celestica |
| data analyst | 533 | C$85,000 (n=23) | 14% | CYNET SYSTEMS, DeVry Greenhouses, Mercor, J M Group Inc, McGill University |
| network engineer | 475 | C$107,800 (n=16) | 14% | Charter Telecom, Diversified, LanceSoft Inc, FirstOntario Credit Union, Hire DigITalent |
| help desk | 263 | C$60,000 (n=11) | 14% | Techo-Bloc, Halton Healthcare, Amicis Global, Camis, ZTR |
| security analyst | 144 | C$98,600 (n=19) | 8% | General Dynamics Mission Systems - Canada, Google, TD Bank, Royal Bank of Canada, Kal Tire |

<svg xmlns="http://www.w3.org/2000/svg" width="760" height="238" viewBox="0 0 760 238" font-family="-apple-system,Segoe UI,Helvetica,Arial,sans-serif"><text x="0" y="22.8" font-size="12" fill="#57606a">IT support</text><rect x="220" y="6.0" width="464.0" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="691.0" y="22.8" font-size="12" fill="#57606a">1,552</text><text x="0" y="55.8" font-size="12" fill="#57606a">systems administrator</text><rect x="220" y="39.0" width="458.0" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="685.0" y="55.8" font-size="12" fill="#57606a">1,532</text><text x="0" y="88.8" font-size="12" fill="#57606a">cloud engineer</text><rect x="220" y="72.0" width="212.3" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="439.3" y="88.8" font-size="12" fill="#57606a">710</text><text x="0" y="121.8" font-size="12" fill="#57606a">data analyst</text><rect x="220" y="105.0" width="159.4" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="386.4" y="121.8" font-size="12" fill="#57606a">533</text><text x="0" y="154.8" font-size="12" fill="#57606a">network engineer</text><rect x="220" y="138.0" width="142.0" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="369.0" y="154.8" font-size="12" fill="#57606a">475</text><text x="0" y="187.8" font-size="12" fill="#57606a">help desk</text><rect x="220" y="171.0" width="78.6" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="305.6" y="187.8" font-size="12" fill="#57606a">263</text><text x="0" y="220.8" font-size="12" fill="#57606a">security analyst</text><rect x="220" y="204.0" width="43.1" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="270.1" y="220.8" font-size="12" fill="#57606a">144</text></svg>

_Each query is an independent Adzuna search, so rows overlap and do not add up._

#### Postings matching the queries, per run

<svg xmlns="http://www.w3.org/2000/svg" width="760" height="200" viewBox="0 0 760 200" font-family="-apple-system,Segoe UI,Helvetica,Arial,sans-serif"><line x1="58" y1="174.0" x2="742" y2="174.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="177.5" font-size="11" fill="#57606a" text-anchor="end">2,264</text><line x1="58" y1="95.0" x2="742" y2="95.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="98.5" font-size="11" fill="#57606a" text-anchor="end">6,418</text><line x1="58" y1="16.0" x2="742" y2="16.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="19.5" font-size="11" fill="#57606a" text-anchor="end">10,572</text><polyline points="58.0,34.2 74.7,102.3 91.4,103.1 108.0,102.6 124.7,101.2 141.4,105.1 158.1,106.0 174.8,103.9 191.5,107.2 208.1,102.2 224.8,103.4 241.5,108.4 258.2,110.3 274.9,105.0 291.6,104.4 308.2,102.6 324.9,102.1 341.6,104.7 358.3,155.8 375.0,107.9 391.7,100.3 408.3,100.6 425.0,100.3 441.7,103.0 458.4,104.1 475.1,104.0 491.8,102.7 508.4,97.4 525.1,98.7 541.8,100.8 558.5,101.6 575.2,103.4 591.9,103.2 608.5,100.6 625.2,104.1 641.9,103.8 658.6,110.0 675.3,111.7 692.0,113.5 708.6,115.3 725.3,116.5 742.0,118.0" fill="none" stroke="#2da44e" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/><circle cx="58.0" cy="34.2" r="2.6" fill="#2da44e"/><circle cx="74.7" cy="102.3" r="2.6" fill="#2da44e"/><circle cx="91.4" cy="103.1" r="2.6" fill="#2da44e"/><circle cx="108.0" cy="102.6" r="2.6" fill="#2da44e"/><circle cx="124.7" cy="101.2" r="2.6" fill="#2da44e"/><circle cx="141.4" cy="105.1" r="2.6" fill="#2da44e"/><circle cx="158.1" cy="106.0" r="2.6" fill="#2da44e"/><circle cx="174.8" cy="103.9" r="2.6" fill="#2da44e"/><circle cx="191.5" cy="107.2" r="2.6" fill="#2da44e"/><circle cx="208.1" cy="102.2" r="2.6" fill="#2da44e"/><circle cx="224.8" cy="103.4" r="2.6" fill="#2da44e"/><circle cx="241.5" cy="108.4" r="2.6" fill="#2da44e"/><circle cx="258.2" cy="110.3" r="2.6" fill="#2da44e"/><circle cx="274.9" cy="105.0" r="2.6" fill="#2da44e"/><circle cx="291.6" cy="104.4" r="2.6" fill="#2da44e"/><circle cx="308.2" cy="102.6" r="2.6" fill="#2da44e"/><circle cx="324.9" cy="102.1" r="2.6" fill="#2da44e"/><circle cx="341.6" cy="104.7" r="2.6" fill="#2da44e"/><circle cx="358.3" cy="155.8" r="2.6" fill="#2da44e"/><circle cx="375.0" cy="107.9" r="2.6" fill="#2da44e"/><circle cx="391.7" cy="100.3" r="2.6" fill="#2da44e"/><circle cx="408.3" cy="100.6" r="2.6" fill="#2da44e"/><circle cx="425.0" cy="100.3" r="2.6" fill="#2da44e"/><circle cx="441.7" cy="103.0" r="2.6" fill="#2da44e"/><circle cx="458.4" cy="104.1" r="2.6" fill="#2da44e"/><circle cx="475.1" cy="104.0" r="2.6" fill="#2da44e"/><circle cx="491.8" cy="102.7" r="2.6" fill="#2da44e"/><circle cx="508.4" cy="97.4" r="2.6" fill="#2da44e"/><circle cx="525.1" cy="98.7" r="2.6" fill="#2da44e"/><circle cx="541.8" cy="100.8" r="2.6" fill="#2da44e"/><circle cx="558.5" cy="101.6" r="2.6" fill="#2da44e"/><circle cx="575.2" cy="103.4" r="2.6" fill="#2da44e"/><circle cx="591.9" cy="103.2" r="2.6" fill="#2da44e"/><circle cx="608.5" cy="100.6" r="2.6" fill="#2da44e"/><circle cx="625.2" cy="104.1" r="2.6" fill="#2da44e"/><circle cx="641.9" cy="103.8" r="2.6" fill="#2da44e"/><circle cx="658.6" cy="110.0" r="2.6" fill="#2da44e"/><circle cx="675.3" cy="111.7" r="2.6" fill="#2da44e"/><circle cx="692.0" cy="113.5" r="2.6" fill="#2da44e"/><circle cx="708.6" cy="115.3" r="2.6" fill="#2da44e"/><circle cx="725.3" cy="116.5" r="2.6" fill="#2da44e"/><circle cx="742.0" cy="118.0" r="2.6" fill="#2da44e"/><text x="58" y="193" font-size="11" fill="#57606a">2026-11-18</text><text x="742" y="193" font-size="11" fill="#57606a" text-anchor="end">2027-01-01</text></svg>

_The searches overlap, so this total double-counts jobs matching more than one title._

### What Hacker News is hiring for

_[Ask HN: Who is hiring? (December 2026)](https://news.ycombinator.com/item?id=50716606) · 397 comments indexed · 346 substantive posts · 21% mention remote_

| Track | Posts mentioning it |
| --- | ---: |
| Cloud / DevOps | 62 |
| Data / analytics | 17 |
| IT management / PM | 11 |
| IT support / help desk | 5 |
| Networking | 2 |
| Security | 14 |
| Software engineering | 119 |
| Systems / infrastructure | 52 |

<svg xmlns="http://www.w3.org/2000/svg" width="760" height="255" viewBox="0 0 760 255" font-family="-apple-system,Segoe UI,Helvetica,Arial,sans-serif"><text x="0" y="21.4" font-size="12" fill="#57606a">Cloud / DevOps</text><rect x="220" y="6.0" width="241.7" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="468.7" y="21.4" font-size="12" fill="#57606a">62</text><text x="0" y="52.4" font-size="12" fill="#57606a">Data / analytics</text><rect x="220" y="37.0" width="66.3" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="293.3" y="52.4" font-size="12" fill="#57606a">17</text><text x="0" y="83.4" font-size="12" fill="#57606a">IT management / PM</text><rect x="220" y="68.0" width="42.9" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="269.9" y="83.4" font-size="12" fill="#57606a">11</text><text x="0" y="114.4" font-size="12" fill="#57606a">IT support / help desk</text><rect x="220" y="99.0" width="19.5" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="246.5" y="114.4" font-size="12" fill="#57606a">5</text><text x="0" y="145.4" font-size="12" fill="#57606a">Networking</text><rect x="220" y="130.0" width="7.8" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="234.8" y="145.4" font-size="12" fill="#57606a">2</text><text x="0" y="176.4" font-size="12" fill="#57606a">Security</text><rect x="220" y="161.0" width="54.6" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="281.6" y="176.4" font-size="12" fill="#57606a">14</text><text x="0" y="207.4" font-size="12" fill="#57606a">Software engineering</text><rect x="220" y="192.0" width="464.0" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="691.0" y="207.4" font-size="12" fill="#57606a">119</text><text x="0" y="238.4" font-size="12" fill="#57606a">Systems / infrastructure</text><rect x="220" y="223.0" width="202.8" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="429.8" y="238.4" font-size="12" fill="#57606a">52</text></svg>

Most-mentioned tools and platforms: `aws` 31 · `azure` 7 · `dbt` 1 · `docker` 8 · `gcp` 7 · `jira` 1 · `kubernetes` 15 · `linux` 17 · `python` 64 · `snowflake` 5 · `sql` 14 · `terraform` 12

### US information sector (BLS)

_Monthly, seasonally adjusted · reference month 2026-10_

| Series | Latest | MoM | YoY |
| --- | ---: | ---: | ---: |
| Information sector job openings | 81k | -11k | — |
| Information sector hires | 106k | +19k | — |
| Information sector quits | 36k | -1k | — |
| Information sector layoffs and discharges | 74k | +25k | — |
| Information sector employment | 2.7M | +1k | — |
| All US job openings (context) | 7.7M | +214k | — |

Information-sector postings are **1.0%** of all US job openings.

#### Information-sector job openings, last 10 months

<svg xmlns="http://www.w3.org/2000/svg" width="760" height="180" viewBox="0 0 760 180" font-family="-apple-system,Segoe UI,Helvetica,Arial,sans-serif"><line x1="58" y1="154.0" x2="742" y2="154.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="157.5" font-size="11" fill="#57606a" text-anchor="end">68k</text><line x1="58" y1="85.0" x2="742" y2="85.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="88.5" font-size="11" fill="#57606a" text-anchor="end">86k</text><line x1="58" y1="16.0" x2="742" y2="16.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="19.5" font-size="11" fill="#57606a" text-anchor="end">104k</text><polyline points="58.0,31.9 134.0,107.7 210.0,96.4 286.0,100.2 362.0,138.1 438.0,73.6 514.0,115.3 590.0,66.0 666.0,62.3 742.0,104.0" fill="none" stroke="#2da44e" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/><circle cx="58.0" cy="31.9" r="2.6" fill="#2da44e"/><circle cx="134.0" cy="107.7" r="2.6" fill="#2da44e"/><circle cx="210.0" cy="96.4" r="2.6" fill="#2da44e"/><circle cx="286.0" cy="100.2" r="2.6" fill="#2da44e"/><circle cx="362.0" cy="138.1" r="2.6" fill="#2da44e"/><circle cx="438.0" cy="73.6" r="2.6" fill="#2da44e"/><circle cx="514.0" cy="115.3" r="2.6" fill="#2da44e"/><circle cx="590.0" cy="66.0" r="2.6" fill="#2da44e"/><circle cx="666.0" cy="62.3" r="2.6" fill="#2da44e"/><circle cx="742.0" cy="104.0" r="2.6" fill="#2da44e"/><text x="58" y="173" font-size="11" fill="#57606a">2026-01</text><text x="742" y="173" font-size="11" fill="#57606a" text-anchor="end">2026-10</text></svg>

### Recent runs

| Date | Matching postings | HN posts | Info openings |
| --- | ---: | ---: | ---: |
| 2027-01-01 | 5,209 | 346 | 81k |
| 2026-12-31 | 5,288 | 346 | 81k |
| 2026-12-30 | 5,349 | 346 | 81k |
| 2026-12-29 | 5,443 | 346 | 81k |
| 2026-12-28 | 5,540 | 346 | 81k |
| 2026-12-27 | 5,627 | 347 | 81k |
| 2026-12-26 | 5,953 | 347 | 81k |
| 2026-12-25 | 5,939 | 348 | 81k |
| 2026-12-24 | 6,124 | 348 | 81k |
| 2026-12-23 | 5,986 | 346 | 81k |

Full time series: [`data/history.csv`](data/history.csv)

<!-- END:GENERATED -->

## How it works

```
GitHub Actions (daily, 13:17 UTC)
        │
        ├── scripts/fetch_adzuna.py ── Adzuna API ──┐
        ├── scripts/fetch_hn.py ────── HN / Algolia ├──► data/YYYY-MM-DD.json
        └── scripts/fetch_bls.py ───── BLS API ─────┘
                                                         │
                                              scripts/render.py
                                                         │
                                        README.md + data/history.csv
                                                         │
                                                commit & push
```

| Path | Role |
| --- | --- |
| `config.json` | Countries, search queries, HN keyword tracks, BLS series — all tunable without touching code |
| `scripts/fetch_*.py` | One module per source; each returns a status (`ok` / `skipped` / `error`) instead of raising |
| `scripts/snapshot.py` | Orchestrator: fetch → `data/<date>.json` → render → step summary |
| `scripts/render.py` | Builds `data/history.csv` and the generated README block, including inline SVG charts |
| `.github/workflows/daily.yml` | Cron schedule, commit identity, push with rebase retry |

Design choices worth noting:

- **Fail soft, never fabricate.** A source that is down or unconfigured renders an explicit "skipped" note. The run only exits non-zero when *every* source fails, so a single flaky API doesn't paint the repo red.
- **Idempotent.** Running twice for the same date overwrites that day's JSON; `git diff --cached --quiet` means an unchanged day produces no commit.
- **Small diffs.** Charts are inline SVG text, so a day's data is a few KB in the git history instead of a checked-in PNG.

## What this measures — and what it doesn't

Being precise about limits is the difference between a data project and a green-square generator:

- **Adzuna counts are per-query totals** for the **Canadian** market. Seven overlapping keyword searches run; rows do *not* add up to a market total, and the trend line is their sum, so it double-counts jobs matching more than one title. "Unique postings" is only what appeared in the 50-result sample per query.
- **Salaries are a sample median** over the postings that publish a range — often only a handful of the 50 results, shown as `(n=…)`. Read it as direction, not the market rate.
- **The BLS block is US-only** while the Adzuna block is Canada. They answer different questions: Canadian demand today, and US sector-level context.
- **The HN thread is self-selected.** It skews to startups and software roles; IT support and sysadmin coverage is thinner there than on job boards. Treat it as a sentiment signal, not a census.
- **"Information sector" (NAICS 51) is broader than IT** — it includes publishing and broadcasting. It is a directional proxy for the sector that contains IT, and the most authoritative number in this repo.
- **All data is public and fetched from official APIs.** Nothing here is scraped from sites that forbid it, and nothing is generated to look like work.

## Run it locally

Copy `.env.example` to `.env` and fill in your Adzuna credentials (`.env` is gitignored), then:

```powershell
python scripts/snapshot.py                     # live run for today
python scripts/snapshot.py --date 2026-11-18   # backfill a specific date
python scripts/snapshot.py --fixtures tests/fixtures --data-dir .tmp/data --readme .tmp/README.md
```

The last form runs the full pipeline offline against recorded API payloads — useful for testing changes without spending Adzuna quota.

## Data

- `data/<YYYY-MM-DD>.json` — full snapshot for one run (Adzuna rows, HN tracks and mentions, BLS series with 24 months of history).
- `data/history.csv` — one row per run with the headline metrics, ready for a spreadsheet.

BLS data is produced by the U.S. Bureau of Labor Statistics and is public domain; Adzuna data is used under their API terms; Hacker News content belongs to its authors.
