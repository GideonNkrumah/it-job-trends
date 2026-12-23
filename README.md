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

_Updated **2026-12-23** · 33 snapshots collected · sources: Adzuna · Hacker News · US BLS_

### IT postings by title

_CA · postings from the last 30 days · 347 unique postings in the sample_

| Title | Postings | Median salary | Remote | Top employers |
| --- | ---: | ---: | ---: | --- |
| IT support | 2,005 | C$60,000 (n=13) | 12% | Broadstreet Properties LTD, AGAT Laboratories, Techo-Bloc, Modern Niagara, Almag Aluminum |
| systems administrator | 1,672 | C$91,200 (n=22) | 8% | STACK IT Recruitment, Terra Dygital Solutions, Houle Electric Limited, Alteo, Varite, Inc |
| cloud engineer | 796 | C$158,000 (n=13) | 12% | Source Code, Serve Robotics, 49 Solutions, McKesson, Scotiabank |
| data analyst | 589 | C$80,800 (n=16) | 14% | CYNET SYSTEMS, Whopper Technologies, J M Group Inc, Epsilon Solutions LTD, Mercor |
| network engineer | 497 | C$108,500 (n=19) | 10% | Charter Telecom, LanceSoft Inc, IREN, Macpower Digital Assets Edge Private Limited, FirstOntario Credit Union |
| help desk | 272 | C$50,000 (n=13) | 16% | Techo-Bloc, Amicis Global, Camis, ZTR, Crowe MacKay |
| security analyst | 155 | C$95,000 (n=24) | 8% | TD Bank, Intact Financial, Canadian Bank Note Company, Google, iA Financial Group |

<svg xmlns="http://www.w3.org/2000/svg" width="760" height="238" viewBox="0 0 760 238" font-family="-apple-system,Segoe UI,Helvetica,Arial,sans-serif"><text x="0" y="22.8" font-size="12" fill="#57606a">IT support</text><rect x="220" y="6.0" width="464.0" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="691.0" y="22.8" font-size="12" fill="#57606a">2,005</text><text x="0" y="55.8" font-size="12" fill="#57606a">systems administrator</text><rect x="220" y="39.0" width="386.9" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="613.9" y="55.8" font-size="12" fill="#57606a">1,672</text><text x="0" y="88.8" font-size="12" fill="#57606a">cloud engineer</text><rect x="220" y="72.0" width="184.2" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="411.2" y="88.8" font-size="12" fill="#57606a">796</text><text x="0" y="121.8" font-size="12" fill="#57606a">data analyst</text><rect x="220" y="105.0" width="136.3" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="363.3" y="121.8" font-size="12" fill="#57606a">589</text><text x="0" y="154.8" font-size="12" fill="#57606a">network engineer</text><rect x="220" y="138.0" width="115.0" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="342.0" y="154.8" font-size="12" fill="#57606a">497</text><text x="0" y="187.8" font-size="12" fill="#57606a">help desk</text><rect x="220" y="171.0" width="62.9" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="289.9" y="187.8" font-size="12" fill="#57606a">272</text><text x="0" y="220.8" font-size="12" fill="#57606a">security analyst</text><rect x="220" y="204.0" width="35.9" height="24" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="262.9" y="220.8" font-size="12" fill="#57606a">155</text></svg>

_Each query is an independent Adzuna search, so rows overlap and do not add up._

#### Postings matching the queries, per run

<svg xmlns="http://www.w3.org/2000/svg" width="760" height="200" viewBox="0 0 760 200" font-family="-apple-system,Segoe UI,Helvetica,Arial,sans-serif"><line x1="58" y1="174.0" x2="742" y2="174.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="177.5" font-size="11" fill="#57606a" text-anchor="end">2,264</text><line x1="58" y1="95.0" x2="742" y2="95.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="98.5" font-size="11" fill="#57606a" text-anchor="end">6,418</text><line x1="58" y1="16.0" x2="742" y2="16.0" stroke="#d0d7de" stroke-width="1"/><text x="52" y="19.5" font-size="11" fill="#57606a" text-anchor="end">10,572</text><polyline points="58.0,34.2 79.4,102.3 100.8,103.1 122.1,102.6 143.5,101.2 164.9,105.1 186.2,106.0 207.6,103.9 229.0,107.2 250.4,102.2 271.8,103.4 293.1,108.4 314.5,110.3 335.9,105.0 357.2,104.4 378.6,102.6 400.0,102.1 421.4,104.7 442.8,155.8 464.1,107.9 485.5,100.3 506.9,100.6 528.2,100.3 549.6,103.0 571.0,104.1 592.4,104.0 613.8,102.7 635.1,97.4 656.5,98.7 677.9,100.8 699.2,101.6 720.6,103.4 742.0,103.2" fill="none" stroke="#2da44e" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/><circle cx="58.0" cy="34.2" r="2.6" fill="#2da44e"/><circle cx="79.4" cy="102.3" r="2.6" fill="#2da44e"/><circle cx="100.8" cy="103.1" r="2.6" fill="#2da44e"/><circle cx="122.1" cy="102.6" r="2.6" fill="#2da44e"/><circle cx="143.5" cy="101.2" r="2.6" fill="#2da44e"/><circle cx="164.9" cy="105.1" r="2.6" fill="#2da44e"/><circle cx="186.2" cy="106.0" r="2.6" fill="#2da44e"/><circle cx="207.6" cy="103.9" r="2.6" fill="#2da44e"/><circle cx="229.0" cy="107.2" r="2.6" fill="#2da44e"/><circle cx="250.4" cy="102.2" r="2.6" fill="#2da44e"/><circle cx="271.8" cy="103.4" r="2.6" fill="#2da44e"/><circle cx="293.1" cy="108.4" r="2.6" fill="#2da44e"/><circle cx="314.5" cy="110.3" r="2.6" fill="#2da44e"/><circle cx="335.9" cy="105.0" r="2.6" fill="#2da44e"/><circle cx="357.2" cy="104.4" r="2.6" fill="#2da44e"/><circle cx="378.6" cy="102.6" r="2.6" fill="#2da44e"/><circle cx="400.0" cy="102.1" r="2.6" fill="#2da44e"/><circle cx="421.4" cy="104.7" r="2.6" fill="#2da44e"/><circle cx="442.8" cy="155.8" r="2.6" fill="#2da44e"/><circle cx="464.1" cy="107.9" r="2.6" fill="#2da44e"/><circle cx="485.5" cy="100.3" r="2.6" fill="#2da44e"/><circle cx="506.9" cy="100.6" r="2.6" fill="#2da44e"/><circle cx="528.2" cy="100.3" r="2.6" fill="#2da44e"/><circle cx="549.6" cy="103.0" r="2.6" fill="#2da44e"/><circle cx="571.0" cy="104.1" r="2.6" fill="#2da44e"/><circle cx="592.4" cy="104.0" r="2.6" fill="#2da44e"/><circle cx="613.8" cy="102.7" r="2.6" fill="#2da44e"/><circle cx="635.1" cy="97.4" r="2.6" fill="#2da44e"/><circle cx="656.5" cy="98.7" r="2.6" fill="#2da44e"/><circle cx="677.9" cy="100.8" r="2.6" fill="#2da44e"/><circle cx="699.2" cy="101.6" r="2.6" fill="#2da44e"/><circle cx="720.6" cy="103.4" r="2.6" fill="#2da44e"/><circle cx="742.0" cy="103.2" r="2.6" fill="#2da44e"/><text x="58" y="193" font-size="11" fill="#57606a">2026-11-18</text><text x="742" y="193" font-size="11" fill="#57606a" text-anchor="end">2026-12-23</text></svg>

