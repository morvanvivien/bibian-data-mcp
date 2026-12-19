# Job boards: Latin America, US, Canada, Australia, Singapore, Malaysia, India

Job postings from Latin American, North American and Asia Pacific job boards, as JSON. Remote MCP server hosted by [Apify](https://apify.com/mcp), 15 tools maintained by [bibian](https://apify.com/bibian). Public pages only, no login on the source sites, no personal data.

## Tools

| Tool | What it returns |
|---|---|
| [Latin America Jobs Scraper · 3 Networks, 19 Countries](https://apify.com/bibian/latin-america-jobs-scraper) | Latin America jobs from 3 networks: Bumeran (Zonajobs, Laborum, Multitrabajos, Konzerta), Computrabajo and Gupy in one run, across 19 countries, one schema, deduplicated across sources, no login. |
| [Bumeran Jobs Scraper · Zonajobs & Laborum, 7 Countries](https://apify.com/bibian/latam-jobs-bumeran-scraper) | Bumeran scraper and API for 7 LatAm countries: Bumeran, Zonajobs, Laborum, Multitrabajos and Konzerta jobs in one run, with company, location, seniority, work mode, salary when published and full description. JSON, CSV or Excel, no login, pay per result. |
| [Computrabajo Scraper · 18 Countries](https://apify.com/bibian/computrabajo-jobs-scraper) | Computrabajo jobs: job postings from Computrabajo across 18 Latin American countries (Mexico, Colombia, Peru, Argentina, Chile and more), with title, company, salary, location, employment type and full description, as JSON. |
| [Brazil Jobs Scraper · Vagas, InfoJobs & Gupy](https://apify.com/bibian/brazil-jobs-scraper) | Brazil jobs from three Brazilian job boards in one run: Vagas.com.br, InfoJobs Brasil and Gupy, one schema, deduplicated, no login. |
| [Gupy Jobs Scraper · Any Company, No Login](https://apify.com/bibian/gupy-jobs-scraper) | Gupy jobs: job postings from any company's public Gupy career board (Brazil's largest ATS), by company subdomain, with title, department, location, workplace type and full description. Brazil job data as JSON, no login. |
| [North America Jobs Scraper · US & Canada, 5 Boards](https://apify.com/bibian/north-america-jobs-scraper) | US and Canada jobs from 5 boards: Job Bank (Canada), Built In, Dice, Wellfound and Hacker News Who is Hiring in one run, one schema, deduplicated across sources, no login. |
| [Job Bank Canada Scraper · + Salaries](https://apify.com/bibian/jobbank-jobs-scraper) | Job Bank Canada jobs: postings from Job Bank, the Government of Canada's official job board, by keyword, with title, employer, location, NOC code, salary range and full description. Canada job data as JSON, no login. |
| [Dice.com Jobs Scraper (US Tech Jobs)](https://apify.com/bibian/dice-jobs-scraper) | Dice jobs: US tech job postings from Dice.com by keyword and location, with title, company, location, salary range, remote or on-site type, contract type and full description. US tech job data as JSON, no login. |
| [BuiltIn Scraper: US Tech Job Postings](https://apify.com/bibian/builtin-jobs-scraper) | Built In jobs: tech job postings from BuiltIn.com (US), with title, company, salary range, location, remote status, industry and full description. US tech job data as JSON, no login. |
| [Wellfound Scraper: Startup Jobs, Salary & Equity, URL Search](https://apify.com/bibian/wellfound-jobs-scraper) | Wellfound jobs: startup job postings from Wellfound (ex AngelList Talent) worldwide, with title, company, compensation, equity, remote status and full description. Startup job data as JSON, no login needed. |
| [Asia Pacific Jobs Scraper · AU, NZ & Singapore](https://apify.com/bibian/asia-pacific-jobs-scraper) | Asia Pacific jobs: postings from SEEK (Australia, New Zealand) and MyCareersFuture (Singapore) in one run, one schema, deduplicated across sources. Malaysia, Philippines, Indonesia, Hong Kong and Thailand selectable, no source yet. |
| [SEEK Jobs Scraper: Australia & NZ, No Login](https://apify.com/bibian/seek-jobs-scraper) | SEEK jobs: job postings from SEEK for Australia and New Zealand by keyword and location, with title, company, salary, location and work type from the public search pages. Australia job data as JSON, no login. |
| [MyCareersFuture Scraper: SG Jobs, No Login](https://apify.com/bibian/mycareersfuture-jobs-scraper) | MyCareersFuture jobs: job postings from MyCareersFuture, Singapore's official job portal, with title, salary, company, skills and full description from the public API. Singapore job data as JSON, no login. |
| [Hiredly Scraper · Malaysia Jobs & Salaries](https://apify.com/bibian/hiredly-jobs-scraper) | Hiredly scraper and API: Malaysian job postings with employer, state and city, contract, monthly salary in MYR, skills, career level and full text. Filter by keyword, state, classification, contract, salary or search URL. No login. JSON, CSV or Excel. |
| [TimesJobs Scraper: India Jobs, No Login](https://apify.com/bibian/timesjobs-scraper) | TimesJobs scraper and API: job postings from timesjobs.com, India's job board, by keyword, city, experience or search URL, with employer, experience range, skills, pay when shown, dates and full text. No login. JSON, CSV or Excel. |

## Connect

Server URL (Streamable HTTP, OAuth with your Apify account, or `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=bibian/latin-america-jobs-scraper,bibian/latam-jobs-bumeran-scraper,bibian/computrabajo-jobs-scraper,bibian/brazil-jobs-scraper,bibian/gupy-jobs-scraper,bibian/north-america-jobs-scraper,bibian/jobbank-jobs-scraper,bibian/dice-jobs-scraper,bibian/builtin-jobs-scraper,bibian/wellfound-jobs-scraper,bibian/asia-pacific-jobs-scraper,bibian/seek-jobs-scraper,bibian/mycareersfuture-jobs-scraper,bibian/hiredly-jobs-scraper,bibian/timesjobs-scraper
```

Claude Desktop, Cursor, VS Code and any client that supports remote MCP servers:

```json
{
  "mcpServers": {
    "bibian-americas-apac-jobs": {
      "url": "https://mcp.apify.com?tools=bibian/latin-america-jobs-scraper,bibian/latam-jobs-bumeran-scraper,bibian/computrabajo-jobs-scraper,bibian/brazil-jobs-scraper,bibian/gupy-jobs-scraper,bibian/north-america-jobs-scraper,bibian/jobbank-jobs-scraper,bibian/dice-jobs-scraper,bibian/builtin-jobs-scraper,bibian/wellfound-jobs-scraper,bibian/asia-pacific-jobs-scraper,bibian/seek-jobs-scraper,bibian/mycareersfuture-jobs-scraper,bibian/hiredly-jobs-scraper,bibian/timesjobs-scraper"
    }
  }
}
```

Each tool is pay per result on Apify: you only pay for the rows you get. Missing a site, a field or a filter? Open an issue on the tool's Apify page.
