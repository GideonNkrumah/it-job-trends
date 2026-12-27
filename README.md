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

_Updated **2026-12-27** · 37 snapshots collected · sources: Adzuna · Hacker News · US BLS_

### IT postings by title

_CA · postings from the last 30 days · 345 unique postings in the sample_

| Title | Postings | Median salary | Remote | Top employers |
| --- | ---: | ---: | ---: | --- |
| IT support | 1,718 | C$61,200 (n=16) | 14% | Broadstreet Properties LTD, AGAT Laboratories, Heritage Service Group Canada, iFlow Inc, Velocity Solutions |
| systems administrator | 1,621 | C$92,500 (n=21) | 8% | STACK IT Recruitment, Houle Electric Limited, Varite, Inc, Kastech Software Solutions Group, Haisla Nation |
| cloud engineer | 771 | C$158,000 (n=14) | 12% | Scotiabank, Source Code, Deloitte, Serve Robotics, 49 Solutions |
| data analyst | 598 | C$84,100 (n=22) | 12% | DeVry Greenhouses, Mercor, J M Group Inc, CYNET SYSTEMS, Co-operators Career |
| network engineer | 486 | C$110,000 (n=17) | 12% | Charter Telecom, FirstOntario Credit Union, Hire DigITalent, LanceSoft Inc, Opti9 Technologies |
| help desk | 288 | C$46,800 (n=12) | 12% | Techo-Bloc, Amicis Global, Camis, ZTR, Keilhauer |
| security analyst | 145 | C$97,600 (n=22) | 8% | General Dynamics Mission Systems - Canada, Canadian Bank Note Company, Google, iA Financial Group, CDW |

<svg xmlns="http://www.w3.org/2000/svg" width="760" height="238" viewBox="0 0 760 238" font-family="-apple-system,Segoe UI,Helvetica,Arial,sans-serif"><text x="0" y="22.8" font-size="12" fill="#57606a">IT support</text><rect x="220" y="6.0" width="464.0" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="691.0" y="22.8" font-size="12" fill="#57606a">1,718</text><text x="0" y="55.8" font-size="12" fill="#57606a">systems administrator</text><rect x="220" y="39.0" width="437.8" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="664.8" y="55.8" font-size="12" fill="#57606a">1,621</text><text x="0" y="88.8" font-size="12" fill="#57606a">cloud engineer</text><rect x="220" y="72.0" width="208.2" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="435.2" y="88.8" font-size="12" fill="#57606a">771</text><text x="0" y="121.8" font-size="12" fill="#57606a">data analyst</text><rect x="220" y="105.0" width="161.5" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="388.5" y="121.8" font-size="12" fill="#57606a">598</text><text x="0" y="154.8" font-size="12" fill="#57606a">network engineer</text><rect x="220" y="138.0" width="131.3" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="358.3" y="154.8" font-size="12" fill="#57606a">486</text><text x="0" y="187.8" font-size="12" fill="#57606a">help desk</text><rect x="220" y="171.0" width="77.8" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="304.8" y="187.8" font-size="12" fill="#57606a">288</text><text x="0" y="220.8" font-size="12" fill="#57606a">security analyst</text><rect x="220" y="204.0" width="39.2" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="266.2" y="220.8" font-size="12" fill="#57606a">145</text></svg>

_Each query is an independent Adzuna search, so rows overlap and do not add up._

#### Postings matching the queries, per run

