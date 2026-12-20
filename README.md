![Greenhouse Jobs Scraper: $1.25 per 1,000 jobs, 59% of jobs came with a salary in a test of 42 companies, only new jobs on scheduled runs](https://raw.githubusercontent.com/jonkermoo/greenhouse-jobs-scraper/main/assets/readme/hero.png?v=1)

**[Try it free on Apify](https://apify.com/datacrush/greenhouse-jobs-scraper)**

## What does Greenhouse Jobs Scraper do?

It turns the career pages of companies that hire through Greenhouse into a spreadsheet. Type a company name and get its open jobs with **salary, location, department, dates, full description and link**, as Excel, CSV or JSON, or through the API.

- **Pay only for results.** Companies that aren't found, unclear names and duplicates are free, and the run tells you why a company was skipped.
- **Just type the name.** Company names, websites and Greenhouse links all work.
- **Scrape what you need:** every job, or only certain titles, places, remote jobs or recent posts.
- **More salaries.** Some companies write the pay only in the job text. You get those too, marked so you can tell them apart.
- **Only new jobs.** Run it daily and get only jobs you haven't received before.

No code and no Greenhouse account needed. Sign in to Apify to run it.

## Use it from code

Node (`npm install apify-client`):

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const run = await client.actor('datacrush/greenhouse-jobs-scraper').call({
  companies: ['Discord', 'Figma'],
  titleKeywords: ['engineer'],
  maxJobs: 20,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

Or one HTTP request:

```bash
curl -X POST "https://api.apify.com/v2/acts/datacrush~greenhouse-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"companies": ["Discord", "Figma"], "titleKeywords": ["engineer"], "maxJobs": 20}'
```

## What data can you get from Greenhouse?

![Table of real jobs with company, title, location, pay range, currency and posting date](https://raw.githubusercontent.com/jonkermoo/greenhouse-jobs-scraper/main/assets/readme/output.png?v=1)

| Group | Fields |
|---|---|
| **Job** | Title, company, department, location, offices, remote or not, language |
| **Pay** | Lowest and highest pay, currency, per year, month or hour, and every published range |
| **Dates** | First published, last updated, application deadline |
| **Description** | Full text, clean and as HTML |
| **Links and IDs** | Job page, company job board, job and requisition IDs |
| **Extra fields** | Anything else the company publishes, such as employment type |

<details>
<summary>Example row (JSON, shortened)</summary>

```json
{
  "company": "Discord",
  "title": "Account Executive, Media & Entertainment",
  "location": "Los Angeles Metropolitan Area or New York City Metropolitan Area",
  "isRemote": false,
  "departments": ["Advertising Solutions"],
  "salaryMin": 272000,
  "salaryMax": 306000,
  "salaryCurrency": "USD",
  "salaryPeriod": "year",
  "salarySource": "pay range",
  "postedAt": "2026-11-19T21:12:00-05:00",
  "url": "https://job-boards.greenhouse.io/discord/jobs/8945798002"
}
```

</details>

## What can you use it for?

**Follow new jobs at companies you like** (schedule it daily)

```json
{ "companies": ["Stripe", "Anthropic", "Reddit"], "titleKeywords": ["engineer", "developer"], "remoteOnly": true, "onlyNew": true, "maxJobs": 500 }
```

**Compare pay for one role in one city**

```json
{ "companies": ["Airbnb", "Lyft", "Pinterest"], "titleKeywords": ["product manager"], "locations": ["San Francisco"] }
```

**See where a competitor is hiring**

```json
{ "companies": ["www.figma.com"], "maxJobs": 1000 }
```

## How to scrape Greenhouse jobs

1. Open [Greenhouse Jobs Scraper on Apify](https://apify.com/datacrush/greenhouse-jobs-scraper) and click **Try for free**.
2. Type company names, websites or Greenhouse links into **Companies**.
3. Click **Start**.
4. Download the results, or send them to Google Sheets, Make, Zapier, n8n or your own app.

## Pricing

You pay per saved job, with no start fee, and companies that aren't found are free. See [current rates on Apify](https://apify.com/datacrush/greenhouse-jobs-scraper/pricing).

## Settings

| Setting | Field | Default | What it does |
|---|---|---|---|
| **Companies** | `companies` | required | Names, websites or Greenhouse links. A link to a single job works too. |
| **Job title keywords** | `titleKeywords` | `[]` | Keeps only jobs whose title matches at least one entry. All words of that entry must be in the title. |
| **Locations** | `locations` | `[]` | Keeps only jobs in these cities, states or countries. |
| **Remote jobs only** | `remoteOnly` | `false` | Keeps jobs marked remote in the location, the title or the company's workplace field. |
| **Posted in the last ... days** | `postedWithinDays` | none | Keeps only recent jobs. |
| **Maximum jobs** | `maxJobs` | `100` | The most jobs the run saves, across all companies. |
| **Only new jobs since the last run** | `onlyNew` | `false` | Skips jobs you already received with the same filters. |
| **Skip titles with these words** | `excludeKeywords` | `[]` | Leaves out titles such as senior or intern. |
| **Maximum jobs per company** | `maxJobsPerCompany` | `0` | Stops one big company from using up your limit. `0` is no limit. |
| **Include full job descriptions** | `includeDescription` | `true` | On by default, same price. Turn it off for smaller files. |
| **Memory name** | `monitorName` | none | Keeps one memory for "only new" when you change filters. |

## How does it compare with other Greenhouse scrapers?

| | **This scraper** | Others we tested |
|---|---|---|
| Cost of 1,000 jobs with descriptions | **$1.25** | $0.96 to $2.01 |
| Salaries found, 23 jobs that publish one | **23** | 0 to 23 |
| Time for those 23 jobs | **About 3 s** | 3 to 6 s |

<details>
<summary>How we measured</summary>

- **When and where:** 19 and 20 December 2026, on the Apify platform, on a free plan.
- **Scrapers:** six Greenhouse job scrapers from Apify Store, one run each on Discord's 23 open jobs. This scraper ran twice, in 2.5 and 3.2 seconds. With single runs, treat small time differences as a tie.
- **Salaries:** three of the six returned all 23, one returned 10 because it limits free plans to 10 jobs, one returned 1 and one has no salary fields. For one of them we turned on its option for pay details.
- **Cost:** list prices on Apify's free plan, with start fees and descriptions. Prices can change.
- **The 59% in the banner:** 7,401 of 12,580 jobs from 42 well-known companies had a salary, on 20 December 2026.

</details>

## Limits worth knowing

- **The company must hire through Greenhouse.** Many large employers use another system. Those are reported as not found, for free.
- **Unclear names are skipped, not guessed.** If "Mercury" leads to a job board owned by "Mercury Insurance", the run tells you, charges nothing and gives you the link to use if it's the right one. Two companies can still share the exact same name, so every row shows the job board it came from.
- **Not every job publishes pay.** The salary fields are then empty. Pay marked `description` was read from the job text, so check it before you rely on it.
- **The location filter reads what the company wrote.** Short and full names both work, like CA or California. A job that only names a small city may not be linked to its state or country, so add cities if you miss jobs.
- **One job can be posted in several places.** Companies often publish a separate posting per city, and each is its own row. They usually share the same `internalJobId`, so you can group them.
- **Long lists take longer.** Expect roughly 100 company names a minute. Greenhouse links are faster than names.

## FAQ

**Can I use it with ChatGPT, Claude or another AI agent?**
Yes, with AI tools that can connect to Apify's MCP server, which lets them run Apify scrapers for you.

**Can I run it on a schedule or from my own code?**
Yes. Use Apify **Schedules**, or the Apify API with its JavaScript and Python clients.

**What happens if one of my companies isn't found?**
The others still finish. The missing one is listed with its reason, and it costs nothing.

**What if a company fails because Greenhouse is busy?**
The scraper waits and tries again. If it still can't get through, the run lists that company and doesn't charge for it. Run it again later with just those companies.

**Are the jobs up to date?**
Yes. Jobs are read when you run it, so closed jobs don't show up.

**Is it legal?**
It reads job ads that companies publish for every visitor. Laws and website terms differ, so check what applies to you, especially before republishing data.

**Need help or a feature?**
Open an issue on the **Issues** tab of the Apify page.

<sub>Independent tool, not affiliated with or endorsed by Greenhouse or the companies named here.</sub>
