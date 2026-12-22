# Books Data Cleaning Project

An end-to-end Python data cleaning and exploratory data analysis (EDA) workflow built on **1,100 book records** (14 columns) fetched programmatically from the **OpenLibrary Search API** (`q="data"`).

## Project Overview
The notebook walks through four main stages while preserving intermediate CSV snapshots so each step is auditable and reproducible :

1. **Data Collection & Structural Cleaning**
   - Fetches paginated results from `https://openlibrary.org/search.json` with retry logic, backoff, and rate limiting (`0.7s` delay) .
   - Standardizes column names to `snake_case`, checks for duplicates/empty rows, and saves `raw_books_dataset.csv` and `structurally_cleaned_books.csv` .
2. **Dataset Overview & Missing Values**
   - Audits null counts, percentages, and row-level completeness (475 complete rows vs. 625 incomplete rows; 911 total missing cells initially) .
   - Imputes `author_name`, `author_key`, and `language` with `"Unknown"`, keeping metadata identifiers (`ia`, `cover_i`) and `first_publish_year` unfabricated (`books_after_missing_handling.csv`) .
3. **Data Types & Formatting**
   - Cleans whitespace/line breaks in `title`, parses stringified Python lists into `; `-delimited strings, and casts `first_publish_year` and `cover_i` to nullable `Int64` (`books_after_formatting.csv`) .
4. **Invalid Values & Outliers**
   - Validates domain rules (preserving zero-based `source_rank_on_page`) and applies the IQR method to `first_publish_year` and `edition_count`, retaining records after domain review .

## Dataset Schema
| Column | Description |
| :--- | :--- |
| `raw_key` | Unique OpenLibrary work identifier  |
| `title` | Book title  |
| `author_name` | Author name(s)  |
| `author_key` | OpenLibrary author identifier(s)  |
| `first_publish_year` | First publication year  |
| `edition_count` | Number of editions  |
| `language` | Language code(s)  |
| `ebook_access` | Electronic access status  |
| `has_fulltext` | Full-text availability flag  |
| `public_scan_b` | Public scan availability flag  |
| `cover_i` | Cover image identifier  |
| `ia` | Internet Archive identifier(s)  |
| `source_page` | API pagination page number  |
| `source_rank_on_page` | Zero-based rank within the page  |

## Tech Stack
- Python (`requests`, `pandas`, `numpy`, `ast`, `pathlib`) 
- Visualization (`matplotlib`, `seaborn`) 
- Jupyter Notebook 