<svg xmlns="http://www.w3.org/2000/svg" width="760" height="200" viewBox="0 0 760 200" font-family="-apple-system,Segoe UI,Helvetica,Arial,sans-serif"><line x1="58" y1="174.0" x2="742" y2="174.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="177.5" font-size="11" fill="#57606a" text-anchor="end">2,264</text><line x1="58" y1="95.0" x2="742" y2="95.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="98.5" font-size="11" fill="#57606a" text-anchor="end">6,418</text><line x1="58" y1="16.0" x2="742" y2="16.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="19.5" font-size="11" fill="#57606a" text-anchor="end">10,572</text><polyline points="58.0,34.2 77.0,102.3 96.0,103.1 115.0,102.6 134.0,101.2 153.0,105.1 172.0,106.0 191.0,103.9 210.0,107.2 229.0,102.2 248.0,103.4 267.0,108.4 286.0,110.3 305.0,105.0 324.0,104.4 343.0,102.6 362.0,102.1 381.0,104.7 400.0,155.8 419.0,107.9 438.0,100.3 457.0,100.6 476.0,100.3 495.0,103.0 514.0,104.1 533.0,104.0 552.0,102.7 571.0,97.4 590.0,98.7 609.0,100.8 628.0,101.6 647.0,103.4 666.0,103.2 685.0,100.6 704.0,104.1 723.0,103.8 742.0,110.0" fill="none" stroke="#2da44e" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/><circle cx="58.0" cy="34.2" r="2.6" fill="#2da44e"/><circle cx="77.0" cy="102.3" r="2.6" fill="#2da44e"/><circle cx="96.0" cy="103.1" r="2.6" fill="#2da44e"/><circle cx="115.0" cy="102.6" r="2.6" fill="#2da44e"/><circle cx="134.0" cy="101.2" r="2.6" fill="#2da44e"/><circle cx="153.0" cy="105.1" r="2.6" fill="#2da44e"/><circle cx="172.0" cy="106.0" r="2.6" fill="#2da44e"/><circle cx="191.0" cy="103.9" r="2.6" fill="#2da44e"/><circle cx="210.0" cy="107.2" r="2.6" fill="#2da44e"/><circle cx="229.0" cy="102.2" r="2.6" fill="#2da44e"/><circle cx="248.0" cy="103.4" r="2.6" fill="#2da44e"/><circle cx="267.0" cy="108.4" r="2.6" fill="#2da44e"/><circle cx="286.0" cy="110.3" r="2.6" fill="#2da44e"/><circle cx="305.0" cy="105.0" r="2.6" fill="#2da44e"/><circle cx="324.0" cy="104.4" r="2.6" fill="#2da44e"/><circle cx="343.0" cy="102.6" r="2.6" fill="#2da44e"/><circle cx="362.0" cy="102.1" r="2.6" fill="#2da44e"/><circle cx="381.0" cy="104.7" r="2.6" fill="#2da44e"/><circle cx="400.0" cy="155.8" r="2.6" fill="#2da44e"/><circle cx="419.0" cy="107.9" r="2.6" fill="#2da44e"/><circle cx="438.0" cy="100.3" r="2.6" fill="#2da44e"/><circle cx="457.0" cy="100.6" r="2.6" fill="#2da44e"/><circle cx="476.0" cy="100.3" r="2.6" fill="#2da44e"/><circle cx="495.0" cy="103.0" r="2.6" fill="#2da44e"/><circle cx="514.0" cy="104.1" r="2.6" fill="#2da44e"/><circle cx="533.0" cy="104.0" r="2.6" fill="#2da44e"/><circle cx="552.0" cy="102.7" r="2.6" fill="#2da44e"/><circle cx="571.0" cy="97.4" r="2.6" fill="#2da44e"/><circle cx="590.0" cy="98.7" r="2.6" fill="#2da44e"/><circle cx="609.0" cy="100.8" r="2.6" fill="#2da44e"/><circle cx="628.0" cy="101.6" r="2.6" fill="#2da44e"/><circle cx="647.0" cy="103.4" r="2.6" fill="#2da44e"/><circle cx="666.0" cy="103.2" r="2.6" fill="#2da44e"/><circle cx="685.0" cy="100.6" r="2.6" fill="#2da44e"/><circle cx="704.0" cy="104.1" r="2.6" fill="#2da44e"/><circle cx="723.0" cy="103.8" r="2.6" fill="#2da44e"/><circle cx="742.0" cy="110.0" r="2.6" fill="#2da44e"/><text x="58" y="193" font-size="11" fill="#57606a">2026-11-18</text><text x="742" y="193" font-size="11" fill="#57606a" text-anchor="end">2026-12-27</text></svg>

_The searches overlap, so this total double-counts jobs matching more than one title._

### What Hacker News is hiring for

