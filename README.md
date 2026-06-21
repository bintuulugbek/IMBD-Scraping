## 🎬 Top 250 Movies — Web Scraping & Analysis

This project focuses on building a complete web scraping and data engineering pipeline to extract, clean, and analyze the Top 250 Movies dataset. The goal is to transform raw web data into a structured format suitable for data analysis and visualization.

The system scrapes detailed movie information including:
🎞️ Movie title
📅 Release year
⭐ IMDb rating
🗳️ Number of votes
⏱️ Runtime duration
🎭 Genres
🎬 Directors
🎭 Main actors

### Technologies Used
- Python — Core programming language
- Requests — HTTP requests handling
- BeautifulSoup (bs4) — HTML parsing and data extraction
- Selenium — Dynamic content rendering and page interaction
- Pandas — Data cleaning and CSV generation

### ⚙️ Workflow

The project follows a structured ETL-like pipeline:

1. **Data Extraction**
Fetches IMDb Top 250 pages
Handles static and dynamically loaded content using Selenium
2. **Parsing & Transformation**
Extracts required fields from HTML structure
Cleans inconsistent or missing values
Normalizes text (genres, names, runtime formats)
3. **Data Structuring**
Converts raw scraped data into a structured tabular format using Pandas
4. **Export**
Saves final dataset as a clean CSV file for analytics or visualization

This project improved my ability to design and implement a full web scraping workflow, including handling dynamic pages and extracting structured data from unstructured HTML. It also strengthened my practical understanding of turning raw web data into a usable analytical asset.