# 🎬 IMDb Top 250 Movies Analytics Dashboard (Power BI)

An end-to-end data cleaning and interactive business intelligence dashboard built using **Power Query** and **Microsoft Power BI** to analyze box office performance, estimated profitability, return on investment (ROI), and audience ratings across the IMDb Top 250 Movies dataset.

---

## 📊 Dashboard Preview

![IMDb Top 250 Movies Analytics Dashboard](dashboard_preview.png)

---

## 🎯 Project Objectives
- Evaluate overall box office revenue (`Total Gross`), net production margin (`Estimated Profit`), and overall `ROI %`.
- Identify the top-performing movies by worldwide gross and estimated profit (up to 2025 releases).
- Analyze profitability across movie genres (`primary_genre`) and MPAA age classifications (`contentRating`).
- Enable dynamic exploration through interactive slicers (`Genre`, `Content Rating`, and `Release Year`).

---

## 📁 Dataset Source & Attribution
- **Dataset:** [IMDb Top 250 Movies Dataset](https://kaggle.com)
- **Author:** Arpit Kushwaha (Kaggle)
- **Scope:** Top 250 rated movies on IMDb including metadata on release dates, runtime, genres, production companies, content ratings, budgets, worldwide gross revenue, IMDb ratings, and Metascores.

---

## 🧹 Data Cleaning & Transformation (Power Query)
Before building the visualizations, several data preparation steps were performed in Power Query:
1. **Handling Missing & Empty Values:** Standardized blank strings (`""`) into proper `null` values and removed incomplete records.
2. **Date Standardization:** Converted `releaseDate` from US text format (`MM/DD/YYYY`) into standard regional date format using *Change Type with Locale (`English - United States`)*.
3. **Scale & Currency Normalization:**
   - Divided `averageRating` and `metascore` by `10` to restore proper decimal scaling.
   - Divided `budget` and `grossWorldwide` by `10` to correct import decimal shifts.
   - Standardized non-USD production budgets (such as Japanese Yen, Indian Rupee, and Italian Lira entries) into equivalent USD values to prevent financial distortion.
4. **Text Parsing:** Cleaned bracket/quote artifacts (`[`, `]`, `'`) and extracted `primary_genre` and `primary_studio` using *Split Column by Delimiter*.

---

## 📐 Data Modeling & DAX Measures
Created a Calculated Column and core DAX Measures to power dynamic KPI cards and charts:

- **Calculated Column:**
  ```dax
  Estimated Profit = 'imdb_top_250_movies1'[grossWorldwide] - 'imdb_top_250_movies1'[budget]
  ```
- **Key Measures:**
  ```dax
  Total Gross = SUM('imdb_top_250_movies1'[grossWorldwide])

  Total Profit = SUM('imdb_top_250_movies1'[Estimated Profit])

  ROI % = DIVIDE([Total Profit], SUM('imdb_top_250_movies1'[budget]), 0)

  Longest Movie = 
  VAR MaxRuntime = MAX('imdb_top_250_movies1'[runtimeMinutes])
  VAR MovieTitle = 
      CALCULATE(
          SELECTEDVALUE('imdb_top_250_movies1'[primaryTitle]),
          'imdb_top_250_movies1'[runtimeMinutes] = MaxRuntime
      )
  RETURN
  MovieTitle & " (" & MaxRuntime & " min)"
  ```

---

## 💡 Key Insights (1921 – 2025)
- **Overall Financial Performance:** Across the analyzed titles, total worldwide box office gross reached **~$40 Billion** with an estimated profit of **~$34 Billion** and an aggregate **ROI of 553.63%**.
- **Top Box Office & Profit Leaders:** *Avengers: Endgame* leads both Worldwide Gross (**$2.9bn**) and Estimated Profit (**$2.6bn**), followed closely by *Avengers: Infinity War* and *Spider-Man: No Way Home*.
- **Most Profitable Genres:** **Action** (**$15bn** profit) and **Adventure** (**$13bn** profit) dominate overall financial returns compared to Drama, Biography, and Crime.
- **Content Rating Impact:** **PG-13** films generate the highest total gross and profit volume, significantly outperforming **R** and **PG** rated titles in box office scale.
- **Longest Runtime:** *Gone with the Wind* holds the longest runtime in the dataset at **238 minutes**.

---

## 🛠️ Tools Used
- **Microsoft Power BI Desktop** (Data Modeling, DAX, Dashboard Design)
- **Power Query (M)** (ETL & Data Cleaning)
