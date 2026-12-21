# What makes a music artist successful?

**Programming for Data Science (PDS) 2026/2027**
NOVA Information Management School

This project analyses the **500 all-time most streamed artists** on a major music streaming platform. We clean the raw dataset, answer the project questions, enrich every artist with the **coordinates of their birthplace/origin scraped from Wikipedia**, build **interactive world maps** and, in the final part, create **new variables, a simple stream prediction system, artist archetypes and comparison tools** to understand what makes artists popular.

Everything (code, decisions and explanations) is inside one notebook: `Group17_PDS_2627.ipynb`.

---

## Group members

| Name | Student number |
|---|---|
| Carolina Marques | 20251346 |
| Mafalda Simões | 20251291 |
| Mateus Rodrigues | 20251318 |
| Vitalii Khvan | 20250005 |

**Public repository:** https://github.com/mafaldasimoes12345/PDS-project

---

## Repository structure

```
PDS-project/
├── Group17_PDS_2627.ipynb                   # The whole project (sections 0 to 7)
├── artist_streams.csv                       # Original (raw) dataset given by the professors
├── artist_streams_clean.csv                 # Clean dataset (created in section 1)
├── datafiles/
│   └── artist_data_with_coordinates.csv     # Clean data + birthplace/origin + coordinates (created in section 6)
├── requirements.txt                         # Python packages needed to run the notebook
├── .gitignore
└── README.md
```

---

## Dataset

`artist_streams.csv` contains the all-time streaming metrics of the world's most streamed artists on a major music streaming platform. It has 511 rows (500 artists after cleaning), one per artist. All stream counts are **in millions** and were extracted in 2026.

| Variable | Description |
|---|---|
| `Artist ID` | Unique identifier of the artist |
| `Artist Name` | Name of the artist |
| `Sex` | Sex of the artist (empty for 22 groups → `Mixed/Unknown` after cleaning) |
| `Country of Origin` | Country associated with the artist |
| `Primary Language` | Main language of the artist |
| `Primary Genre` | Main musical genre |
| `Artist Type` | `Solo` or `Group` |
| `Debut Year` | Year of the artist's debut |
| `Update Date` | Date of the last update of the record |
| `Year` | Year of the extraction (2026) |
| `Total Streams` | Total streams |
| `Lead Streams` / `Feature Streams` | Streams as the main artist / as a guest |
| `Solo Streams` / `Collaborative Streams` | Streams of solo work / of collaborations |

Two rules were used to recover missing values: **Total = Solo + Collaborative** (exact) and **Total = Lead + Feature** (approximate, with differences below 1% of the total).

---

## Installation and how to run

1. **Clone the repository**
   ```bash
   git clone https://github.com/mafaldasimoes12345/PDS-project.git
   cd PDS-project
   ```
2. **Install the packages** (a virtual environment is recommended)
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. **Open `Group17_PDS_2627.ipynb`** in Jupyter or VS Code and run all the cells **from the first to the last** (Restart & Run All).

**Important notes**
* **Google Chrome must be installed.** Section 6 uses Selenium to open Chrome and search Wikipedia (the driver is downloaded automatically by Selenium).
* **Internet access is needed** for the scraping (section 6) and for the background of the maps.
* **The scraping is resumable.** The results are saved in `datafiles/artist_data_with_coordinates.csv` (a checkpoint every 25 artists), together with the outcome of every attempt in the column `Scrape stage`. When the notebook runs again, only the artists that were never searched are scraped; artists that were searched and not found are recorded and not searched again. Set `RUN_SCRAPING = True` to scrape everyone again.
* The **exact version of every package** is printed in section 0.

---

## Notebook structure and methodology

### 0. Environment setup
Imports of all the libraries, plot theme and versions of the packages.

### 1. Data Wrangling
All the cleaning decisions are explained in the notebook and summarised in a table (section 1.5):

| Problem | Rows | Decision |
|---|---|---|
| Exact duplicates | 10 | Removed |
| Empty row (`Artist ID = 500`) | 1 | Removed |
| Missing stream values | 25 | Recovered with `Total = Solo + Collab` and `Total = Lead + Feature` |
| Missing `Sex` (all are groups) | 22 | New category `Mixed/Unknown` instead of the most common value |
| Years stored as decimals | 500 | Converted to integer |
| Typos / inconsistent labels | 12 | `Sertanjeo → Sertanejo`, `Nu Metal → Metal`, `Scotland → United Kingdom` |
| Negative values created by the recovery | 2 | Set to 0 |
| Brands / audio series (Disney, League of Legends…) | 4 | Kept, but flagged with `Is Artist = False` and left out of the artist analysis |
| Outliers (superstars) | 49 | Kept (they are real); we use medians and log scales |

Result: `artist_streams_clean.csv` with **500 rows and no missing values**.

### 2. Exploratory Data Analysis
* **500** unique entries (**496** real artists); **102** Pop artists (113 with K-Pop).
* Most common genre: **Hip-Hop (115)**. Most common country: **United States (265)**. Top 3 languages: **English (340), Spanish (105), Portuguese (15)**.

