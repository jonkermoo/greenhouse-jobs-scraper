![Greenhouse Jobs Scraper: $1.25 per 1,000 jobs, 59% of jobs came with a salary in a test of 42 companies, only new jobs on scheduled runs](https://raw.githubusercontent.com/jonkermoo/greenhouse-jobs-scraper/main/assets/readme/hero.png?v=1)

**[Try it free on Apify](https://apify.com/datacrush/greenhouse-jobs-scraper)**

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

One job looks like this (shortened):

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

## What does Greenhouse Jobs Scraper do?

It turns the career pages of companies that hire through Greenhouse into a spreadsheet. Enter a company name and get **every open job with its salary, location, department, dates, full description and link**, as Excel, CSV or JSON, or through the API.

- **Just type the name.** Company names, websites and Greenhouse links all work.
- **More salaries.** Some companies leave the pay fields empty and write the range in the job text. You get those too, marked so you can tell them apart.
- **Only new jobs.** Run it daily and get only jobs you have not received before.
- **Pay only for jobs you get.** No start fee. Companies that are not found are free, and the run tells you which ones.
- **Your limit is exact.** Ask for 50 jobs and you never get, or pay for, 51.

## How to use it

**All open jobs at a few companies**

```json
{ "companies": ["Figma", "Discord", "www.gitlab.com"], "maxJobs": 1000 }
```

**New remote engineering jobs, every day** (add a daily schedule)

```json
{
  "companies": ["Stripe", "Anthropic", "Reddit"],
  "titleKeywords": ["engineer", "developer"],
  "remoteOnly": true,
  "onlyNew": true,
  "maxJobs": 500
}
```

**Compare pay in one city**

```json
{ "companies": ["Airbnb", "Lyft", "Pinterest"], "locations": ["San Francisco"], "titleKeywords": ["product manager"] }
```

## What data do you get?

![Table of real jobs with company, title, location, pay range, currency and posting date](https://raw.githubusercontent.com/jonkermoo/greenhouse-jobs-scraper/main/assets/readme/output.png?v=1)

| Group | Fields |
|---|---|
| **Job** | Title, company, department, location, offices, remote or not, language |
| **Pay** | Minimum, maximum, currency, per year, month or hour, and every published range |
| **Dates** | First published, last updated, application deadline |
| **Text** | Full description as clean text and HTML |
| **Links and IDs** | Job page link, company board link, job and requisition IDs |

## How much does it cost?

**$1.25 per 1,000 jobs**, descriptions and salaries included. 100 jobs cost about 13 cents. There is no start fee, and a run that finds no new jobs has no job charge.

## Good to know

- **The company must use Greenhouse.** Many large employers use another system. Those are listed as not found, for free.
- **Check names that could mean two companies.** Every row shows the company and its board link. For an exact match, use the Greenhouse link.
- **Not every job publishes pay.** Salary fields are then empty. Pay marked `description` was read from the job text, so check it before you rely on it.
- **The location filter compares place names.** Companies write these differently, so add other spellings if you miss jobs.
- **Long lists take a little longer.** Expect roughly 100 company names a minute. Greenhouse links are faster than names.
- **Results are live.** Jobs are read when you run it, so closed jobs do not show up.

This Actor is independent and not affiliated with Greenhouse. Found a problem? Open an issue on the [Actor's Issues tab](https://apify.com/datacrush/greenhouse-jobs-scraper/issues).
