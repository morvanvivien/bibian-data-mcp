# Remote job boards and company career pages (Greenhouse, Lever, Workday)

Remote jobs (RemoteOK, Remotive, WWR, HN) and career pages on Greenhouse, Lever, Workday. Remote MCP server hosted by [Apify](https://apify.com/mcp), 13 tools maintained by [bibian](https://apify.com/bibian). Public pages only, no login on the source sites, no personal data.

## Tools

| Tool | What it returns |
|---|---|
| [Remote Jobs Worldwide · 7 Boards, One Schema](https://apify.com/bibian/remote-jobs-worldwide-scraper) | Remote jobs from 7 boards: postings from RemoteOK, Remotive, We Work Remotely, Jobicy, Working Nomads, Hacker News Who is Hiring and Wellfound in one run, one schema, deduplicated across sources, no login. |
| [RemoteOK Scraper: Remote Jobs & Salaries](https://apify.com/bibian/remoteok-jobs-scraper) | RemoteOK jobs: remote job postings from RemoteOK's public API, with title, company, tags, location, salary range and full description. Remote work job data as JSON, no login, no browser. |
| [Remotive Jobs Scraper · Remote Jobs, No Login](https://apify.com/bibian/remotive-jobs-scraper) | Remotive jobs: remote job postings from remotive.com, with title, company, category, remote and country eligibility, employment type and full description. Remote work job data as JSON, no login, no browser. |
| [We Work Remotely Scraper · Keyword & URL Search](https://apify.com/bibian/weworkremotely-jobs-scraper) | We Work Remotely scraper and API: every live remote job posting (about 750) from the site's public category feeds, with company, region, category, contract type, expiry date, skills and full description. Keyword, region, category or pasted URL search. No login, no browser. JSON, CSV or Excel. |
| [Working Nomads Scraper: Remote Jobs](https://apify.com/bibian/workingnomads-jobs-scraper) | Working Nomads jobs: remote job postings from Working Nomads' public feed, with title, company, category, tags, location and full description. Remote work job data as JSON, no login, no browser. |
| [Jobicy Scraper: Remote Jobs, No Login](https://apify.com/bibian/jobicy-jobs-scraper) | Jobicy jobs: remote job postings from Jobicy's official public API, with title, company, salary, industry, level and full description. Remote work job data as JSON, no login, no browser. |
| [Hacker News Scraper · Who Is Hiring Threads](https://apify.com/bibian/hackernews-jobs-scraper) | Hacker News Who is Hiring jobs: job posts from Hacker News monthly Who is hiring threads via the official Algolia HN Search API, with company pitch, location, text and author. Startup job data as JSON, no login. |
| [Greenhouse, Lever & Ashby Jobs Scraper + Salaries](https://apify.com/bibian/multi-ats-jobs-scraper) | Greenhouse jobs, Lever jobs, Ashby jobs, Workable jobs: postings from company career pages on these ATS in one run, by career-page URL or board name, with keyword and location filters, department, city and country, remote policy, employment type, published salary range and full description. |
| [SmartRecruiters Jobs Scraper · 4 ATS, URL Search](https://apify.com/bibian/multi-ats-jobs-2-scraper) | SmartRecruiters jobs, Recruitee jobs, Personio jobs, Teamtailor jobs: postings from company career pages on these ATS in one run, by career-page URL or board name, with keyword and location filters, salary when published and full description. |
| [Breezy HR, Pinpoint & JazzHR Jobs Scraper](https://apify.com/bibian/multi-ats-jobs-3-scraper) | Breezy HR jobs, Pinpoint jobs, JazzHR jobs: postings from company career pages on these ATS in one run, by board name, with title, department, location, remote policy, employment type, salary and full description, as JSON. |
| [Workday Jobs Scraper · Any Career Site](https://apify.com/bibian/workday-jobs-scraper) | Workday jobs: job postings from any company career site hosted on Workday (myworkdayjobs.com), by career site URL, with title, locations, employment type, posting date, requisition ID and full description. JSON, no login. |
| [BambooHR Jobs Scraper · Any Company](https://apify.com/bibian/bamboohr-jobs-scraper) | BambooHR jobs: job postings from any company's public BambooHR careers board, by company subdomain, with title, department, location, employment status, posting date and full description. JSON, no login. |
| [Universal Job Postings Scraper · Any Job Site](https://apify.com/bibian/universal-job-postings-scraper) | Career page jobs from any site: job postings from any job board or company career site that publishes schema.org JobPosting data. Give domains, it finds the offers through their sitemaps: title, company, location, remote, salary, contract. |

## Connect

Server URL (Streamable HTTP, OAuth with your Apify account, or `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=bibian/remote-jobs-worldwide-scraper,bibian/remoteok-jobs-scraper,bibian/remotive-jobs-scraper,bibian/weworkremotely-jobs-scraper,bibian/workingnomads-jobs-scraper,bibian/jobicy-jobs-scraper,bibian/hackernews-jobs-scraper,bibian/multi-ats-jobs-scraper,bibian/multi-ats-jobs-2-scraper,bibian/multi-ats-jobs-3-scraper,bibian/workday-jobs-scraper,bibian/bamboohr-jobs-scraper,bibian/universal-job-postings-scraper
```

Claude Desktop, Cursor, VS Code and any client that supports remote MCP servers:

```json
{
  "mcpServers": {
    "bibian-remote-ats-jobs": {
      "url": "https://mcp.apify.com?tools=bibian/remote-jobs-worldwide-scraper,bibian/remoteok-jobs-scraper,bibian/remotive-jobs-scraper,bibian/weworkremotely-jobs-scraper,bibian/workingnomads-jobs-scraper,bibian/jobicy-jobs-scraper,bibian/hackernews-jobs-scraper,bibian/multi-ats-jobs-scraper,bibian/multi-ats-jobs-2-scraper,bibian/multi-ats-jobs-3-scraper,bibian/workday-jobs-scraper,bibian/bamboohr-jobs-scraper,bibian/universal-job-postings-scraper"
    }
  }
}
```

Each tool is pay per result on Apify: you only pay for the rows you get. Missing a site, a field or a filter? Open an issue on the tool's Apify page.
