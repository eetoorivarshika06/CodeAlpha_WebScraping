# CodeAlpha_WebScraping

## Project Overview
Web scraping project for the CodeAlpha Data Analytics Internship (Task 1).

Scrapes the full [books.toscrape.com](https://books.toscrape.com) catalog — all **50 pages**, **1,000 books** — and saves structured data to a CSV file.

### Data Collected
| Field | Description |
|---|---|
| `title` | Book title |
| `price` | Listed price (GBP) |
| `rating` | Star rating (1–5) |
| `availability` | Stock status |

## Tools Used
- Python 3
- `requests` — HTTP requests
- `BeautifulSoup4` — HTML parsing
- `csv` (stdlib) — CSV output
- `time` (stdlib) — polite delay between requests

## How to Run

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run the scraper
python scrape_books.py
```

Output: `books_dataset.csv` generated in the project root.

## Key Insights
- Scraped 1,000 books across 50 pages
- Average book price: ~£35.07
- Ratings are evenly distributed across 1–5 stars
- All books marked as "In stock" on this demo site
