# Freelance projects and industry job boards

Freelance projects (Codeur, Freelancer, Workana, PeoplePerHour) and sector job boards. Remote MCP server hosted by [Apify](https://apify.com/mcp), 13 tools maintained by [bibian](https://apify.com/bibian). Public pages only, no login on the source sites, no personal data.

## Tools

| Tool | What it returns |
|---|---|
| [Codeur.com Scraper: Freelance Projects & Budgets (France)](https://apify.com/bibian/codeur-projects-scraper) | Codeur.com scraper and API: freelance projects posted by French clients, with budget as numbers, category, skill tags, number of offers and quotes, average quote and full brief. Daily lead alerts to Slack or e-mail, no login, pay per result. |
| [Freelancer.com Scraper · URL Search, No Login](https://apify.com/bibian/freelancer-projects-scraper) | Freelancer.com scraper and API: freelance projects posted by clients worldwide, with budget, project type, bids, skills and full brief. Paste a Freelancer.com skill or keyword page, or type a keyword. Freelance leads as JSON, CSV or Excel, no login. |
| [Workana Scraper - LatAm Freelance Projects](https://apify.com/bibian/workana-projects-scraper) | Workana projects: freelance projects posted on Workana, Latin America's freelance marketplace (Argentina, Brazil, Mexico, Chile, Colombia, Peru and more), with budget, skills, category and full description. Freelance leads as JSON. |
| [PeoplePerHour Scraper · Freelance Jobs](https://apify.com/bibian/peopleperhour-scraper) | PeoplePerHour jobs: freelance jobs posted by clients on PeoplePerHour, with budget, skills, experience level, country restriction and full description. Freelance leads as JSON, no login. |
| [French Freelance Missions & TJM · Free-Work + Codeur](https://apify.com/bibian/french-freelance-missions) | French freelance missions: Free-Work and Codeur.com in one run, one schema, deduplicated. Day rate (TJM) and budget as numbers, duration, start date, remote, department, Codeur competition. "Only new" mode for daily alerts, no login. |
| [French Freelance Day Rates (TJM) · IT Skills & Cities](https://apify.com/bibian/french-freelance-day-rates) | Freelance day rates France: median, quartiles and average IT freelance day rate (TJM) by skill and city, computed live from current Free-Work freelance missions, with remote share and top hiring companies. French TJM benchmark as JSON. |
| [Hospitality Jobs Scraper · 4 Boards, One Schema](https://apify.com/bibian/hospitality-jobs-scraper) | Hospitality jobs: hotel and restaurant job postings from L'Hôtellerie Restauration (France), HOGAPAGE and Gastrojobs (Germany) and Hosco (worldwide) in one run, one schema, deduplicated across sources, no login. |
| [Healthcare Jobs Germany Scraper · DE & US](https://apify.com/bibian/healthcare-jobs-germany-scraper) | Healthcare jobs: postings from Medi-Karriere (Germany) and PracticeLink (United States) in one run, one schema, deduplicated across sources. |
| [Wine & Agriculture Jobs Scraper · 4 Boards](https://apify.com/bibian/wine-agriculture-jobs-scraper) | Wine jobs and agriculture jobs: postings from Apecita and Vitijob (France), WineBusiness Classifieds (US) and Wine Industry Jobs (Australia) in one run, one schema, deduplicated across sources, no login. |
| [Education & Research Jobs Scraper · 4 Boards, One Schema](https://apify.com/bibian/education-research-jobs-scraper) | Teaching jobs and research jobs: education and academic postings from TES, Eteach, jobs.ac.uk (UK) and HigherEdJobs (US) in one run, one schema, deduplicated across sources, no login. |
| [Nonprofit Jobs Scraper · 4 Boards, One Schema](https://apify.com/bibian/nonprofit-jobs-scraper) | Nonprofit jobs: charity and social sector job postings from CharityJob (UK), Idealist (US), Pro Bono Australia and HacesFalta (Spain) in one run, one schema, deduplicated across sources, no login. |
| [Trucking & Logistics Jobs Scraper · 2 Boards, One Schema](https://apify.com/bibian/trucking-logistics-jobs-scraper) | Trucking jobs: truck driver and logistics job postings from TDR Jobs (Spain) and CDL Jobs (United States) in one run, one schema, deduplicated across sources, no login. |
| [Energy & Construction Jobs Scraper · 3 Boards](https://apify.com/bibian/energy-construction-finance-jobs-scraper) | Energy jobs and construction jobs: postings from Energy Jobline (global), Energy Job Shop (US and Canada oil and gas) and ConstructionJobs (US) in one run, one schema, deduplicated across sources, no login. |

## Connect

Server URL (Streamable HTTP, OAuth with your Apify account, or `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=bibian/codeur-projects-scraper,bibian/freelancer-projects-scraper,bibian/workana-projects-scraper,bibian/peopleperhour-scraper,bibian/french-freelance-missions,bibian/french-freelance-day-rates,bibian/hospitality-jobs-scraper,bibian/healthcare-jobs-germany-scraper,bibian/wine-agriculture-jobs-scraper,bibian/education-research-jobs-scraper,bibian/nonprofit-jobs-scraper,bibian/trucking-logistics-jobs-scraper,bibian/energy-construction-finance-jobs-scraper
```

Claude Desktop, Cursor, VS Code and any client that supports remote MCP servers:

```json
{
  "mcpServers": {
    "bibian-freelance-industry-jobs": {
      "url": "https://mcp.apify.com?tools=bibian/codeur-projects-scraper,bibian/freelancer-projects-scraper,bibian/workana-projects-scraper,bibian/peopleperhour-scraper,bibian/french-freelance-missions,bibian/french-freelance-day-rates,bibian/hospitality-jobs-scraper,bibian/healthcare-jobs-germany-scraper,bibian/wine-agriculture-jobs-scraper,bibian/education-research-jobs-scraper,bibian/nonprofit-jobs-scraper,bibian/trucking-logistics-jobs-scraper,bibian/energy-construction-finance-jobs-scraper"
    }
  }
}
```

Each tool is pay per result on Apify: you only pay for the rows you get. Missing a site, a field or a filter? Open an issue on the tool's Apify page.
