# Yallakora Matches Center Scraper ⚽

A Python web scraping pipeline built to extract football match schedules, results, and broadcast channels from Yallakora's Matches Center across custom date ranges.

## Features
- **Automated Date Range Scraping:** Generates and iterates through custom date ranges using `pandas.date_range`.
- **Clean DOM Parsing:** Filters out embedded in-content video advertisements to extract accurate match cards.
- **Arabic Encoding Support:** Exports structured datasets with `utf-8-sig` encoding for seamless compatibility with Microsoft Excel and Power BI.
- **Rate Limiting:** Implements polite request delays (`time.sleep`) and custom browser headers.

## Extracted Data Schema
The scraper collects **9 attributes** per match:
- `Date`: Match date (`MM/DD/YYYY`)
- `Championship`: Tournament or league name
- `Round`: Matchweek or tournament stage
- `Team_A` & `Team_B`: Competing teams
- `Score`: Match result (`- - -` for upcoming fixtures)
- `Time`: Kickoff time
- `Status`: Match status (e.g., Finished, Upcoming)
- `Channel`: Broadcasting TV channel

## Tech Stack
- **Python 3**
- **Requests** (HTTP requests)
- **BeautifulSoup4** (HTML parsing)
- **Pandas** (Data structuring & CSV export)
- **tqdm** (Progress tracking)