_The searches overlap, so this total double-counts jobs matching more than one title._

### What Hacker News is hiring for

_[Ask HN: Who is hiring? (December 2026)](https://news.ycombinator.com/item?id=50716606) · 397 comments indexed · 346 substantive posts · 22% mention remote_

| Track | Posts mentioning it |
| --- | ---: |
| Cloud / DevOps | 63 |
| Data / analytics | 18 |
| IT management / PM | 11 |
| IT support / help desk | 5 |
| Networking | 2 |
| Security | 14 |
| Software engineering | 121 |
| Systems / infrastructure | 52 |

<svg xmlns="http://www.w3.org/2000/svg" width="760" height="255" viewBox="0 0 760 255" font-family="-apple-system,Segoe UI,Helvetica,Arial,sans-serif"><text x="0" y="21.4" font-size="12" fill="#57606a">Cloud / DevOps</text><rect x="220" y="6.0" width="241.6" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="468.6" y="21.4" font-size="12" fill="#57606a">63</text><text x="0" y="52.4" font-size="12" fill="#57606a">Data / analytics</text><rect x="220" y="37.0" width="69.0" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="296.0" y="52.4" font-size="12" fill="#57606a">18</text><text x="0" y="83.4" font-size="12" fill="#57606a">IT management / PM</text><rect x="220" y="68.0" width="42.2" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="269.2" y="83.4" font-size="12" fill="#57606a">11</text><text x="0" y="114.4" font-size="12" fill="#57606a">IT support / help desk</text><rect x="220" y="99.0" width="19.2" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="246.2" y="114.4" font-size="12" fill="#57606a">5</text><text x="0" y="145.4" font-size="12" fill="#57606a">Networking</text><rect x="220" y="130.0" width="7.7" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="234.7" y="145.4" font-size="12" fill="#57606a">2</text><text x="0" y="176.4" font-size="12" fill="#57606a">Security</text><rect x="220" y="161.0" width="53.7" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="280.7" y="176.4" font-size="12" fill="#57606a">14</text><text x="0" y="207.4" font-size="12" fill="#57606a">Software engineering</text><rect x="220" y="192.0" width="464.0" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="691.0" y="207.4" font-size="12" fill="#57606a">121</text><text x="0" y="238.4" font-size="12" fill="#57606a">Systems / infrastructure</text><rect x="220" y="223.0" width="199.4" height="22" rx="3" fill="#2da44e" fill-opacity="0.85"/><text x="426.4" y="238.4" font-size="12" fill="#57606a">52</text></svg>

Most-mentioned tools and platforms: `aws` 31 · `azure` 7 · `dbt` 2 · `docker` 8 · `gcp` 8 · `jira` 1 · `kubernetes` 15 · `linux` 18 · `python` 65 · `snowflake` 5 · `sql` 15 · `terraform` 12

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
| 2026-12-23 | 5,986 | 346 | 81k |
| 2026-12-22 | 5,974 | 345 | 81k |
| 2026-12-21 | 6,070 | 344 | 81k |
| 2026-12-20 | 6,113 | 345 | 81k |
| 2026-12-19 | 6,223 | 345 | 81k |
| 2026-12-18 | 6,293 | 347 | 81k |
| 2026-12-17 | 6,013 | 347 | 81k |
| 2026-12-16 | 5,946 | 347 | 81k |
| 2026-12-15 | 5,939 | 335 | 81k |
| 2026-12-14 | 5,996 | 326 | 81k |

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
