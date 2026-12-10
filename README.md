# Web Scraping Project

Book Data Extraction using Python and BeautifulSoup

## Overview

This project scrapes book data from the public practice website [Books to Scrape](https://books.toscrape.com) and creates a clean, custom dataset for analysis.

## What the project does

- Sends HTTP requests using `requests`
- Parses the HTML structure using `BeautifulSoup`
- Navigates through 5 pages (pagination) to collect 100 books
- Cleans the data (price converted to number, rating converted to 1-5)
- Saves the final dataset as a CSV file

## Data collected

| Column       | Description                     |
|--------------|---------------------------------|
| Book Name    | Title of the book               |
| Price        | Price in £ (float)              |
| Rating       | Star rating from 1 to 5         |
| Availability | Stock status                    |

## Tools and libraries

- Python 3
- requests
- BeautifulSoup (bs4)
- pandas

## How to run

```bash
pip install requests beautifulsoup4 pandas
```

Open the notebook and run all cells. It creates `web_scraped_books.csv`.

## Project files

- `Web_Scraping.ipynb` - scraping and analysis code
- `web_scraped_books.csv` - collected dataset
- `output.png` - output screenshot

## Output

![Output](output.png)

## Key learnings

- Understanding HTML structure and finding the right tags
- Handling web navigation with pagination
- Cleaning scraped data using pandas
- Scraping politely using `time.sleep()`

## Author

Dharani Ramalingam
