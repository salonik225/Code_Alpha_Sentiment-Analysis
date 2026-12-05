<div align="center">

# 🛒 Amazon Customer Reviews — NLP Sentiment & Emotion Analysis

**End-to-end Natural Language Processing pipeline analyzing 21,000+ Amazon customer reviews for sentiment polarity, rating alignment, emotion profiling, and temporal trends.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![VADER](https://img.shields.io/badge/VADER-Sentiment%20Analysis-FF6F00?style=for-the-badge)
![NRCLex](https://img.shields.io/badge/NRCLex-Emotion%20Detection-8E44AD?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

---

## 📌 Project Overview

This repository contains the **Task 4 NLP Sentiment & Emotion Analysis (`T4_NLP_Code_Alpha.ipynb`)** project. Starting from **21,214** raw customer reviews spanning **August 2007 to September 2024** across **149 countries/regions**, the pipeline cleans and preprocesses review text, performs exploratory data analysis (EDA), evaluates sentiment using **VADER**, compares lexicon predictions against actual star ratings, extracts 10 emotion & polarity dimensions via **NRCLex**, tracks monthly sentiment dynamics, and exports an enriched **17-column** dataset.

### ✨ Key Highlights at a Glance

| Metric | Observed Result |
| :--- | :--- |
| **Raw Dataset Size** | `21,214` rows × `9` columns (`13.08 MB`) |
| **Cleaned Dataset Size** | `21,055` rows × `17` columns (`30.33 MB`) |
| **Time Span** | `2007-08-27` to `2024-09-17` |
| **Geographic Coverage** | `148` unique country codes in cleaned data (Top: `US`, `GB`, `CA`, `IN`) |
| **Average Star Rating** | **`2.19` / 5.0** (`62.33%` 1-star vs. `21.51%` 5-star) |
| **Average Review Length** | **`83.83` words** (median: `57`, max: `1,783` words) |
| **VADER Sentiment Split** | **Positive:** `48.20%` · **Negative:** `44.72%` · **Neutral:** `7.08%` |
| **Mean VADER Compound Score** | **`+0.028`** |
| **Rating–Sentiment Agreement** | **`64.84%`** overall (`82.20%` on 4–5★, `61.03%` on 1–2★) |

---

## 📂 Repository Structure

```text
Task 4/
├── Amazon_Reviews.csv                     # Raw customer review dataset (21,214 rows, 9 columns)
├── T4_NLP_Code_Alpha.ipynb                # Main NLP analysis notebook (40 cells, 10 visualizations)
├── Amazon_Sentiment_Analysis_Results.csv  # Enriched output dataset (21,055 rows, 17 columns)
└── README.md                              # Project documentation
```

| File | Description | Dimensions | Size |
| :--- | :--- | :--- | :--- |
| [`Amazon_Reviews.csv`](./Amazon_Reviews.csv) | Raw scraped review export containing reviewer metadata, star rating text (`Rated X out of 5 stars`), dates, titles, and full review text. | `21,214 × 9` | `13.08 MB` |
| [`T4_NLP_Code_Alpha.ipynb`](./T4_NLP_Code_Alpha.ipynb) | Complete Jupyter/Colab notebook implementing cleaning, EDA, text preprocessing, VADER, NRCLex, and temporal analysis. | `40 cells` | `1.14 MB` |
| [`Amazon_Sentiment_Analysis_Results.csv`](./Amazon_Sentiment_Analysis_Results.csv) | Final processed dataset with cleaned/tokenized text, word counts, VADER scores, rating sentiment bins, NRCLex emotion dictionaries, and `Month-Year`. | `21,055 × 17` | `30.33 MB` |

---

## 🔄 NLP Pipeline Architecture

```mermaid
flowchart LR
    A["Raw CSV<br/>(21,214 rows)"] --> B["Data Cleaning<br/>Dedup, Drop Null Text,<br/>Parse Dates & Ratings<br/>(21,055 rows)"]
    B --> C["Exploratory Data Analysis<br/>Ratings, Lengths, Countries"]
    B --> D["Text Preprocessing<br/>Regex Clean + Stopwords<br/>(Keep: not, no, never)"]
    D --> E["Word Frequency &<br/>WordCloud"]
    B --> F["VADER Sentiment<br/>Compound Score & Labels"]
    F --> G["Rating vs. VADER<br/>Alignment (64.84%)"]
    D --> H["NRCLex Emotion<br/>Profiling (10 Categories)"]
    F --> I["Monthly Sentiment<br/>Trends (2007–2024)"]
    G & H & I --> J["Export Enriched CSV<br/>(17 Columns)"]
```

---

## 🧾 Dataset Schema

<details>
<summary><b>Click to expand column definitions (Raw 9 columns + 8 Engineered columns)</b></summary>

### Raw Columns (`Amazon_Reviews.csv`)
| Column | Raw Format / Notes | Non-Null (Raw) |
| :--- | :--- | :---: |
| `Reviewer Name` | Display name of the reviewer | `21,214` |
| `Profile Link` | Relative reviewer profile URL (`/users/...`) | `21,163` |
| `Country` | Two-letter ISO country code (`US`, `GB`, `CA`, `IN`, etc.) | `21,054` |
| `Review Count` | Number of reviews posted by the user (e.g., `1 review`, `9 reviews`) | `21,055` |
| `Review Date` | ISO-8601 timestamp (`YYYY-MM-DDTHH:MM:SS.000Z`) | `21,055` |
| `Rating` | Text rating (`Rated 1 out of 5 stars` … `Rated 5 out of 5 stars`) | `21,055` |
| `Review Title` | Headline summary of the review | `21,055` |
| `Review Text` | Full customer review body | `21,055` |
| `Date of Experience` | Reported experience date (e.g., `September 16, 2024`) | `20,947` |

### Engineered Columns Added in `Amazon_Sentiment_Analysis_Results.csv`
| Column | Description |
| :--- | :--- |
| `Review Length` | Total word count of `Review Text` |
| `Cleaned Review` | Lowercased alphabetic text with HTML tags, URLs, and special characters removed |
| `Processed Review` | `Cleaned Review` after removing `scikit-learn` English stopwords while retaining `'not'`, `'no'`, and `'never'` |
| `Sentiment Score` | VADER `compound` polarity score in `[-1.0, +1.0]` computed on raw `Review Text` |
| `Sentiment` | VADER label: `Positive` (`>= 0.05`), `Negative` (`<= -0.05`), or `Neutral` (`-0.05` to `0.05`) |
| `Rating Sentiment` | Ground-truth bucket derived from numeric `Rating`: `Negative` (`1–2★`), `Neutral` (`3★`), `Positive` (`4–5★`) |
| `Emotions` | Dictionary of raw `NRCLex` emotion/sentiment word match counts per review |
| `Month-Year` | Monthly period (`YYYY-MM`) extracted from `Review Date` |

</details>

---

## 📊 Analytical Findings & Insights

### 1. Data Cleaning & Quality
- **Duplicates & Missing Text:** Out of `21,214` raw records, `2` duplicate rows and `159` rows missing `Review Text` were removed, yielding **`21,055` valid reviews**.
- **Remaining Minor Nulls in Output:** Only `Country` (`1`), `Date of Experience` (`108`), and `Processed Review` (`2` — reviews composed solely of stopwords/punctuation) contain empty values in the final CSV.

---

### 2. Customer Rating & Geographic Distribution
Customer ratings are **strongly polarized**, heavily skewed toward 1-star complaints (`62.33%`), resulting in a low overall mean rating of **`2.19` / 5.0**.

| Star Rating | Review Count | Share (%) | Rating Sentiment Bucket |
| :---: | :---: | :---: | :--- |
| ⭐ **1 Star** | `13,123` | `62.33%` | Negative (`68.15%` combined) |
| ⭐⭐ **2 Stars** | `1,227` | `5.83%` | Negative |
| ⭐⭐⭐ **3 Stars** | `885` | `4.20%` | Neutral (`4.20%`) |
| ⭐⭐⭐⭐ **4 Stars** | `1,292` | `6.14%` | Positive (`27.64%` combined) |
| ⭐⭐⭐⭐⭐ **5 Stars** | `4,528` | `21.51%` | Positive |

- **Top Markets by Review Volume:** `US` (`9,286`), `GB` (`7,294`), `CA` (`708`), `IN` (`629`), `IE` (`242`), `DK` (`239`), `NL` (`215`), `AU` (`186`), `DE` (`181`), and `IT` (`150`).
- **Review Length Stats:** Mean **`83.83` words** (SD `94.06`), IQR `26`–`107` words, Median `57` words, Range `1`–`1,783` words.

---

### 3. Vocabulary & Pain-Point Themes
After stopword removal (preserving negation terms `'not'`, `'no'`, `'never'`), the top 15 tokens reveal the primary drivers of customer feedback:

| Rank | Token | Frequency | Rank | Token | Frequency | Rank | Token | Frequency |
| :---: | :--- | :---: | :---: | :--- | :---: | :---: | :--- | :---: |
| 1 | `amazon` | `32,238` | 6 | `s` | `8,184` | 11 | `prime` | `5,837` |
| 2 | `not` | `16,999` | 7 | `no` | `8,146` | 12 | `item` | `5,419` |
| 3 | `t` | `14,217` | 8 | `delivery` | `7,850` | 13 | `account` | `5,287` |
| 4 | `customer` | `10,833` | 9 | `order` | `6,693` | 14 | `just` | `5,153` |
| 5 | `service` | `10,812` | 10 | `time` | `6,325` | 15 | `refund` | `5,019` |

> [!NOTE]
> High frequencies of `not`, `no`, `customer`, `service`, `delivery`, `order`, `prime`, `account`, and `refund` indicate that **customer support, delivery reliability, Prime billing, account verification/locks, and refunds** dominate review discussions. Single-letter tokens `t` and `s` appear due to splitting contractions (e.g., *don't*, *it's*) when removing non-alphabetic characters.

---

### 4. VADER Sentiment vs. Star Rating Alignment
Using **VADER** (`SentimentIntensityAnalyzer`) on raw `Review Text` with standard thresholds (`>= 0.05` Positive, `<= -0.05` Negative):

- **Predicted Distribution:** `10,149` **Positive** (`48.20%`) · `9,416` **Negative** (`44.72%`) · `1,490` **Neutral** (`7.08%`)
- **Overall Agreement with Star Ratings:** **`64.84%`**

| Actual Rating Bucket \ VADER Prediction | Negative | Neutral | Positive |
| :--- | :---: | :---: | :---: |
| **Negative (`1–2★`)** | **61.03%** | 4.94% | **34.03%** |
| **Neutral (`3★`)** | 32.99% | **12.54%** | 54.46% |
| **Positive (`4–5★`)** | 6.29% | 11.51% | **82.20%** |

> [!TIP]
> **Why do `34.03%` of 1–2★ reviews score Positive in VADER?**  
> Unhappy customers frequently include polite language, positive comparisons (*"I used to love Amazon..."*, *"great product, terrible delivery"*), or sarcasm—causing lexicon-based compound scores to lean positive even when the overall rating is 1 star. Fine-tuning a transformer model (e.g., RoBERTa/DistilBERT) is a natural next step to capture sarcasm and contextual contrast.

---

### 5. Emotion Profiling (`NRCLex`)
Across all `21,055` cleaned reviews, `NRCLex` detected the following cumulative emotion & polarity word associations:

| Emotion / Polarity | Total Mentions | Share of Total Matches |
| :--- | :---: | :--- |
| `positive` | `103,329` | ████████████████████ `24.72%` |
| `trust` | `58,583` | ███████████ `14.02%` |
| `negative` | `57,524` | ███████████ `13.76%` |
| `anticipation` | `54,107` | ██████████ `12.95%` |
| `joy` | `30,280` | ██████ `7.25%` |
| `sadness` | `28,881` | █████ `6.91%` |
| `anger` | `24,888` | █████ `5.96%` |
| `fear` | `23,340` | ████ `5.58%` |
| `surprise` | `19,717` | ████ `4.72%` |
| `disgust` | `17,275` | ███ `4.13%` |

---

## 📈 Visualizations Included in the Notebook

The notebook [`T4_NLP_Code_Alpha.ipynb`](./T4_NLP_Code_Alpha.ipynb) renders **10 analytical plots**:
1. **Distribution of Amazon Customer Ratings** — Count plot across 1–5 stars
2. **Distribution of Review Length** — Word-count histogram with KDE overlay
3. **Top 10 Countries by Average Rating** — Bar chart of highest-rated regions
4. **Top 15 Most Frequently Used Words** — Horizontal bar plot from processed text
5. **Word Cloud of Amazon Customer Reviews** — Visual prominence of frequent terms
6. **Amazon Customer Sentiment Distribution** — Positive / Neutral / Negative review counts
7. **Actual Rating vs. Predicted Sentiment** — Normalized grouped bar comparison
8. **Emotion Distribution in Amazon Reviews** — Bar chart of all 10 `NRCLex` categories
9. **Monthly Sentiment Trends** — Time-series volume of Positive, Negative, and Neutral reviews (`2007–2024`)
10. **Average Monthly Sentiment Score** — Monthly mean VADER compound trajectory with zero baseline

---

## 🚀 Getting Started

### Prerequisites
- **Python 3.x** (tested in Google Colab / Python 3.13 environment)
- Required packages:
  ```bash
  pip install pandas numpy matplotlib seaborn scikit-learn wordcloud vaderSentiment NRCLex nltk
  ```

### Running the Notebook
1. Ensure [`Amazon_Reviews.csv`](./Amazon_Reviews.csv) is in the same working directory as [`T4_NLP_Code_Alpha.ipynb`](./T4_NLP_Code_Alpha.ipynb).
2. Open the notebook in **Jupyter Lab / Notebook**, **VS Code**, or **Google Colab**.
3. Run all cells sequentially. NLTK corpora (`punkt`, `punkt_tab`, `wordnet`, `omw-1.4`) are downloaded automatically in Cell 31.
4. The final cell exports the processed dataset to [`Amazon_Sentiment_Analysis_Results.csv`](./Amazon_Sentiment_Analysis_Results.csv).

> [!IMPORTANT]
> **Reproducibility Note:** In the original notebook sequence, Cell 4 runs `pd.to_numeric(df['Rating'], errors='coerce')` on string ratings (`"Rated X out of 5 stars"`), which Cell 12 explicitly repairs by reloading the raw CSV and extracting digits via regex (`r'(\d+)'`). If modifying the notebook, you can remove the premature `pd.to_numeric` call in Cell 4 and extract digits directly during initial cleaning.

---

## 🛠️ Tech Stack

- **Data Manipulation:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`, `wordcloud`
- **Text Preprocessing:** `re`, `scikit-learn` (`ENGLISH_STOP_WORDS`), `collections.Counter`
- **Sentiment & Emotion NLP:** `vaderSentiment`, `NRCLex`, `nltk`

---

## 💡 Future Improvements

- Replace or benchmark lexicon-based **VADER** against transformer models (e.g., `cardiffnlp/twitter-roberta-base-sentiment` or `nlptown/bert-base-multilingual-uncased-sentiment`) to resolve sarcasm and mixed-polarity 1-star reviews.
- Handle apostrophe contractions cleanly (e.g., expanding *don't* → *do not* before regex cleaning) to eliminate stray single-letter tokens (`t`, `s`).
- Add **Topic Modeling (LDA / BERTopic)** on 1-star negative reviews to quantify complaint categories (delivery, customer support, refunds, account holds).
