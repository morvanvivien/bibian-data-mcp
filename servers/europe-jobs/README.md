# European job boards: Germany, Spain, Switzerland, Poland, UK, EURES

Job postings from German, Spanish, Swiss, Polish, Romanian, Turkish and UK job boards plus EURES. Remote MCP server hosted by [Apify](https://apify.com/mcp), 18 tools maintained by [bibian](https://apify.com/bibian). Public pages only, no login on the source sites, no personal data.

## Tools

| Tool | What it returns |
|---|---|
| [Europe Jobs Scraper · 14 Boards, 10 Countries](https://apify.com/bibian/europe-jobs-scraper) | Europe jobs from 14 boards plus EURES in 10 countries: Free-Work, Reed, Arbeitsagentur, Infoempleo, jobs.ch, willhaben, VDAB, Jobindex and more. One schema, deduplicated, no login. |
| [Germany Jobs Scraper · 6 Boards, One Schema](https://apify.com/bibian/germany-jobs-scraper) | Germany jobs from 6 German job boards in one run: Arbeitsagentur, StepStone, Stellenanzeigen, Meinestadt, jobs.de and Arbeitnow, one schema, deduplicated, no login. |
| [Spain Jobs Scraper · 4 Boards & URL Search](https://apify.com/bibian/spain-jobs-scraper) | Spain jobs from 4 Spanish job boards in one run: Infoempleo, Empléate, Trabajos.com and Ticjob, one schema, salary when published, deduplicated, no login. Paste a search URL from three of them, or search by keyword and province. |
| [Arbeitsagentur Jobs Scraper · No Login](https://apify.com/bibian/arbeitsagentur-jobs-scraper) | Arbeitsagentur jobs: German job postings from the Bundesagentur für Arbeit public Jobsuche API, by keyword and city, with title, company, location, salary, contract type and full description. Germany job data as JSON, no login. |
| [StepStone Jobs Scraper · No Login Needed](https://apify.com/bibian/stepstone-jobs-scraper) | StepStone jobs: job postings from StepStone, Germany's leading job board, by keyword and location, with title, company, salary when published, remote policy, location and full description. Germany job data as JSON, no login. |
| [Stellenanzeigen.de Jobs Scraper: No Login](https://apify.com/bibian/stellenanzeigen-jobs-scraper) | Stellenanzeigen jobs: job postings from stellenanzeigen.de, a major German job board, by keyword or search URL, with title, company, location, employment type, industry and full description. Germany job data as JSON. |
| [Meinestadt Scraper · No Login, All Cities](https://apify.com/bibian/meinestadt-jobs-scraper) | meinestadt jobs: local German job postings from meinestadt.de Stellenmarkt for any city, with title, company, address, salary, employment type, skills, benefits and full description. Germany job data as JSON, no login. |
| [Jobs.ch Scraper · Swiss Jobs, No Login](https://apify.com/bibian/jobs-ch-jobs-scraper) | jobs.ch jobs: Swiss job postings from jobs.ch by keyword, with title, company, location, employment type, work hours, salary range and full description. Switzerland job data as JSON, no login, no browser. |
| [Pracuj.pl Scraper · Polish Jobs, No Login](https://apify.com/bibian/pracuj-jobs-scraper) | Pracuj jobs: Polish job postings from pracuj.pl by keyword, with title, company, location, salary, contract type, work mode, remote policy and full description. Poland job data as JSON, no login, no browser. |
| [eJobs.ro Scraper · Romania Jobs & Salaries](https://apify.com/bibian/ejobs-jobs-scraper) | eJobs scraper and API: job postings from ejobs.ro, Romania, with employer, city and county, contract, net salary in RON or EUR when published, work model, skills, benefits, dates and full text. Filter by keyword, city, department or search URL. No login. JSON, CSV or Excel. |
| [SecretCV Scraper · Turkey Jobs & Salaries](https://apify.com/bibian/secretcv-jobs-scraper) | SecretCV scraper and API: job postings from secretcv.com, a major Turkish job board, with company, city and district, contract type, home office or hybrid, sector, salary when published and the full description. Filter by keyword, city or search URL. No login. JSON, CSV or Excel. |
| [Arbetsformedlingen Scraper: Sweden Jobs](https://apify.com/bibian/arbetsformedlingen-jobs-scraper) | Arbetsförmedlingen jobs: Swedish job ads (Platsbanken) from the official JobTech API, with employer, occupation codes, location, schedule and full description. Sweden job data as JSON, no login. |
| [EURES Jobs Scraper: All EU/EEA Countries](https://apify.com/bibian/eures-jobs-scraper) | EURES jobs: live job vacancies from EURES, the European Union's official job portal covering all EU and EEA countries, with title, country, region, work schedule, publication date and occupation tags. Europe job data as JSON. |
| [Reed.co.uk Jobs Scraper · No Login Needed](https://apify.com/bibian/reed-jobs-scraper) | Reed jobs: job postings from Reed.co.uk, one of the UK's largest job boards, by keyword and location, with title, company, salary range, location, employment type and full description. UK job data as JSON, no login. |
| [Infoempleo Scraper: Spain Job Postings & Salaries](https://apify.com/bibian/infoempleo-jobs-scraper) | Infoempleo scraper and API: job postings from one of Spain's main job boards, by keyword, province, contract, minimum salary, remote mode or search URL, with company, salary range, applicants and full description. JSON, CSV or Excel, no login, pay per result. |
| [Trabajos.com Scraper · URL Search, No Login](https://apify.com/bibian/trabajos-jobs-scraper) | Trabajos.com scraper and API: Spanish job postings with company, province, salary range, contract, work schedule, date and full description. Paste a Trabajos.com search URL or type a keyword or province. No login. Export JSON, CSV or Excel. |
| [Empléate.gob.es Jobs Scraper (Spain)](https://apify.com/bibian/empleate-jobs-scraper) | SEPE Empléate jobs: job postings from Empléate, Spain's official public employment service (SEPE) job board, with title, company, salary when published, province, contract type and full description. Spain job data as JSON, no login. |
| [Ticjob Scraper: Spain Tech Job Postings](https://apify.com/bibian/ticjob-jobs-scraper) | Ticjob jobs: IT and tech job postings from Ticjob, a Spanish job board for technology roles (SAP, developers, cloud, infrastructure), with title, company, location, contract type, dates and full description. Spain tech jobs as JSON. |

## Connect

Server URL (Streamable HTTP, OAuth with your Apify account, or `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=bibian/europe-jobs-scraper,bibian/germany-jobs-scraper,bibian/spain-jobs-scraper,bibian/arbeitsagentur-jobs-scraper,bibian/stepstone-jobs-scraper,bibian/stellenanzeigen-jobs-scraper,bibian/meinestadt-jobs-scraper,bibian/jobs-ch-jobs-scraper,bibian/pracuj-jobs-scraper,bibian/ejobs-jobs-scraper,bibian/secretcv-jobs-scraper,bibian/arbetsformedlingen-jobs-scraper,bibian/eures-jobs-scraper,bibian/reed-jobs-scraper,bibian/infoempleo-jobs-scraper,bibian/trabajos-jobs-scraper,bibian/empleate-jobs-scraper,bibian/ticjob-jobs-scraper
```

Claude Desktop, Cursor, VS Code and any client that supports remote MCP servers:

```json
{
  "mcpServers": {
    "bibian-europe-jobs": {
      "url": "https://mcp.apify.com?tools=bibian/europe-jobs-scraper,bibian/germany-jobs-scraper,bibian/spain-jobs-scraper,bibian/arbeitsagentur-jobs-scraper,bibian/stepstone-jobs-scraper,bibian/stellenanzeigen-jobs-scraper,bibian/meinestadt-jobs-scraper,bibian/jobs-ch-jobs-scraper,bibian/pracuj-jobs-scraper,bibian/ejobs-jobs-scraper,bibian/secretcv-jobs-scraper,bibian/arbetsformedlingen-jobs-scraper,bibian/eures-jobs-scraper,bibian/reed-jobs-scraper,bibian/infoempleo-jobs-scraper,bibian/trabajos-jobs-scraper,bibian/empleate-jobs-scraper,bibian/ticjob-jobs-scraper"
    }
  }
}
```

Each tool is pay per result on Apify: you only pay for the rows you get. Missing a site, a field or a filter? Open an issue on the tool's Apify page.
