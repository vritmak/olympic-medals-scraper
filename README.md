# 🏅 All-Time Olympic Medals Scraper & Visualizer

A beginner-friendly Python web scraping and data visualization project built in Jupyter Notebook. It scrapes Wikipedia's **All-time Olympic Games medal table**, cleans messy real-world HTML text (footnotes, parenthetical codes, and formatted numbers), exports a clean CSV dataset, and generates medal breakdown charts.

## 📊 Sample Output

![Top 10 Olympic Nations — Medal Breakdown](olympic_medals_chart.png)

## ✨ What This Project Does
- **Scrapes Static HTML Tables:** Fetches Wikipedia's medal table using `requests` (with a custom `User-Agent` header) and parses the DOM with `BeautifulSoup`.
- **Cleans Messy Text:** Uses regular expressions (`re`) and string normalization to strip bracketed footnotes (e.g., `[a]`, `[Z]`), country codes (`(USA)`), commas in large numbers, and summary `"Totals"` rows.
- **Exports Clean Data:** Converts numeric fields to integers and saves a ready-to-use dataset (`olympic_medals_clean.csv`).
- **Visualizes Results:** Plots both a horizontal total-medals chart and a stacked Gold/Silver/Bronze chart for the Top 10 nations using `matplotlib`.

## 🛠️ Tech Stack
- **Python 3**
- **Jupyter Notebook**
- **Requests** & **BeautifulSoup4** (Web Scraping)
- **Pandas** (Data Manipulation & CSV Export)
- **Matplotlib** (Data Visualization)

## 📁 Project Structure
```text
├── olympics_scraper.ipynb     # Step-by-step scraping & plotting notebook
├── olympic_medals_clean.csv   # Cleaned output dataset
├── olympic_medals_chart.png   # Generated stacked bar chart
├── requirements.txt           # Python dependencies
└── README.md
```

## 🚀 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```
   Open `olympics_scraper.ipynb` and run the cells from top to bottom (`Shift + Enter`).

## 📝 Notes
- Built for educational purposes using publicly available data from [Wikipedia](https://en.wikipedia.org/wiki/All-time_Olympic_Games_medal_table).