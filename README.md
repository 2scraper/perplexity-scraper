# Perplexity Scraper — Articles, Counters and Cited Sources in Python

![release](https://img.shields.io/github/v/release/2scraper/perplexity-scraper?sort=semver)
![tests](https://github.com/2scraper/perplexity-scraper/actions/workflows/tests.yml/badge.svg)
![canary](https://github.com/2scraper/perplexity-scraper/actions/workflows/canary.yml/badge.svg)
![python](https://img.shields.io/badge/python-3.9%2B-blue)
![licence](https://img.shields.io/badge/licence-MIT-green)
![engines](https://img.shields.io/badge/engines-Playwright%20%7C%20Selenium%20%7C%20Puppeteer-informational)

**Perplexity scraper** — an open-source (MIT) Python tool that reads public Perplexity Pages and Discover articles on perplexity.ai and writes one row per article — title, author, summary, publish and update times, view/like/fork counts and every cited source — to JSON or CSV. Local browsers were blocked by Cloudflare in every test so far, so it runs over a US 2Captcha Scraping Browser API profile, which on 2026-09-30 and 2026-10-01 read classic Pages and Discover articles, 25 of 25 on a Discover run. Use it to build a dataset of articles and the sources they cite, or compare two runs with `diff_runs.py` to see which articles were added, removed or changed.

**Scrape Perplexity articles into clean JSON or CSV.** Give it an article
URL, a file of URLs, or just the Discover feed; get back one row per
article: title, author, summary, publish and update times, view/like/fork
counts, every cited source, section and word counts.

It reads both kinds of public articles on
[perplexity.ai](https://www.perplexity.ai): classic Pages (`/page/...`)
and Discover articles (`/discover/{topic}/...`).

- **Real data, not scraped markup.** Every row comes from the site's own
  article API (`/rest/article/`), called from inside the article page.
  The HTML is never used: its meta tags are the same on every page.
- **Verified live.** On 2026-09-30 and 2026-10-01, over a US Scraping
  Browser API profile: classic Pages, Discover articles, 25 of 25 on a
  Discover run, a dead URL reported as not found. No paid captcha solves.
- **Honest results.** A blocked, throttled or partial run says so in its
  exit code and a `.meta.json` file next to the output. A run that finds
  nothing never overwrites your last good data.
- **Three browser engines** (Playwright, Puppeteer, Selenium) running one
  shared fetch loop, 2Captcha's **Scraping Browser API** over CDP, a
  browserless **Scraper API** mode, rotating proxies, and a run-to-run
  diff tool.

## Example output

A real row from a run on 2026-09-30 (`sample_output.json` has two;
`sources_json` shortened here):

```json
{
  "sku": "perplexity-heYaECNnQuaM0AZ0QSWjaw",
  "source": "perplexity.ai",
  "category": "top",
  "title": "OpenAI unveils Dots, an always-on AI agent, at DevDay 2026",
  "brand": null,
  "price": null,
  "currency": null,
  "price_source": null,
  "product_url": "https://www.perplexity.ai/discover/top/openai-unveils-dots-an-always-heYaECNnQuaM0AZ0QSWjaw",
  "image_url": "https://pplx-res.cloudinary.com/image/fetch/s--ujP6_Ewb--/t_limit/https://static.simonwillison.net/static/2026/live-20260929-100334.webp",
  "scraped_at": "2026-09-30T08:35:03Z",
  "author": "pagesandbits",
  "view_count": 0,
  "like_count": 0,
  "fork_count": 0,
  "source_count": 6,
  "sources_json": "[{\"url\": \"https://openai.com/index/introducing-dots/\", \"title\": \"Introducing dots\"}, ...]",
  "section_count": 4,
  "word_count": 380,
  "slug": "openai-unveils-dots-an-always-heYaECNnQuaM0AZ0QSWjaw",
  "summary": "Powered by GPT-6 Astra, each Dot gets its own cloud computer and can connect to over 4,000 apps to handle tasks around the clock.",
  "read_time_minutes": 3,
  "published_at": "2026-09-29T17:14:10.246772+00:00",
  "updated_at": "2026-09-29T17:15:35.292639"
}
```

Full sample: [sample_output.json](sample_output.json) · 2 rows (a classic Page and a Discover article), collected 2026-09-30 over a US Scraping Browser API profile.

## Requirements and access

| | |
|---|---|
| Runtime | Python 3.9 or newer (the offline suite runs on 3.9 and 3.12 in CI); Playwright with its Chromium (primary) or pyppeteer; Selenium runs a local Chrome only — one engine per virtualenv |
| Coverage | Public articles on perplexity.ai: classic Pages (`/page/...`) and Discover articles (`/discover/{topic}/...`) — title, author, summary, publish and update times, view/like/fork counts and every cited source. For an anonymous visitor only the `top` Discover topic has items. Live answers and anything behind a login are out of scope. See [Coverage and limitations](#coverage-and-limitations) |
| Required for the documented scenario | **A 2Captcha Scraping Browser API profile (US)** in `PERPLEXITY_CDP_ENDPOINT`. Cloudflare kept every local browser tried on its challenge page (exit 3); the Scraping Browser API gets through |
| Optional: 2Captcha Scraper API | `--scraper-api` with `TWOCAPTCHA_KEY`: no browser installed; every request is routed through the same profile. On 2026-10-01 a 10-article Discover run was complete in 71 s; on the Scraper API's own pool every request got Cloudflare's challenge, which is why the profile is required |
| Optional: a proxy | `PERPLEXITY_PROXY` / `--proxy-file`, for a local browser |
| Optional: fingerprint | `--fingerprint` applies a 2Captcha Fingerprint API user agent, for local browsers only |
| Captcha solving | Over `--cdp-endpoint` the Scraping Browser solves Cloudflare's challenges itself (`--solve-captcha off` turns that off). There is no local solver, so a 2Captcha key does not help a local browser. No paid captcha solve was needed in the recorded runs |
| Measured | 2026-09-30 and 2026-10-01 over a US Scraping Browser API profile: classic Pages, Discover articles, 25 of 25 on a Discover run. See [Verification](#verification) |

## Quick start

```bash
git clone https://github.com/2scraper/perplexity-scraper.git
cd perplexity-scraper
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-playwright.txt
playwright install chromium
cp .env.example .env        # put PERPLEXITY_CDP_ENDPOINT here, never on the command line

python3 playwright_scraper.py --discover top --max-results 20
```

It writes two files to the current directory (`--out` names the output,
`--format csv` writes CSV instead of JSON):

* `perplexity_results.json` — one row per article;
* `perplexity_results.json.meta.json` — `status`, `stop_reason`, URL
  counts, failed URLs with reasons, and whether `--max-results` capped the
  run.

If the run does not end with exit 0:

* **exit 3, blocked or throttled** — Cloudflare's challenge never cleared,
  or the article API kept refusing. A local browser ends here: use
  `--cdp-endpoint`, and keep `--delay-between-pages` at 2 s or more.
* **exit 4, empty** — the selection was confirmed empty, or every article
  was not found. Only the `top` Discover topic has items for an anonymous
  visitor.
* **exit 5 or 6, not obtained or partial** — 5: nothing could be read (a
  fetch, parse or remote-service failure; a second run started on the same
  profile before the previous session is released can time out); 6: rows
  were written but the run did not finish cleanly, and `stop_reason` says
  why. See [Run results and exit codes](#run-results-and-exit-codes).

**Recommended setup:** a 2Captcha Scraping Browser API profile (US) in
`PERPLEXITY_CDP_ENDPOINT`. Cloudflare kept every local browser tried on
its challenge page; the Browser API gets through.
`python3 env_config.py` shows what was picked up, without printing
secrets.

**No browser at all:** add `TWOCAPTCHA_KEY` and pass `--scraper-api`.
Each article is then one 2Captcha Scraper API call routed through the
same profile; nothing has to be installed beyond `requirements.txt`.

Setup, `.env` and exit codes for the whole family:
[How to run the 2scraper scrapers](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers).

## Coverage and limitations

- **Local browsers are blocked by Cloudflare** in every test so far; the
  run exits 3. Use `--cdp-endpoint`. Local captcha solving is disabled
  (a bought token could not be delivered to the page), so a 2Captcha key
  does not help a local run.
- **Only the `top` Discover topic has items** for an anonymous visitor.
  Other topics return an empty feed (exit 4).
- **The API throttles bursts.** Keep `--delay-between-pages` at 2s or
  more; a throttled run reports `blocked` or `rate_limited`.
- **One Browser API connection per profile.** A second run started right
  after the first can time out (exit 5) while the previous session is
  released; wait a little and rerun.
- **Published articles only.** Perplexity's live answers, accounts and
  anything behind a login are out of scope.

## Examples

- [Perplexity scraper on 2scraper.com](https://2scraper.com/scrapers/perplexity-scraper/) — what it collects, requirements and related scrapers on one page.
- [How to run the 2scraper scrapers: setup, proxies, exit codes and access modes](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers) — installation, `.env`, `.meta.json` for the whole family.
<!-- guide link when published -->

Commands for one article, a batch of URLs, Puppeteer, the Scraper API and
comparing two runs are under [Usage](#usage).

## Verification

| Date, commit | Check | Conditions | Result |
|---|---|---|---|
| 2026-12-02, `1f86cbf` | Quick start install | a fresh virtualenv, Python 3.13, `requirements-playwright.txt` (Playwright 1.65.3) | installs; every flag in the Quick start command is in `--help` |
| 2026-12-02, `1f86cbf` | Quick start, as written above | — | not re-run in this pass: the documented scenario needs a paid Scraping Browser API profile |
| 2026-12-02, `1f86cbf` | Offline suite | `smoke_test.py`, `.github/ci_checks.py` and `tests/test_regressions.py`, core requirements only | passed |
| 2026-12-02, `1f86cbf` | [Canary](https://github.com/2scraper/perplexity-scraper/actions/runs/46844998799), dispatched by hand | a GitHub runner over a US Scraping Browser API profile: `--discover top --max-results 5`, then one classic Page | **green**: the Discover run read 5 of 5 articles, `status: complete`, exit 0; the classic Page `complete`, exit 0; every API row passed the canary's checks |
| 2026-09-30 and 2026-10-01 | Playwright, pyppeteer and the Scraper API, live | a US Scraping Browser API profile (Playwright, pyppeteer), the Scraper API through the same profile | classic Pages and Discover articles read, 25 of 25 on a Discover run, a dead URL reported as not found, no paid captcha solve; Scraper API: 10 articles complete in 71 s |
| 2026-10-12 to 2026-11-30 | [Canary](https://github.com/2scraper/perplexity-scraper/actions/workflows/canary.yml), weekly | a GitHub runner with the `PERPLEXITY_CDP_ENDPOINT` secret: `--discover top --max-results 5`, then one fixed article | green to 2026-10-15; red on every run from 2026-10-15 to 2026-11-30 because the secret was not set, so those runs tested nothing. The secret was set on 2026-12-02 |

## Output columns

| Field | Meaning |
|---|---|
| `sku` | `perplexity-` + the article's 22-character id; stays the same when the slug changes |
| `category` | the Discover topic (`top`); `null` for a classic Page |
| `product_url` / `slug` | the article's canonical URL and its last path segment |
| `view_count` / `like_count` / `fork_count` | the site's counters; they can read `0` for a day after publishing |
| `sources_json` | every distinct cited source across all sections, as a JSON string of `{"url", "title"}` so a CSV row stays flat |
| `source_count` / `section_count` / `word_count` | counts over the whole article |
| `summary` | Discover articles only; `null` for a classic Page |
| `read_time_minutes`, `published_at`, `updated_at` | as the site reports them |
| `brand`, `price`, `currency`, `price_source` | always `null`: articles have none, the columns keep the shared row layout |

## Usage

```bash
# the Discover feed, 40 articles, as CSV
python3 playwright_scraper.py --discover top --max-results 40 --format csv --out discover.csv

# one article: a classic Page or a Discover article
python3 playwright_scraper.py --url "https://www.perplexity.ai/page/ai-generated-images-tools-prom-efxu3L04SpufSVPD532HQg"

# a batch, one URL per line (lines starting with # are skipped)
python3 playwright_scraper.py --urls-file articles.txt

# the same with Puppeteer
python3 puppeteer_scraper.py --discover top --max-results 20

# without a browser: 2Captcha's Scraper API through the same profile
python3 playwright_scraper.py --scraper-api --discover top --max-results 20

# compare two runs
python3 diff_runs.py monday.json tuesday.json
```

## How an article is fetched

1. Open the article page, so the browser holds the site's cookies. If
   Cloudflare shows a challenge, wait up to 15s for it to clear by
   itself. Over `--cdp-endpoint` the Browser API solves challenges
   itself (`--solve-captcha off` turns that off). A local browser has no
   solver: nothing is bought, and the URL is reported as blocked.
2. Call `/rest/article/{id}` with `fetch()` from inside the page. A
   refused call is retried after 3, 5, 8 and 15s: a fresh profile's first
   call is often refused, and the API throttles bursts.
3. Turn the answer into one outcome: a row; **not found** (API 400 — no
   row, not a block); **blocked** (the challenge never cleared, or the
   API kept refusing); or nothing read.

`--discover TOPIC` first reads the feed, 20 articles per page, up to
`--max-results`, then fetches each article this way, `--delay-between-pages`
apart (2s; at 0.5s the API throttled after 13 articles).

## Scraper API mode

With `--scraper-api`, no browser is driven: the feed and every
`/rest/article/` call go through 2Captcha's Scraper API, routed through
the Scraping Browser profile in `PERPLEXITY_CDP_ENDPOINT`. Step 1 above is
skipped; retries, parsing, exit codes and the `.meta.json` are the same
(`engine: scraper_api`). It needs both `TWOCAPTCHA_KEY` and
`PERPLEXITY_CDP_ENDPOINT`, and works with any of the three scripts, none
of their drivers required.

Measured on 2026-10-01: through the profile, a 10-article Discover run
was complete in 71s; on the Scraper API's own pool every request got
Cloudflare's challenge, which is why the profile is required. A refused
key or an empty balance stops the run at once with exit 5.
`--proxy`, `--fingerprint` and `--dump-html` do not apply.

Both modes share the profile's rate limit: right after about 20 Scraper
API calls, a browser run on the same profile got API 403 for a few
minutes, then worked again.

## Run results and exit codes

Every run writes `<out>` and `<out>.meta.json` (status, `stop_reason`,
URL counts, failed URLs with reasons, skipped URLs with reasons
(`not_an_article`, `robots_disallowed`, `duplicate`), not-found URLs,
full input selection, discovery
completeness, article count, whether
`--max-results` capped it, solves spent, and a hash of the output file).
A run that collects nothing writes neither, so it never replaces your
previous good file. The same article listed twice (same URL, or the same
id under another slug) is fetched once. A bad `--out` (missing folder, a
directory) is refused with exit 2 before anything is fetched.

| Exit | Meaning |
|---|---|
| `0` | complete |
| `6` | partial: rows were written, but the run did not finish cleanly — `stop_reason` says why (`blocked`, `rate_limited`, `remote_api_error`, `failed_pages`, `rejected_rows`, `parse_error`, `fetch_error`, `pagination_stalled`, `interrupted`) |
| `3` | blocked or throttled, no rows |
| `4` | confirmed empty selection or only not-found articles |
| `5` | nothing could be read due to fetch, parse, or remote-service failure; no rows |
| `2` | bad usage, including input where every URL was skipped |
| `1` | crash (a bug; please report it) |
| `130` | stopped with Ctrl+C before any article was read; nothing written (after that, Ctrl+C saves what was read as exit `6`, `stop_reason: interrupted`) |

## Comparing runs

`diff_runs.py old.json new.json` compares two complete runs by `sku`:
articles added and removed, articles whose content changed (`changed`:
title, author, summary, dates, section/word/source counts) and articles
whose view/like/fork counters moved (`counters_changed`).
`--fail-on-change` exits 1 on a content change only; counters move on
almost every run and never fail it. A refused comparison exits 2, so a
script can tell "not compared" from "changed". It refuses comparisons that would mislead:
two runs of different selections (including the full URL list and limit),
or a `.meta.json` that does not match
its file. When a run was capped by `--max-results`, an article missing
from the new run is listed as `left_selection` (it dropped out of the
top N), not as removed. `--json` prints the diff as JSON.

## Options

Same flags for all three engines. Credentials go in `.env`
(`PERPLEXITY_CDP_ENDPOINT`, `TWOCAPTCHA_KEY`, `PERPLEXITY_PROXY`), never on
the command line.

| Option | Default | |
|---|---|---|
| `--url` / `--urls-file` / `--discover TOPIC` | | what to scrape, in that order of precedence; only `top` has Discover items for an anonymous visitor. `PERPLEXITY_URL` in `.env` fills `--url` only when neither `--urls-file` nor `--discover` is given |
| `--max-results` | 30 | articles to fetch |
| `--delay-between-pages` | 2s | pause between articles and between feed pages |
| `--format` / `--out` | json / `perplexity_results.<format>` | output format and path |
| `--cdp-endpoint` | `PERPLEXITY_CDP_ENDPOINT` | connect to a Scraping Browser API profile instead of launching a browser |
| `--scraper-api` | off | no browser: fetch through 2Captcha's Scraper API, routed through that profile (needs `TWOCAPTCHA_KEY`) |
| `--proxy` / `--proxy-file` / `--proxy-shuffle` | `PERPLEXITY_PROXY` | one proxy or a rotating pool, for a local browser |
| `--proxy-block-retries` | 3 | proxy failures in a row before that proxy is dropped from the pool |
| `--solve-captcha` | when-blocked | `off` disables the Browser API's own captcha auto-solve; there is no local solver |
| `--max-solves` / `--min-score` | 8 / 0.3 | kept for the local solver, which is disabled; they change nothing today and do not cap the Browser API's own charges |
| `--retries` / `--retry-delay` | 2 / 3s | navigation retries per article |
| `--fingerprint` / `--fp-tags` / `--fp-country` | off | apply a 2Captcha Fingerprint API user agent (local browsers only); `--fp-tags Windows,Chrome` takes comma-separated tags, all of which must match |
| `--dump-html` | off | save each page's HTML next to the output, for debugging |
| `--allow-empty` | off | write an output file even when nothing was found |
| `--headless` / `--headful` | headless | show the browser window |

A URL that is not an article, or whose path `robots.txt` disallows, is
logged and skipped, never requested. Run any engine with `--help` for the
full list.

## Engines

- **Playwright** (`playwright_scraper.py`) is the recommended engine,
  with the Scraping Browser API or a local Chromium.
- **Puppeteer** (`puppeteer_scraper.py`, via pyppeteer) supports the same
  two modes and was verified live the same way. pyppeteer itself is no
  longer maintained, and its bundled Chromium no longer starts on current
  macOS: locally it uses an installed Google Chrome, or the binary in
  `PYPPETEER_EXECUTABLE_PATH`.
- **Selenium** (`selenium_scraper.py`) runs a local Chrome only.
  chromedriver cannot authenticate a Scraping Browser endpoint (the run
  exits 2 before fetching; use `--scraper-api` instead), and its
  `--proxy-server` cannot use a proxy password (the credentials are
  stripped, with a warning).

Install one engine per virtualenv (`requirements-playwright.txt`,
`requirements-puppeteer.txt`, `requirements-selenium.txt`). Their
dependencies conflict with each other.

All three engines share one fetch loop (`page_flow.py`), so they agree on
results, exit codes and when money is spent. Docker:
`docker build -t perplexity-scraper .` gives an image with Playwright and
Chromium.

## Development

```bash
python3 smoke_test.py            # offline checks, no network, no engine needed
python3 .github/ci_checks.py     # credential scan
python3 -m unittest discover -s tests -p test_regressions.py  # failure and recovery scenarios
```

Parser checks run on real captures in `tests/fixtures/`. CI runs the
offline suite on Python 3.9 and 3.12, installs the built wheel outside
the checkout, builds the Docker image and launches Chromium in it, and
runs each engine in its own virtualenv. `TESTING.md` describes live
testing with real credentials; `CHANGELOG.md` has the history.

## FAQ

### Does Perplexity have a public API?

This repository does not use one. It reads the site's own article API
(`/rest/article/`), called with `fetch()` from inside the article page in
a Scraping Browser API session, and the Discover feed the same way; the
page's HTML is never parsed, because its meta tags are the same on every
page.

### Is there a Perplexity scraper API?

No hosted API: this is a command-line tool you run yourself, and one command
writes the rows to JSON or CSV with a `.meta.json` file beside them that
records whether the run completed. To run it on a schedule, put the
[Quick start](#quick-start) command in cron or a CI job.

### Is it legal to scrape perplexity.ai?

This is not legal advice. Scraping public pages is permitted in many
jurisdictions, but perplexity.ai's terms of service, copyright in the
articles and data-protection law differ between countries. The tool reads
only published articles, skips any URL whose path `robots.txt` disallows,
and does not log in. Keep `--delay-between-pages` at 2 s or more and do not
collect personal data without a lawful basis.

### Why does Perplexity block headless browsers or datacenter IPs?

Cloudflare kept every local browser tried on its challenge page, and on
2026-10-01 every request from the Scraper API's own pool got the same
challenge. Through a US Scraping Browser API profile the challenge clears
and the article API answers; the API itself also throttles bursts (at a
0.5 s delay it refused after 13 articles). A run that stays on the
challenge exits 3, blocked, never as an empty result.

### How do I run the Perplexity scraper on a server?

As in the [Quick start](#quick-start), with `PERPLEXITY_CDP_ENDPOINT` in
`.env`: the browser runs remotely, so the server needs no display. With `--scraper-api` and `TWOCAPTCHA_KEY`
no browser is installed at all. A profile serves one session at a time, so
do not start two runs on it at once. Branch on the exit code and on
`status` in the `.meta.json`.

### What fields does the scraper return?

24 columns per article, in the same order in JSON and CSV: `sku`,
`category` (the Discover topic), `title`, `author`, `summary`,
`published_at`, `updated_at`, `read_time_minutes`, `view_count`,
`like_count`, `fork_count`, `sources_json` (every cited source),
`source_count`, `section_count`, `word_count`, `product_url`, `slug` and
`image_url`, plus the family's shared columns. See
[Output columns](#output-columns).

### How often does it break when perplexity.ai changes?

A canary reads five Discover articles and one classic Page over a Scraping
Browser API profile every week. It was green to 2026-10-15, could not run
from then to 2026-11-30 because its secret was not set (so those red runs
tested nothing about the site), and was green again on 2026-12-02. Fixes are recorded in [CHANGELOG.md](CHANGELOG.md).

## Related scrapers

Same CLI conventions, same output contract (one row per item, JSON or CSV, a `.meta.json` sidecar and shared exit codes):

- [Quora scraper](https://github.com/2scraper/quora-scraper) — Answers from question pages, topic feeds and profiles…
- [Goodreads scraper](https://github.com/2scraper/goodreads-scraper) — Lists, author books, search, full book pages and every…
- [Hacker News scraper](https://github.com/2scraper/hackernews-scraper) — Story lists, whole comment trees and profiles from Hacker…
- [Medium scraper](https://github.com/2scraper/medium-scraper) — Tag feeds, day archives, author pages and full story text…
- [Snapchat scraper](https://github.com/2scraper/snapchat-scraper) — Public Snapchat profiles, Spotlight engagement and story…
- [TikTok Ads scraper](https://github.com/2scraper/tiktok-ads-scraper) — EU and EEA ads from the TikTok Ad Library

All scrapers: [github.com/2scraper](https://github.com/2scraper) · Need another site? [Open a request](https://github.com/2scraper/.github/issues/new?title=%5BScraper%20request%5D%20)

## Licence

MIT, see `LICENSE`.