_[Ask HN: Who is hiring? (December 2026)](https://news.ycombinator.com/item?id=50716606) · 398 comments indexed · 347 substantive posts · 22% mention remote_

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

Most-mentioned tools and platforms: `aws` 31 · `azure` 7 · `dbt` 1 · `docker` 8 · `gcp` 7 · `jira` 1 · `kubernetes` 15 · `linux` 18 · `python` 64 · `snowflake` 5 · `sql` 14 · `terraform` 12

### US information sector (BLS)

_Monthly, seasonally adjusted · reference month 2026-10_

| Series | Latest | MoM | YoY |
| --- | ---: | ---: | ---: |
| Information sector job openings | 81k | -11k | -36k |
| Information sector hires | 106k | +19k | +34k |
| Information sector quits | 36k | -1k | 0k |
| Information sector layoffs and discharges | 74k | +25k | +36k |
| Information sector employment | 2.7M | +1k | -109k |
| All US job openings (context) | 7.7M | +214k | +569k |

Information-sector postings are **1.0%** of all US job openings.

#### Information-sector job openings, last 22 months

<svg xmlns="http://www.w3.org/2000/svg" width="760" height="180" viewBox="0 0 760 180" font-family="-apple-system,Segoe UI,Helvetica,Arial,sans-serif"><line x1="58" y1="154.0" x2="742" y2="154.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="157.5" font-size="11" fill="#57606a" text-anchor="end">59k</text><line x1="58" y1="85.0" x2="742" y2="85.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="88.5" font-size="11" fill="#57606a" text-anchor="end">114k</text><line x1="58" y1="16.0" x2="742" y2="16.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="19.5" font-size="11" fill="#57606a" text-anchor="end">170k</text><polyline points="58.0,101.9 90.6,71.9 123.1,84.4 155.7,60.6 188.3,91.9 220.9,74.4 253.4,31.9 286.0,51.9 318.6,79.4 351.1,81.9 383.7,118.1 416.3,88.1 448.9,103.1 481.4,128.1 514.0,124.3 546.6,125.6 579.1,138.1 611.7,116.8 644.3,130.6 676.9,114.3 709.4,113.1 742.0,126.8" fill="none" stroke="#2da44e" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/><circle cx="58.0" cy="101.9" r="2.6" fill="#2da44e"/><circle cx="90.6" cy="71.9" r="2.6" fill="#2da44e"/><circle cx="123.1" cy="84.4" r="2.6" fill="#2da44e"/><circle cx="155.7" cy="60.6" r="2.6" fill="#2da44e"/><circle cx="188.3" cy="91.9" r="2.6" fill="#2da44e"/><circle cx="220.9" cy="74.4" r="2.6" fill="#2da44e"/><circle cx="253.4" cy="31.9" r="2.6" fill="#2da44e"/><circle cx="286.0" cy="51.9" r="2.6" fill="#2da44e"/><circle cx="318.6" cy="79.4" r="2.6" fill="#2da44e"/><circle cx="351.1" cy="81.9" r="2.6" fill="#2da44e"/><circle cx="383.7" cy="118.1" r="2.6" fill="#2da44e"/><circle cx="416.3" cy="88.1" r="2.6" fill="#2da44e"/><circle cx="448.9" cy="103.1" r="2.6" fill="#2da44e"/><circle cx="481.4" cy="128.1" r="2.6" fill="#2da44e"/><circle cx="514.0" cy="124.3" r="2.6" fill="#2da44e"/><circle cx="546.6" cy="125.6" r="2.6" fill="#2da44e"/><circle cx="579.1" cy="138.1" r="2.6" fill="#2da44e"/><circle cx="611.7" cy="116.8" r="2.6" fill="#2da44e"/><circle cx="644.3" cy="130.6" r="2.6" fill="#2da44e"/><circle cx="676.9" cy="114.3" r="2.6" fill="#2da44e"/><circle cx="709.4" cy="113.1" r="2.6" fill="#2da44e"/><circle cx="742.0" cy="126.8" r="2.6" fill="#2da44e"/><text x="58" y="173" font-size="11" fill="#57606a">2025-01</text><text x="742" y="173" font-size="11" fill="#57606a" text-anchor="end">2026-10</text></svg>

### Recent runs

| Date | Matching postings | HN posts | Info openings |
| --- | ---: | ---: | ---: |
| 2026-12-27 | 5,627 | 347 | 81k |
| 2026-12-26 | 5,953 | 347 | 81k |
| 2026-12-25 | 5,939 | 348 | 81k |
| 2026-12-24 | 6,124 | 348 | 81k |
| 2026-12-23 | 5,986 | 346 | 81k |
| 2026-12-22 | 5,974 | 345 | 81k |
| 2026-12-21 | 6,070 | 344 | 81k |
| 2026-12-20 | 6,113 | 345 | 81k |
| 2026-12-19 | 6,223 | 345 | 81k |
| 2026-12-18 | 6,293 | 347 | 81k |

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
