# Group03_PDS_2627
# What Makes a Music Artist Successful?
Group 03 – Programming for Data Science (2026/27)

## Team
- Rita Torres (20251474)
- Luna Rodrigues (20251490)
- Filipa Soares Franco (20251568)

## About
Analysis of the all-time most streamed artists dataset (500 artists after
cleaning) to understand what drives artist success: data quality checks
and wrangling (Q1–Q5), web scraping of artist locations and coordinates
from Wikipedia, two interactive Plotly maps (streams per artist and stream
density), and success profiles with an interactive artist comparator.

## Files
- `Group03_PDS_2627.ipynb` – main notebook
- `artist_streams.csv` – dataset provided by the course
- `artist_locations.csv` – locations and coordinates scraped from Wikipedia

## How to run
1. Install Python 3 and run `pip install -r requirements.txt`
2. Open the notebook in Jupyter and run all cells (Kernel → Restart & Run All)
3. The scraping cell (section 6.2) is slow. If `artist_locations.csv` is in
   the same folder, the notebook loads it instead of scraping again; delete
   the file to re-run the scraping from Wikipedia.

## Data sources
- Artist streams dataset provided by the course
- Wikipedia (https://en.wikipedia.org) – artist locations and coordinates
