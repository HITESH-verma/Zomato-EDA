# Zomato EDA+Dashboard

1️⃣ Data Collection
	•	Download the Zomato dataset (CSV/Excel) from Kaggle or other sources.
	•	Ensure it contains attributes like Restaurant Name, City, Cuisines, Cost for two, Rating, Votes, Online delivery, etc.

⸻

2️⃣ Data Cleaning & Preprocessing (Python)
	•	Import Libraries: pandas, numpy, matplotlib, seaborn.
	•	Load Dataset: pd.read_csv() or pd.read_excel().
	•	Handle missing values (NaN), duplicates, and irrelevant columns.
	•	Standardize text cases and fix inconsistent naming for cuisines & cities.
	•	Convert data types (e.g., Cost for two to numeric).

⸻

3️⃣ Exploratory Data Analysis (EDA)
	•	Univariate Analysis: Value counts of cuisines, cities, online delivery.
	•	Bivariate Analysis: Relationship between Cost for two & Rating.
	•	Multivariate Analysis: Impact of location, cost, and votes on ratings.
	•	Identify top-rated cuisines and most popular cities.
	•	Visualize with Matplotlib & Seaborn: bar charts, histograms, heatmaps, scatter plots.

⸻

4️⃣ Insights Extraction
	•	Find the top cuisines with highest ratings.
	•	Identify cities with highest restaurant density.
	•	Analyze cost distribution patterns by city.
	•	Check correlation between votes and ratings.

⸻

6️⃣ Power BI Dashboard Development
	•	Import Data: Load Zomato_Cleaned.csv into Power BI.
	•	Create visualizations:
	•	Bar charts → Cuisine popularity, City-wise restaurant count.
	•	Pie charts → Online delivery availability.
	•	Map visual → Geo-plot of restaurants by city.
	•	Card visuals → KPIs (Average rating, Avg cost for two).
	•	Add Slicers for city, cuisine, and rating filters.
	•	Apply conditional formatting for ratings (color scale).

⸻

7️⃣ Dashboard Publishing & Sharing
	•	Publish dashboard to Power BI Service.
	•	Share link with stakeholders or embed it into a website.
