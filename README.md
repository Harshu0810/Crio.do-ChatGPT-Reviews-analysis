# ChatGPT Reviews Sentiment & Keyword Analysis

## Project Overview
This project analyzes customer reviews of **ChatGPT** using Python in Google Colab (`pandas`, `numpy`, `matplotlib`, `seaborn`, `TextBlob`, and `WordCloud`). The goal is to evaluate overall user satisfaction, measure sentiment polarity and subjectivity, compare text-based sentiment against star ratings, and extract recurring praise and complaint phrases.

### Core Business Question
> **How do users express satisfaction and frustration in ChatGPT reviews, and which features or issues most strongly shape positive versus negative ratings?**

---

## Dataset Summary
* **Source File:** `chatgpt_reviews.csv`
* **Total Records:** `196,727` reviews
* **Date Range:** July 25, 2023 to August 23, 2024
* **Columns:** `Review Id`, `Review`, `Ratings`, `Review Date`
* **Data Quality:** Only `6` missing review texts (filled with empty strings for safe NLP processing); no missing ratings or timestamps.

### Rating Distribution
| Star Rating | Review Count | Share of Total |
| :--- | :---: | :---: |
| **5 ★** | 150,215 | 76.4% |
| **4 ★** | 22,897 | 11.6% |
| **3 ★** | 8,157 | 4.1% |
| **2 ★** | 3,375 | 1.7% |
| **1 ★** | 12,083 | 6.1% |

* **Mean Rating:** `4.50` / 5.00 (Median: `5.0`, Std Dev: `1.08`)
* **Review Length:** Median `4` words; 90th percentile `22` words; 99th percentile `75` words.

---

## Methodology & Workflow
1. **Data Preparation & Standardization:**
   * Normalized column names to `snake_case` (`review_id`, `review`, `ratings`, `review_date`).
   * Cast `ratings` to numeric and parsed `review_date` into datetime and `year_month` periods.
   * Handled missing text entries (`fillna("")`) and deduplicated by `review_id`.
2. **Exploratory Data Analysis (EDA):**
   * Plotted rating distributions and monthly review volume trends (peaking in **May 2024** with `28,325` reviews and **July 2024** with `25,259` reviews).
3. **Sentiment Analysis (`TextBlob`):**
   * Computed **polarity** (`[-1, 1]`) and **subjectivity** (`[0, 1]`).
   * Categorized reviews into **Positive**, **Neutral**, and **Negative** bands and cross-tabulated them against star ratings.
4. **Keyword & Phrase Extraction:**
   * Filtered stopwords and extracted top unigrams/bigrams for positive (`4–5★`) and negative (`1–2★`) cohorts.
   * Generated frequency bar charts and a word cloud for positive feedback.

---

## Key Insights & Patterns
* **Strong Positive Skew with Bimodal Friction:** Roughly `88.0%` of reviews are 4–5 stars, while `1-star` reviews (`6.1%`) outnumber `2-star` (`1.7%`) and `3-star` (`4.1%`) reviews—indicating acute outages or login failures rather than mild dissatisfaction.
* **Praise Drivers (4–5 ★):** Users frequently highlight helpfulness, accuracy, speed, and comparisons such as *"user friendly"*, *"mind blowing"*, and *"better than google"*.
* **Criticism Drivers (1–2 ★):** Negative feedback centers on operational reliability—phrases like *"doesn't work"*, *"try again"*, *"error occurred"*, *"phone number"*, and *"can't login"*.
* **Short-Text Polarity Nuance:** Brief reviews (e.g., `"ok"` or `"good"`) can map to neutral or mild polarity even on high star ratings, making cross-checks against `Ratings` essential.

---

## Actionable Recommendations
1. **Prioritize Reliability & Auth Flows:** Investigate login/verification friction and retry errors first, as they drive the sharpest 1-star backlash.
2. **Protect Peak-Traffic Stability:** Maintain capacity scaling ahead of high-volume review months (such as late spring and mid-summer).
3. **Pair Lexicon Scores with Aspect Tagging:** Supplement `TextBlob` polarity with aspect-level tags (latency, billing, accuracy, onboarding) to separate UX issues from model-quality feedback.

---

## Repository Contents
* `ChatGPT_Reviews_Analysis.ipynb` — Google Colab notebook with data loading, cleaning, EDA, sentiment scoring, and visualizations.
* `README.md` — Project overview, dataset summary, methodology, findings, and recommendations.
