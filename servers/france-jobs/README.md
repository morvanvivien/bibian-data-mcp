# French job boards: Free-Work, HelloWork, France Travail, WTTJ

Job postings, freelance missions and day rates from French job boards, as JSON tools. Remote MCP server hosted by [Apify](https://apify.com/mcp), 11 tools maintained by [bibian](https://apify.com/bibian). Public pages only, no login on the source sites, no personal data.

## Tools

| Tool | What it returns |
|---|---|
| [France Jobs Scraper · 8 Boards, One Schema](https://apify.com/bibian/france-jobs-scraper) | France jobs from 8 boards: job postings from Free-Work, Welcome to the Jungle, HelloWork, Meteojob, France Travail, Emploi Territorial, Choisir le Service Public and Qapa in one run, one schema, deduplicated across sources, no login. |
| [Free-Work Scraper: IT Jobs & Freelance Missions (TJM)](https://apify.com/bibian/free-work-jobs-scraper) | Free-Work (FreeWork) scraper and API: French IT jobs and freelance missions by keyword or search URL, with day rate (TJM), salary, skills, remote mode, location and full description. 50 results in seconds, no login, pay per result. |
| [French Freelance Missions & TJM · Free-Work + Codeur](https://apify.com/bibian/french-freelance-missions) | French freelance missions: Free-Work and Codeur.com in one run, one schema, deduplicated. Day rate (TJM) and budget as numbers, duration, start date, remote, department, Codeur competition. "Only new" mode for daily alerts, no login. |
| [French Freelance Day Rates (TJM) · IT Skills & Cities](https://apify.com/bibian/french-freelance-day-rates) | Freelance day rates France: median, quartiles and average IT freelance day rate (TJM) by skill and city, computed live from current Free-Work freelance missions, with remote share and top hiring companies. French TJM benchmark as JSON. |
| [Welcome to the Jungle Scraper: Jobs & Companies](https://apify.com/bibian/welcometothejungle-scraper) | Welcome to the Jungle (WTTJ) scraper: jobs with salary, apply URL, skills, benefits, GPS and company profile, plus a companies mode (headcount, sector, offices, website). Paste a search URL or filter, run daily alerts. No login, 1,000 jobs in under 30 s. |
| [HelloWork Jobs Scraper · No Login Needed](https://apify.com/bibian/hellowork-jobs-scraper) | HelloWork jobs: job postings from HelloWork (France) by keyword and job field, with title, company, salary when published, remote policy, location and full description. France job data as JSON, no login. |
| [Meteojob Jobs Scraper (France)](https://apify.com/bibian/meteojob-jobs-scraper) | Meteojob jobs: job postings from Meteojob, a major French job board, by keyword and location, with title, company, salary, location, contract type, work hours and full description. France job data as JSON, no login. |
| [France Travail Jobs Scraper · No Login](https://apify.com/bibian/francetravail-jobs-scraper) | France Travail jobs: job postings from France Travail (ex Pôle emploi), the French government's official job board, by keyword and location, with title, employer, location, contract type and description. JSON, no login. |
| [Emploi-Territorial Jobs Scraper (French Public Sector)](https://apify.com/bibian/emploi-territorial-jobs-scraper) | Emploi Territorial jobs: French local government (public sector) job postings from emploi-territorial.fr, about 27,000 live offers, with employer, department, category, grade, deadline, missions, profile and application link, as JSON. |
| [Choisir le Service Public Scraper · No Login](https://apify.com/bibian/choisirleservicepublic-jobs-scraper) | French civil service jobs: postings from Choisir le Service Public, the French government's public sector job board, with title, employer, location, salary and full description. France public sector job data as JSON, no login. |
| [Qapa Scraper: No Login Temp Jobs France](https://apify.com/bibian/qapa-jobs-scraper) | Qapa jobs: temporary (interim) and permanent job postings from Qapa, a major French staffing platform, with title, company, location, dates, hourly wage and full description. Qapa job data as JSON, no login. |

## Connect

Server URL (Streamable HTTP, OAuth with your Apify account, or `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=bibian/france-jobs-scraper,bibian/free-work-jobs-scraper,bibian/french-freelance-missions,bibian/french-freelance-day-rates,bibian/welcometothejungle-scraper,bibian/hellowork-jobs-scraper,bibian/meteojob-jobs-scraper,bibian/francetravail-jobs-scraper,bibian/emploi-territorial-jobs-scraper,bibian/choisirleservicepublic-jobs-scraper,bibian/qapa-jobs-scraper
```

Claude Desktop, Cursor, VS Code and any client that supports remote MCP servers:

```json
{
  "mcpServers": {
    "bibian-france-jobs": {
      "url": "https://mcp.apify.com?tools=bibian/france-jobs-scraper,bibian/free-work-jobs-scraper,bibian/french-freelance-missions,bibian/french-freelance-day-rates,bibian/welcometothejungle-scraper,bibian/hellowork-jobs-scraper,bibian/meteojob-jobs-scraper,bibian/francetravail-jobs-scraper,bibian/emploi-territorial-jobs-scraper,bibian/choisirleservicepublic-jobs-scraper,bibian/qapa-jobs-scraper"
    }
  }
}
```

Each tool is pay per result on Apify: you only pay for the rows you get. Missing a site, a field or a filter? Open an issue on the tool's Apify page.
