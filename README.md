# How to Scrape Saramin: South Korea Job Postings with Employer, Region, Contract, Salary in KRW and Full Text (Saramin API)

> **Run it now, no code: [saramin-jobs-scraper on the Apify Store](https://apify.com/bibian/saramin-jobs-scraper)** &nbsp;|&nbsp; $0.002 per job posting ($2.00 per 1,000) &nbsp;|&nbsp; no login, no proxy to set up

Saramin scraper: South Korea job postings from saramin.co.kr with employer, region, contract, salary in KRW and full text, as JSON, CSV or Excel, with no login. [Saramin](https://www.saramin.co.kr/) (사람인) is one of the largest job boards in South Korea: it listed about 199,000 postings on 7 December 2026. The site shows its postings as a searchable list, not as a file you can download. This guide shows how to export them as a clean dataset instead of writing a scraper: one row per posting with the employer and its Saramin page, the region and the district, the contract (`정규직`, `계약직`, `인턴직`, `아르바이트`), the experience and the education asked, the salary in won with its period (year, month, day or hour) when the posting states one, the publication and closing times, the address with its postal code, the benefits, the keywords of the job and, on request, the full text. It filters by keyword in Korean or English, region, experience or contract, or reads any search address copied from the site. It uses a free-to-try Apify Actor, from the console or from code, with nothing to configure.

Searches this page answers: Saramin scraper, Saramin API, saramin.co.kr job postings dataset, Korean jobs data, how to scrape Saramin, 사람인 채용 data, jobs in Seoul data, jobs in Busan data, Korean salaries in won, part-time jobs in Korea, monitor new Korean jobs daily.

## What you get from the Saramin scraper

- **Search like on the site, or paste a search.** Type keywords (Korean or English), one or several regions, an experience level (entry level or experienced), a contract and an order, or paste the address of any search of the site: a keyword search, a list by region, a list by job category or a district link. With nothing typed in, the run reads the newest postings of the whole site.
- **The posting opened on every row.** By default the Actor opens each posting, one per second, to add the salary with its period, the exact publication and closing times, the address with its postal code, the work schedule, the benefits, the industry and the company type: the ten-posting tests below took 16 to 26 seconds. A list-only run (`includeDetails` off) reads 100 postings per request, the list line only.
- **The salary as a number, with its period, when the posting states one.** `연봉 4,000 만원` becomes `40000000` KRW a `year`, `월급 300 만원` becomes `3000000` a `month`, `시급 11,000 원` becomes `11000` an `hour`; `salaryText` keeps the site's words either way. Most postings say `면접 후 결정` (decided at the interview): no number then, and nothing is guessed.
- **Region and district on every row.** `region` groups the postings by region (`서울`, `부산`, `경기`), `city` by district (`강남구`, `포항시 북구`).
- **Contract, experience and education as fields.** `employmentType` is the unified value (`full_time`, `part_time`, `contract`, `temporary`, `freelance`, `internship`), `employmentTypeLabel` keeps the site's words, `experienceLevel` and `educationLevel` are printed as the list shows them.
- **A daily watch that charges only for what is new.** Tick `onlyNew` and schedule the Actor: each run delivers, and bills, only the postings no earlier run of that search delivered.
- **No contact data.** The contact person and the phone number Saramin prints on a posting are never read; e-mail addresses, phone numbers, KakaoTalk ids and named contacts are removed from titles and descriptions, and an employer named like a private person is left out.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (five postings from a live run on 8 December 2026, 06:35 UTC, the part-time run below with the full text on, descriptions shortened to 300 characters, no personal data) is in [`sample-output.json`](sample-output.json).

## Output fields

The unified job fields (the same names as the other job scrapers in this series, following schema.org `JobPosting`) come first; the Saramin fields come after them.

| Field | What it is |
|---|---|
| `id`, `sourceId`, `source` | Stable identifier (`saramin.co.kr:<number>`), the posting number of the site, and `saramin.co.kr`; the same from one run to the next |
| `url`, `title` | The posting's page on Saramin (the link to cite) and the title as published |
| `companyName`, `confidentialCompany`, `companyUrl` | The employer; `null` with `true` when its name is withheld or when it is named like a private person; its company page on Saramin |
| `locationLabel`, `city`, `region`, `postalCode`, `country` | The place as the site prints it (`서울 송파구`), the district (`송파구`), the region (`서울`), the postal code of the address (with opened postings), and `KR`. A posting open in several places has a region only when the site lists it first, and no `city` |
| `remote` | `remote`, `hybrid`, `onsite` or `unknown`: Saramin has no remote flag, so only the words of the title and the text count (`재택근무`, `하이브리드`, `주 2일 재택`) |
| `employmentType`, `employmentTypeLabel` | `full_time`, `part_time`, `contract`, `temporary`, `freelance`, `internship` or `unknown`; a posting that offers two contracts (`정규직·계약직`) is `unknown`, and the label keeps the site's words |
| `salaryText` | The pay as printed (`시급 11,000 원`, `월급 240 만원`, `면접 후 결정`) |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | The amount in won as a number, `KRW`, and `year`, `month`, `day` or `hour`. Empty when the posting says `면접 후 결정`, `회사내규에 따름` (company scale) or gives no figure |
| `datePosted`, `validThrough` | Start and end of the posting, ISO 8601 in UTC (the site prints Korean time, UTC+9). `validThrough` is `null` for a posting that runs until filled (`채용시`, `상시채용`): see `deadlineLabel` |
| `experienceLevel`, `experienceYearsMin`, `experienceYearsMax` | The experience as the list prints it (`경력3년↑`, `경력 4~12년`, `신입·경력`, `경력무관`) and its years when it states them |
| `educationLevel` | The education as printed (`대졸↑`, `초대졸↑`, `학력무관`) |
| `industry`, `skills` | The industry of the employer (`세무·회계`, `학원·어학원`) and the keywords of the job the site lists (`바리스타`, `전산회계`...) |
| `dateModified`, `deadlineLabel` | The day the site says the posting was modified (when it prints that instead of a registration day), and the closing words when there is no closing day |
| `workSchedule`, `jobGrade`, `address`, `applyMethod`, `benefits` | With opened postings: the working days and hours, the grade, the street address, the ways to apply (`사람인 입사지원`, `홈페이지 지원`), the benefits the employer lists |
| `companyType`, `companyWebsite` | With opened postings: the type (`중소기업`, `주식회사`) and the website of the employer, when it gave them |
| `description`, `descriptionImages` | With full descriptions: the plain text, and the pictures of postings made of an image (`description` is then `null`) |
| `searchUrl`, `scrapedAt` | The address you pasted when the posting came from one, and the extraction time |

Five real rows from the part-time test run (the whole country, titles shortened):

| Title | Employer | Region / district | Contract | Stated pay | Published |
|---|---|---|---|---|---|
| 플로리스트 신입/경력 채용 | 더그루W | 부산 / 남구 | part_time | `시급 10,320 원`: 10,320 KRW an hour | 2026-12-08 |
| F45 문정에서 즐겁게 일하실 매니저님을 찾아요 | 주식회사 핑크래빗 | 서울 / 송파구 | part_time | `시급 11,000 원`: 11,000 KRW an hour | 2026-12-08 |
| 초등 영어선생님 모십니다(2시반-4시반) | 센텀영수학원 | 경북 / 포항시 북구 | unknown (`정규직·계약직`) | `면접 후 결정`: no figure | 2026-12-08 |
| [양산/통도사] [순지카페] 바리스타 정직원, 아르바이트 모집 | (주)통도 | 경남 / 양산시 | unknown (`정규직·아르바이트`) | `월급 240 만원`: 2,400,000 KRW a month | 2026-12-08 |
| 세무법인 부가세 신고기간 지원해주실 단기근로자분 모십니다. | 월드세무법인 안산지점 | 경기 / 안산시 단원구 | part_time | `시급 10,700 원`: 10,700 KRW an hour | 2026-12-08 |

Four of the five rows state a pay (three hourly wages and one monthly pay; the ten rows of the test add a daily pay). The third and the fourth rows offer two contracts, so their `employmentType` is `unknown` and `employmentTypeLabel` keeps the site's words (`정규직·계약직`, `정규직·아르바이트`). The amount is the pay as the posting states it: the Actor does not convert an hourly wage into a monthly one.

## Use cases

- **Watch the Korean job market.** Which companies hire, in which region and district, for which role, with the contract, the experience asked and the dates on every posting.
- **Benchmark pay where it is stated.** `salaryMin`, `salaryMax` and `salaryPeriod` give the pay in KRW as a number when the posting states it: hourly wages of part-time jobs are the clearest case.
- **Feed a job alert or an aggregator.** A stable `id`, the publication time (`datePosted`), the closing time (`validThrough`) and the posting's page (`url`) on every row, and `onlyNew` so each scheduled run only pays for fresh postings.
- **Build a recruitment or sales lead list.** Every posting names the company behind it, with its Saramin page, industry, company type and website when the employer gave one.
- **Count postings by region or district.** `region` and `city` are columns, so a market report is one group-by.
- **Copy a search from the site.** Run a search on saramin.co.kr (a keyword, a region, a job category, filters), copy the address bar into **Search URLs** and get exactly the postings that page lists.

## Input

| Field | What it does |
|---|---|
| `searchUrls` | Search pages of saramin.co.kr: `/zf_user/search/recruit?searchword=개발자&loc_mcd=101000`, the lists by region (`/zf_user/jobs/list/domestic?loc_mcd=105000`) and by job category (`/zf_user/jobs/list/job-category?cat_kewd=139`), and the links of a district (`/zf_user/area-recruit/area-list/area/105040`). The filters written in the address are applied as the site does; the page number is ignored, the Actor reads every page itself. A parameter the Actor does not know is named in the log. A posting page, a company page or another site is refused with a clear message. |
| `keywords` | A job title, skill or field in Korean or English: `개발자`, `마케팅`, `python`, `간호사`. Several searches at once: separate them with a comma. |
| `location` | A region, in English or Korean: `Seoul` (서울), `Gyeonggi` (경기), `Busan` (부산), `Incheon`, `Daegu`, `Daejeon`, `Gwangju`, `Ulsan`, `Sejong`, `Gangwon`, `Chungbuk`, `Chungnam`, `Jeonbuk`, `Jeonnam`, `Gyeongbuk`, `Gyeongnam`, `Jeju`. Several regions: separate them with a comma. An unknown name stops the run with the list. For a district, paste a search address. Empty means the whole country. |
| `experience` | `any`, `entry` (신입) or `experienced` (경력). A posting that accepts both is in both lists. |
| `employmentType` | `any`, `full_time` (정규직), `contract` (계약직), `internship` (인턴직), `part_time` (아르바이트) or `temporary` (파견직). A posting that offers two contracts is in both lists. |
| `sortBy` | `newest` (default) or `relevance`, for the searches you fill in. A pasted address keeps its own order. |
| `maxItems` | The run stops once this many postings are saved (default 50; the whole site held about 199,000 postings on 7 December 2026). |
| `onlyNew` | For scheduled runs: skip postings an earlier run of this same search already delivered. The memory is a key-value store in your own Apify account. |
| `includeDetails` | On by default: open each posting (one request per second) to add the salary with its period, the exact publication and closing times, the address and postal code, the work schedule, the benefits, the industry and the company type. Off, no posting is opened: 100 postings per request, the list line only. |
| `includeDescriptions` | Off by default: read the text of each posting (one more request each) into `description`. |

The fields make a search of their own when you fill them in next to a pasted address; they do not narrow it. Leave everything empty to read the newest postings of the whole site.

Ready-to-copy inputs. The three searches below were run on the Apify cloud on 8 December 2026 (06:34 to 06:38 UTC) with `maxItems` lowered to 10 (5 for the last one) and nothing else changed.

The pre-filled input of the Actor: a search address pasted from the site ("개발자", developer, in Seoul, newest first). The test returned 10 postings, without the text, in 16 seconds for $0.0225 at the free-plan price: 9 in the Seoul region and 1 in Gyeonggi, 6 `full_time`, 2 `freelance`, 1 `temporary` and 1 `unknown`, published on 7 and 8 December. None of the 10 stated a salary figure (all `면접 후 결정`), and 2 of them list several places, so they have no `city`:

```json
{
  "searchUrls": [
    "https://www.saramin.co.kr/zf_user/search/recruit?searchword=%EA%B0%9C%EB%B0%9C%EC%9E%90&loc_mcd=101000&recruitSort=reg_dt"
  ],
  "maxItems": 50
}
```

Part-time jobs of the whole country, with the full text, charged only for what is new (the run behind [`sample-output.json`](sample-output.json); set it on a daily schedule). The test returned 10 postings with salary, dates, address and text in 26 seconds for $0.0225: from 9 different regions, 6 `part_time` and 4 `unknown` (two-contract postings such as `정규직·아르바이트`), all published on 8 December, 8 with a stated pay (5 hourly wages from 10,320 to 12,000 won, 2 monthly pays of 510,000 and 2,400,000 won, 1 daily pay of 160,000 won) and 2 `면접 후 결정`. It was the first run of that search, so the memory was empty and nothing was skipped; by design the next run leaves those ten out:

```json
{
  "employmentType": "part_time",
  "includeDescriptions": true,
  "onlyNew": true,
  "maxItems": 200
}
```

Marketing jobs in Busan, matched by keyword: this is the input of [`examples/run.js`](examples/run.js) and [`examples/run.py`](examples/run.py), run for real with `maxItems` at 5. The test returned 5 postings in 9 seconds for $0.0125: all in the Busan region, published on 8 December, 3 `full_time`, 1 `contract` and 1 `unknown`, 2 with a stated pay (30,000,000 and 40,000,000 won a year) and 3 `면접 후 결정`; 4 of the 5 name no district, only the region:

```json
{
  "keywords": "마케팅",
  "location": "Busan",
  "maxItems": 50
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/saramin-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with the developer search in Seoul and 50 postings; type keywords and a region and the run searches that instead.
2. Add keywords, a region, an experience level or a contract, or paste a Saramin search address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily watch, open **Schedules**, create a daily schedule for the Actor, and tick **Only new results**.

### 2. Apify API with JavaScript

Nothing to install: Node 18 or later has `fetch`.

```bash
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
// Minimal example: run the saramin-jobs-scraper Actor on the Apify API and print five job postings.
// Usage: APIFY_TOKEN=... node run.js   (Node 18 or later, no dependency: it uses the built-in fetch)
const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const API = 'https://api.apify.com/v2';
const ACTOR = 'bibian~saramin-jobs-scraper'; // the API writes owner~name
const headers = { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' };

// Marketing jobs ("마케팅") in Busan. Five postings keep this test quick and cheap: raise maxItems for a real export.
const input = {
    keywords: '마케팅',
    location: 'Busan',
    maxItems: 5,
};

async function api(path, options = {}) {
    const response = await fetch(`${API}${path}`, { headers, ...options });
    if (!response.ok) {
        throw new Error(`Apify API answered ${response.status} for ${path}: ${(await response.text()).slice(0, 200)}`);
    }
    return response.json();
}

async function main() {
    // 1024 MB is enough for this Actor and keeps the start fee low.
    let { data: run } = await api(`/acts/${ACTOR}/runs?memory=1024`, { method: 'POST', body: JSON.stringify(input) });
    console.log(`Run ${run.id} started`);

    // The API holds each of these requests for up to 60 seconds while the run is going.
    const finished = ['SUCCEEDED', 'FAILED', 'ABORTED', 'TIMED-OUT'];
    while (!finished.includes(run.status)) {
        ({ data: run } = await api(`/actor-runs/${run.id}?waitForFinish=60`));
    }
    if (run.status !== 'SUCCEEDED') {
        throw new Error(`Run ${run.id} ended with status ${run.status}`);
    }

    const jobs = await api(`/datasets/${run.defaultDatasetId}/items?clean=true&limit=5`);
    console.log(`${jobs.length} job postings`);
    for (const job of jobs) {
        // Most postings say "면접 후 결정" (decided at the interview): salaryMin and salaryMax are null then, and salaryText keeps the words.
        const pay = job.salaryMin ? `${job.salaryMin}-${job.salaryMax ?? '?'} ${job.salaryCurrency}/${job.salaryPeriod}` : `pay not stated (${job.salaryText ?? 'no text'})`;
        const posted = (job.datePosted ?? '').slice(0, 10) || 'date not stated';
        const place = [job.city, job.region].filter(Boolean).join(', ') || 'place not stated';
        console.log(`${job.title} | ${job.companyName ?? 'employer hidden'} | ${place} | ${job.employmentType} | ${pay} | posted ${posted}`);
    }
}

main().catch((error) => {
    console.error(error.message);
    process.exit(1);
});
```

The same file is [`examples/run.js`](examples/run.js). If you prefer a client library, the official `apify-client` package does the start and the wait in one call.

### 3. Apify API with Python

```bash
pip install requests
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
"""Minimal example: run the saramin-jobs-scraper Actor on the Apify API and print five job postings.

Usage: APIFY_TOKEN=... python run.py   (pip install requests)
"""
import os
import sys

import requests

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

API = "https://api.apify.com/v2"
ACTOR = "bibian~saramin-jobs-scraper"  # the API writes owner~name
HEADERS = {"Authorization": f"Bearer {token}"}

# Job titles are Korean: the Windows console code page cannot print them, so write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

# Marketing jobs ("마케팅") in Busan. Five postings keep this test quick and cheap: raise maxItems for a real export.
run_input = {
    "keywords": "마케팅",
    "location": "Busan",
    "maxItems": 5,
}


def api(path, **kwargs):
    response = requests.request(headers=HEADERS, url=f"{API}{path}", timeout=90, **kwargs)
    response.raise_for_status()
    return response.json()


# 1024 MB is enough for this Actor and keeps the start fee low.
run = api(f"/acts/{ACTOR}/runs?memory=1024", method="POST", json=run_input)["data"]
print(f"Run {run['id']} started")

# The API holds each of these requests for up to 60 seconds while the run is going.
while run["status"] not in ("SUCCEEDED", "FAILED", "ABORTED", "TIMED-OUT"):
    run = api(f"/actor-runs/{run['id']}?waitForFinish=60", method="GET")["data"]
if run["status"] != "SUCCEEDED":
    sys.exit(f"Run {run['id']} ended with status {run['status']}")

jobs = api(f"/datasets/{run['defaultDatasetId']}/items?clean=true&limit=5", method="GET")
print(f"{len(jobs)} job postings")
for job in jobs:
    # Most postings say "면접 후 결정" (decided at the interview): salaryMin and salaryMax are None then, and salaryText keeps the words.
    if job.get("salaryMin"):
        pay = f"{job['salaryMin']}-{job.get('salaryMax') or '?'} {job.get('salaryCurrency')}/{job.get('salaryPeriod')}"
    else:
        pay = f"pay not stated ({job.get('salaryText') or 'no text'})"
    posted = (job.get("datePosted") or "")[:10] or "date not stated"
    place = ", ".join(part for part in (job.get("city"), job.get("region")) if part) or "place not stated"
    print(f"{job['title']} | {job.get('companyName') or 'employer hidden'} | {place} | {job.get('employmentType')} | {pay} | posted {posted}")
```

The same file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because Korean titles hold characters the default code page cannot print.

## Pricing

Pay per result: **$0.002 per job posting** ($2.00 per 1,000 postings), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; the higher paid Apify plans get lower ones (the price list the API returned goes down to $0.0016 per posting, $1.60 per 1,000, and $0.002 per GB; the Store page shows the one for your plan). A run that saves 100 postings costs about $0.20 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, and the three test runs on 1 GB all finished without trouble. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (8 December 2026); the [Store page](https://apify.com/bibian/saramin-jobs-scraper) is the reference.

## Limits and honest notes

- **Most postings do not state a pay.** They say `면접 후 결정` (decided at the interview), `회사내규에 따름` (company scale) or `추후 협의`, and `salaryMin`, `salaryMax` and `salaryPeriod` stay empty: the Actor's own count is about one posting in ten with a figure. The tests range from 0 of the 10 rows of the developer search to 2 of 5 for marketing in Busan and 8 of 10 for part-time jobs, whose employers usually state an hourly wage. Nothing is estimated.
- **A weekly pay has no period in the schema.** `주급` is kept as text in `salaryText`, no amount is given. And the list shows a bare amount (`3,800 만원`) with no period: with `includeDetails` off it stays in `salaryText` and is never turned into a number.
- **`employmentType` is `unknown` for two-contract postings.** A posting that offers `정규직·계약직` or `정규직·아르바이트` has no single contract: 1 of the 10 rows of the developer search and 4 of the 10 part-time rows. Read `employmentTypeLabel`, which keeps the site's words.
- **Some rows have no district.** A posting listed for several places has a `region` only when the first place is a region, and no `city`: 2 of the 10 rows of the developer search and 4 of the 5 Busan rows. `locationLabel` keeps all the places, and `address` (with opened postings) has the street address; a label with two places can still end with a `city` when the posting gives its address (the second row of the sample: `서울 송파구, 서울전체`, city `송파구`).
- **About one posting in four is a picture.** Its `description` is `null` and `descriptionImages` holds the links of the pictures. All 10 part-time rows had text. The text is off by default, because it costs one more request per posting.
- **`remote` was `unknown` on all 20 rows of the two ten-posting tests.** Saramin has no remote flag: only the words of the title and the text count, and a posting that says nothing stays `unknown`.
- **Dates are in UTC.** The site prints Korean time (UTC+9); `datePosted` and `validThrough` are converted. A posting that runs until filled has `validThrough` `null` (1 of 10 in both tests), and `deadlineLabel` holds the site's words.
- **Hidden keywords.** Some employers hide invisible keywords (white text) at the end of a posting: they are dropped from `description`. A description longer than 100,000 characters is cut there.
- **Texts are in Korean.** Titles and descriptions are as published, mostly in Korean, some in English. Keywords written in Korean find more postings than English ones. The fields (`remote`, `employmentType`) are in English.
- **Contacts.** The contact person and the phone number Saramin prints on a posting are never read. E-mail addresses, Korean phone numbers, KakaoTalk ids and `담당자 : name` lines are removed from the texts on a best-effort basis: a name in a sentence with no contact word around it cannot be told from any other noun. An employer named like a private person (a family name and a given name) is left out (`companyName` `null`, `confidentialCompany` `true`); a brand that begins with a family name is not taken for a person, and a rare given name can slip through. The five rows of the sample were checked by hand and by pattern, and hold none.
- **A full read is long.** The site lists 100 postings per page, about 2,000 pages for the whole site. Without opening the postings, 1,000 postings take well under a minute; with them, one request per posting at about one per second. Use filters to read what you need.
- **Credit.** Saramin is a site of its own operator. The `url` field is the link to the posting on the site.
- This is an unofficial tool, not affiliated with Saramin. Check the rules that apply to your use of the data, for example the Korean Personal Information Protection Act.

## FAQ

**Do I need an account, cookies or a proxy?**
No. The Actor reads publicly visible postings only. If the site ever refuses a plain request, the Actor retries through Apify's proxies by itself.

**Why is the salary empty on most rows?**
Most Saramin postings say `면접 후 결정` (decided at the interview) or `회사내규에 따름` (company scale): there is no figure to read. `salaryText` keeps the words.

**Why is `employmentType` `unknown`?**
The site lists two contracts (`정규직·계약직`), or a kind that has no value in the schema (overseas jobs, military-service positions). `employmentTypeLabel` keeps the site's words.

**Can I search in English?**
Yes for keywords written in the posting (`python`, `java`, `marketing`); most postings are in Korean, so Korean keywords find more. Regions accept English names.

**Can I paste a search from the site?**
Yes: a keyword search, a list by region, a list by job category or a district link. The page number is ignored.

**How do I get only new postings every day?**
Tick `onlyNew` and schedule the Actor daily. Each run delivers, and charges, only what no earlier run of the same search already delivered.

**Can I contact the recruiter through the data?**
No. The Actor collects no recruiter name, e-mail address or phone number. Open the posting `url` to apply.

**Can I export to Excel or a database?**
Yes: JSON, CSV, Excel and XML downloads, the Apify API, or integrations such as Google Sheets, webhooks and Zapier.

## Related Actors

- [Wanted Scraper · Korea Jobs & Salaries](https://apify.com/bibian/wanted-kr-jobs-scraper): wanted.co.kr, the job board of Korean startups and tech companies, with each company's average salary and headcount next to the posting.
- [Asia Pacific Jobs Scraper · AU, NZ & Singapore](https://apify.com/bibian/asia-pacific-jobs-scraper): SEEK (Australia, New Zealand) and MyCareersFuture (Singapore) in one run.

## Feedback

Need another board, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.
