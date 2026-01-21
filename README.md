![Python](https://img.shields.io/badge/Python-3.x-blue)

Baseball Stats Scraper

A Python-based web scraping project that extracts baseball game betting statistics from a live web page and exports the cleaned data to a CSV file. A local HTML file is included as a fallback source in case the live page is unavailable during development or testing.

🔍 Project Overview

This project scrapes baseball betting-related statistics such as:

Game ID

Team names

Expected runs per team

Over/Under totals

Moneyline favorites

The scraper retrieves HTML content from a live web page using HTTP requests, parses the data with BeautifulSoup, processes it using pandas, and saves the results in a structured CSV format. A local HTML file is optionally used as a backup to ensure consistent execution during development.

🛠️ Tools & Technologies

Python 3

requests – Fetching live web content

BeautifulSoup (bs4) – HTML parsing

pandas – Data cleaning and transformation

VS Code Live Server – Development and fallback testing

✨ Features

Scrapes live baseball betting statistics from a web page

Fallback to local HTML file if live fetch fails

Converts scraped data into a pandas DataFrame

Cleans and formats numeric fields

Exports results to sports_statistics.csv

Displays the first 10 rows for verification

🚀 Getting Started
Prerequisites

Python 3.7 or higher

Internet connection (for live scraping)

VS Code with Live Server (optional fallback)

Installation
pip install -r requirements.txt

# main.py
# Complete Baseball Stats Web Scraping Script

import requests
from bs4 import BeautifulSoup
import pandas as pd

# Step 3.1: Fetch HTML Content
url = "http://127.0.0.1:5500/baseball_stats.html"
response = requests.get(url)

if response.status_code != 200:
    raise Exception(f"Failed to fetch page. Status code: {response.status_code}")
else:
    print("Page fetched successfully.")

soup = BeautifulSoup(response.text, 'html.parser')

# Step 3.2: Extract the Required Data
games_data = []

# Locate the table
table = soup.find("table")

# Find all rows (skip header row)
rows = table.find_all("tr")[1:]

for row in rows:
    cells = row.find_all("td")

    # Extract expected runs for both teams if present
    # If your HTML has one column for Expected Runs per team, adjust accordingly
    # Here we assume two separate columns for Team 1 and Team 2
    game_data = {
        "game_id": cells[0].get_text(strip=True),
        "team_1": cells[1].get_text(strip=True),
        "team_2": cells[2].get_text(strip=True),
        "expected_runs_team_1": float(cells[3].get_text(strip=True)),
        "expected_runs_team_2": float(cells[4].get_text(strip=True)),
        "over_under": float(cells[5].get_text(strip=True)),
        "moneyline_favorite": cells[6].get_text(strip=True)
    }

    games_data.append(game_data)

print(f"Extracted {len(games_data)} games.")

# Step 3.3: Convert scraped data into a pandas DataFrame
df = pd.DataFrame(games_data)

# Step 5.1: Save to a CSV File

# Rename columns to match expected CSV header
df.rename(columns={
    'game_id': 'GameID',
    'team_1': 'Team 1',
    'team_2': 'Team 2',
    'expected_runs_team_1': 'Expected Runs (Team 1)',
    'expected_runs_team_2': 'Expected Runs (Team 2)',
    'over_under': 'Over/Under',
    'moneyline_favorite': 'Moneyline Favorite'
}, inplace=True)

# Export DataFrame to CSV
csv_file = 'sports_statistics.csv'
df.to_csv(csv_file, index=False)
print(f"Data successfully saved to {csv_file}!")

# Display first 10 rows for verification
print("\nFirst 10 rows:")
print(df.head(10))

Running the Project
Option 1: Scrape Live Web Page (Default)
python main.py

Option 2: Use Local HTML Fallback

Open baseball_stats.html in VS Code

Start Live Server (Go Live)

Run the script

python main.py

<img width="554" height="312" alt="image" src="https://github.com/user-attachments/assets/63d81b98-4d05-4185-a32f-d9d37648f5c1" />

<img width="554" height="312" alt="image" src="https://github.com/user-attachments/assets/4335300a-db2c-4717-b454-859d335edd97" />

📄 Output Format

The generated CSV file contains the following columns:

GameID, Team 1, Team 2, Expected Runs (Team 1), Expected Runs (Team 2), Over/Under, Moneyline Favorite


Example row:

1,Dragons,Unicorns,4.5,3.8,8.5,Dragons

📌 Skills Demonstrated

Live web scraping using HTTP requests

HTML inspection and parsing

Data extraction and normalization

Data analysis with pandas

Error handling and fallback strategies

Writing reproducible, well-documented Python code

⚠️ Ethical Notice

This project scrapes publicly accessible data for educational purposes only. No authentication, rate-limited, or restricted content is accessed.

📜 License

MIT License
