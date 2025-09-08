# Netflix Data Analysis: Cleaning, EDA & Visualization

## Project Overview
This project analyzes Netflix content (Movies & TV Shows) from 1925 to 2021. The main goal is to **explore trends, visualize insights, and understand the content distribution** on Netflix over time. The analysis includes data cleaning, exploratory data analysis (EDA), and visualization of key patterns.

## Tools & Technologies
- **Python** (Pandas, NumPy, Matplotlib, Seaborn, WordCloud)
- **Data Analysis Techniques:** Data Cleaning, EDA, Visualization
- **Folder Organization:** Plots are saved in the `plots/` folder

## Dataset
- **Source:** Cleaned Netflix dataset
- **Columns Include:**
  - `show_id`, `type`, `title`, `director`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`
- **Size:** 8,790 entries
- **Time Range:** 1925–2021

## Steps Performed
1. **Data Cleaning**
   - Removed duplicates
   - Handled missing values (`director` and `country`)
   - Converted `date_added` to datetime
   - Added `year_added`, `month_added`, and `day_added` columns

2. **Exploratory Data Analysis (EDA)**
   - Content Type Distribution: Movies vs TV Shows
   - Top 10 Genres
   - Content Added Over Years
   - Top 15 Directors
   - Ratings Distribution
   - Word Cloud of Movie Titles
   - Monthly Releases: Movies vs TV Shows
   - Top 10 Countries by content
   - Top 5 Genre Trends Over Years

3. **Insights & Observations**
   - Netflix has more movies than TV shows.
   - Popular genres include Dramas, Comedies, and International Movies.
   - Content additions peaked between 2018–2021.
   - Certain directors dominate Netflix content contributions.
   - Ratings are mostly TV-MA and TV-14, skewed toward mature audiences.
   - Monthly releases are highest in Q4 (Oct–Dec).
   - Top countries producing content include the US, India, and the UK.
   - Drama, Comedy, and International genres have consistently trended over years.

4. **Future Enhancements**
   - Feature Engineering: Count genres per title, extract movie duration in minutes.
   - Machine Learning: Build recommendation systems or predict content trends.
   - Advanced Visualization: Create interactive dashboards for deeper analysis.

## Folder Structure
Netflix-Data-Analysis/
│
├── data/
│ └── netflix1.csv
├── plots/
│ ├── content_type_distribution.png
│ ├── top_genres.png
│ ├── content_added_over_years.png
│ ├── top_directors.png
│ ├── rating_distribution.png
│ ├── movie_titles_wordcloud.png
│ ├── monthly_releases_movies_vs_shows.png
│ ├── top_countries.png
│ └── top_genre_trends.png
├── Netflix_Analysis.ipynb
└── README.md

## Conclusion
This project demonstrates **end-to-end data analysis** of Netflix content using Python. It includes data cleaning, visualization, and deriving insights about trends, genres, directors, and release patterns. The analysis sets the foundation for more advanced applications such as **recommendation systems** or **predictive modeling**.