### 3. Dataset dates
* The most recent update was on **1 July 2026** and the oldest on **1 July 2025**.
* **10 artists** were last updated in July 2025 and need an update.

### 4. Career span and collaborations
* **Career length has almost no relation with total streams** (Spearman ≈ −0.01). A shuffle test shows that the strong negative correlation of "streams per year" is only a consequence of dividing by the career length.
* **Top 5 artists that benefit most from collaborations:** Amitabh Bhattacharya, Irshad Kamil, DJ Luian, Kumaar and Magenta (100% collaborative streams, ties broken by the number of collaborative streams).

### 5. Three additional insights
1. **Streams are concentrated:** the top 10 artists (2%) have 10.6% of all streams and the top 50 have 30.6%.
2. **Collaborations depend on the genre:** Filmi, EDM and Reggaeton get more than 85% of their streams from collaborations, Rock only ~2%. The language gap is mostly explained by the genre.
3. **Few women, but as successful as men:** only 22% of solo artists are women, but their median streams are almost the same as men's.

### 6. Advanced topic – Web scraping and interactive maps
* **Stage 1 – artist page (Selenium + BeautifulSoup):** each artist is searched on Wikipedia with a list of exact title endings (`(rapper)`, `(singer)`, `(band)`…) to avoid wrong pages (e.g. *Drake*, *Future*, *Pitbull*). The birthplace (`Born`) or origin (`Origin`) is read from the artist's infobox.
* **Stage 2 – coordinates (requests + BeautifulSoup):** the links of the place are followed and the coordinates are read from the page.
* **Validation:** error log by stage, coverage of **489 of 496 artists**, and a manual check of a random sample.
* **Maps (Plotly):** a world map with one marker per artist (size = total streams, colour = genre; hover with name, birthplace/origin, total streams and % solo/collaborative streams) and a density map of streams. The United States has 57% of the mapped streams, and Latin America and some cities (New York, Los Angeles, Atlanta, London) appear as clear hubs.

### 7. Data Science in Action

| Step | Question | How |
|---|---|---|
| 7.1 New variables | How can we describe a career better than with Total Streams? | `Streaming Years`, `Era`, `Momentum` (streams per year on streaming), `% Feature`, `Region` and a **Career Score** (0–100, weighted percentiles, checked with equal weights) |
| 7.2 Deep dive | Do era, genre and career length change how streams are built? | Medians by group, boxplots, stacked bar chart and Spearman correlation |
| 7.3 Prediction system | Can the profile of an artist predict their streams? | Median of the artists with the same genre, type and era, compared with a baseline; function `predict_streams()` with the usual range (25%–75%) |
| 7.4 Artist archetypes | Are there different ways of being a top artist? | 4 archetypes defined with simple rules; `crosstab` + heatmap by genre and region |
| 7.5 Comparison tools | How can a user compare artists? | `similar_artists()` (distance between percentiles), `compare_artists()` (grouped bar chart) and an interactive Plotly chart |

---

## Main conclusions

1. **Streaming success is very concentrated:** the top 50 artists (10%) have 30.6% of the streams, and artists from the United States have 57%.
2. **The profile does not decide the volume:** knowing the genre, type and era of an artist does not improve the prediction of their streams (81% vs 83% of the artists between half and double of the prediction, each artist predicted only from the other artists). Inside the top 500, success depends on things that are not in the data (hit songs, marketing, timing).
3. **The era matters more than the career length:** older and newer artists have similar totals, but streaming-era artists collect streams **1.7× faster**.
4. **There are four ways of being a top artist:** *Global Superstars*, *Collaboration-Driven*, *Solo Hitmakers* and *Catalogue Legends*.
5. **Collaborating is a style, not a formula:** the % of collaborative streams is not related to total streams, but it changes a lot between genres, and the biggest stars combine solo hits with collaborations.

---

## Limitations

* Only the **top 500** artists are available, so we cannot study what makes an artist *enter* the top.
* The data is a **single snapshot** (2026); growth over time cannot be observed.
* The maps use the **birthplace/origin** of the artist, not where they live or work; 7 artists could not be located.
* The Career Score weights and the archetype rules are choices of our group (both are explained in the notebook).

---

## Sources and references

* Dataset: *All-time most streamed artists*.
* Wikipedia (birthplaces/origins and coordinates): https://en.wikipedia.org/wiki/Main_Page, following the [Wikimedia User-Agent policy](https://foundation.wikimedia.org/wiki/Policy:Wikimedia_Foundation_User-Agent_Policy).
* Start of the streaming era (2008), used to build `Streaming Years`, `Era` and `Momentum`: Spotify launched in 2008 ([Wikipedia – Spotify](https://en.wikipedia.org/wiki/Spotify)). This year is a choice of our group, not a variable of the dataset.
* Documentation: [pandas](https://pandas.pydata.org/docs/), [Matplotlib](https://matplotlib.org/stable/), [seaborn](https://seaborn.pydata.org/), [Plotly](https://plotly.com/python/), [Selenium](https://www.selenium.dev/documentation/), [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/).
