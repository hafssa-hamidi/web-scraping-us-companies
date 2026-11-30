# Web Scraping – Largest US Companies by Revenue

A Python script that scrapes the table of the **largest companies in the United States by revenue** from Wikipedia and saves it as a clean CSV file, ready for analysis.

## How it works

```
Wikipedia page ──► requests ──► BeautifulSoup ──► Pandas DataFrame ──► companies.csv
                  (get HTML)    (find the table,    (one row per
                                 headers and rows)   company)
```

1. Downloads the page with `requests`
2. Parses the HTML with `BeautifulSoup` and finds the `wikitable` table
3. Extracts the column headers and every row of data
4. Builds a Pandas DataFrame and exports it to `companies.csv`

## Output

`companies.csv` contains the **top 100 companies** with these columns:

| Rank | Name | Industry | Revenue (USD millions) | Revenue growth | Employees | Headquarters |
|---|---|---|---|---|---|---|
| 1 | Walmart | Retail | 648,125 | 6.0% | 2,100,000 | Bentonville, Arkansas |
| 2 | Amazon | Retail and cloud computing | 574,785 | 11.9% | 1,525,000 | Seattle, Washington |

## Tech stack

- Python
- Requests
- BeautifulSoup
- Pandas

## Getting started

```bash
pip install requests beautifulsoup4 pandas
python scrapping.py
```

The CSV file is created in the project folder.

## What I learned

- Sending HTTP requests and reading HTML
- Navigating the HTML structure with BeautifulSoup (`find`, `find_all`)
- Turning unstructured web data into a structured dataset with Pandas

## Author

**Hafssa Hamidi** – Software engineer (ENSA Marrakech), M2 student at Université de Lorraine
[LinkedIn](https://www.linkedin.com/in/hafssa-hamidi-0a7593204)
