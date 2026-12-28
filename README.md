# SpaceX Falcon 9 First Stage Landing Prediction

Final Capstone Project for the **IBM Data Science Professional Certificate** (Coursera).

## Project Overview
This project investigates whether SpaceX can successfully land and reuse the first stage of the Falcon 9 rocket, a key factor in reducing launch costs compared to traditional aerospace providers.

## Methodology & Repository Contents
- **Data Collection (SpaceX REST API):** Retrieving historical launch records from the SpaceX v4 API.
- **Data Collection (Web Scraping):** Extracting Falcon 9 launch data from Wikipedia tables using BeautifulSoup.
- **Data Wrangling:** Handling missing values, filtering launch types, and creating binary landing outcome labels.
- **EDA with Data Visualization:** Exploring relationships between flight number, payload mass, orbit type, launch site, and success rates.
- **EDA with SQL:** Querying launch sites, NASA payload totals, booster versions, and historical landing outcomes.
- **Interactive Visual Analytics (Folium):** Mapping launch site locations, launch outcomes, and distances to nearby coastlines, railways, highways, and cities.
- **Interactive Dashboard (Plotly Dash):** Visualizing launch success counts and payload-versus-outcome scatter plots filtered by site and payload range.
- **Predictive Analysis (Classification):** Training, tuning (GridSearchCV), and comparing Logistic Regression, SVM, Decision Tree, and KNN models.

## Tools & Libraries
Python, Pandas, NumPy, Requests, BeautifulSoup, Matplotlib, Seaborn, SQL / SQLite, Folium, Plotly Dash, Scikit-learn.
