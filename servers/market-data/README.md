# Prices, property, cars, movies, events and sports data (FR, ES, IT, AR, AU)

Grocery and book prices, hotels, property, cars, movies, events, tenders, sports, search trends. Remote MCP server hosted by [Apify](https://apify.com/mcp), 18 tools maintained by [bibian](https://apify.com/bibian). Public pages only, no login on the source sites, no personal data.

## Tools

| Tool | What it returns |
|---|---|
| [Woolworths Scraper · Prices, Specials & Nutrition](https://apify.com/bibian/woolworths-products-scraper) | Woolworths Australia scraper and API: grocery prices, half-price and multi-buy specials, unit (cup) price, barcodes, ingredients, allergens and nutrition for about 40,000 products. Search by name or brand. No login, no browser. JSON, CSV or Excel. |
| [ALDI Australia Scraper · Prices & Specials](https://apify.com/bibian/aldi-australia-products-scraper) | ALDI Australia products: grocery products from ALDI Australia with name, brand, selling size, price, unit price and special offers, browsed by category across the whole catalogue. Australia supermarket prices as JSON. |
| [Precios Claros Argentina Supermarket Prices Scraper](https://apify.com/bibian/preciosclaros-prices-scraper) | Precios Claros prices: supermarket product prices from Precios Claros, Argentina's official price transparency site, with brand, presentation, min and max price and store availability near any location. Argentina grocery prices as JSON. |
| [Casa del Libro Books Scraper (Spain)](https://apify.com/bibian/casadellibro-books-scraper) | Casa del Libro books: book listings from Casa del Libro (casadellibro.com), a major Spanish bookstore, with title, author, publisher, category, ISBN, format, pages, price, stock, language and publication date, as JSON. |
| [Booking.com Scraper: Hotel Prices, No Login](https://apify.com/bibian/booking-hotels-scraper) | Booking.com scraper for hotel prices and reviews in any city and dates: price per night, review score, stars, free cancellation, breakfast, coordinates. Hundreds of hotels per city, many cities per run. JSON, CSV, no login. |
| [Immonot Real Estate Scraper (France)](https://apify.com/bibian/immonot-real-estate-scraper) | Immonot real estate listings from France's notaries' property portal (about 25,000 ads): houses, flats, land and commercial premises for sale or rent, with price, areas, rooms, location and the notary office. Immonot property data as JSON, no login. |
| [Studapart Student Housing Scraper (France)](https://apify.com/bibian/studapart-housing-scraper) | Studapart housing: student housing listings from Studapart by city in France, studios, shared flats and student residences, with monthly rent, deposit, surface, furnishing, availability dates, amenities and description, as JSON. |
| [Autosphere Used Cars Scraper (France)](https://apify.com/bibian/autosphere-cars-scraper) | Autosphere cars: used and demonstrator car listings from Autosphere, a major French dealer network (about 15,000 cars), with brand, model, version, price, year, mileage, fuel, gearbox, dealership city, warranty and lease offer, as JSON. |
| [Motor.es Used Cars Scraper (Spain)](https://apify.com/bibian/motor-es-cars-scraper) | Motor.es cars: used car listings from Motor.es, a major Spanish car portal (over 40,000 ads), with brand, model, version, price before and after discount, financed price, year, mileage, fuel, power, province and date, as JSON. |
| [DeAutos Used Cars Scraper (Argentina)](https://apify.com/bibian/deautos-cars-scraper) | DeAutos cars: used car listings from DeAutos.com, an Argentine aggregator of Mercado Libre, Autocosmos, Kavak and DeRuedas ads, with make, model, year, mileage, price in ARS or USD, province, body type, price rating and original ad link. |
| [Leboncoin Scraper: Pro Car Listings, No Login](https://apify.com/bibian/leboncoin-cars-scraper) | Leboncoin cars: professional used car listings from Leboncoin, France's largest classifieds site, with brand, model, year, mileage, price, fuel, gearbox, dealer name and location. Dealers only, never a private seller. JSON output. |
| [Subito.it Scraper · No Login Needed](https://apify.com/bibian/subito-classifieds-scraper) | Subito ads: classified ads from Subito.it, one of Italy's largest classifieds sites, across any category or region, with title, description, price, location and seller type. Italy classifieds data as JSON, no login. |
| [BilletReduc Scraper: Shows & Discount Ticket Prices (France)](https://apify.com/bibian/billetreduc-events-scraper) | BilletReduc scraper and API: discounted theatre, comedy, concert and show listings across France, with title, category, venue, city, dates, price range and audience rating. JSON, CSV or Excel, no login, pay per result. |
| [AlloCiné Movies Scraper (France: now playing & coming soon)](https://apify.com/bibian/allocine-movies-scraper) | AlloCiné movies: films now playing in French cinemas, this week's releases and the most awaited upcoming movies from AlloCiné (France), with release date, duration, genres, directors, cast, press and audience ratings, showtimes count, synopsis and poster, as JSON. |
| [e-marchespublics.com Tender Scraper (French Public Procurement)](https://apify.com/bibian/e-marchespublics-tenders-scraper) | French public tenders: public procurement notices (appels d'offres) from e-marchespublics.com, with title, contracting authority, location, procedure type, submission deadline and a link to the full notice. France tenders as JSON. |
| [ESPN Scraper: Scores, Schedules & Odds](https://apify.com/bibian/espn-scores-scraper) | ESPN scores: live scores, schedules and betting odds from ESPN's public API for NFL, NBA, WNBA, MLB, NHL, NCAA football, NCAA basketball and Premier League soccer. Sports results and odds as JSON. |
| [Tennis Explorer Scraper · Matches & Odds](https://apify.com/bibian/tennisexplorer-scraper) | Tennis Explorer odds and results: ATP and WTA tennis match results, upcoming matches and pre-match betting odds from Tennis Explorer, with tournament, round, players and set scores, for singles and doubles. Tennis data as JSON. |
| [Google Trends Scraper: No Login Needed](https://apify.com/bibian/google-trends-scraper) | Extract Google Trends data without logging in: interest over time, interest by region, related queries and topics for up to 25 search terms, plus the daily trending searches feed for any country. |

## Connect

Server URL (Streamable HTTP, OAuth with your Apify account, or `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=bibian/woolworths-products-scraper,bibian/aldi-australia-products-scraper,bibian/preciosclaros-prices-scraper,bibian/casadellibro-books-scraper,bibian/booking-hotels-scraper,bibian/immonot-real-estate-scraper,bibian/studapart-housing-scraper,bibian/autosphere-cars-scraper,bibian/motor-es-cars-scraper,bibian/deautos-cars-scraper,bibian/leboncoin-cars-scraper,bibian/subito-classifieds-scraper,bibian/billetreduc-events-scraper,bibian/allocine-movies-scraper,bibian/e-marchespublics-tenders-scraper,bibian/espn-scores-scraper,bibian/tennisexplorer-scraper,bibian/google-trends-scraper
```

Claude Desktop, Cursor, VS Code and any client that supports remote MCP servers:

```json
{
  "mcpServers": {
    "bibian-market-data": {
      "url": "https://mcp.apify.com?tools=bibian/woolworths-products-scraper,bibian/aldi-australia-products-scraper,bibian/preciosclaros-prices-scraper,bibian/casadellibro-books-scraper,bibian/booking-hotels-scraper,bibian/immonot-real-estate-scraper,bibian/studapart-housing-scraper,bibian/autosphere-cars-scraper,bibian/motor-es-cars-scraper,bibian/deautos-cars-scraper,bibian/leboncoin-cars-scraper,bibian/subito-classifieds-scraper,bibian/billetreduc-events-scraper,bibian/allocine-movies-scraper,bibian/e-marchespublics-tenders-scraper,bibian/espn-scores-scraper,bibian/tennisexplorer-scraper,bibian/google-trends-scraper"
    }
  }
}
```

Each tool is pay per result on Apify: you only pay for the rows you get. Missing a site, a field or a filter? Open an issue on the tool's Apify page.
