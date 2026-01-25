
# 🎬  **Netflix Dataset Analysis – Python Mini Project**

This project performs  **data cleaning, exploration, and visualization**  on a Netflix-style dataset using  **Pandas, Matplotlib, and Seaborn**.  
The goal is to understand trends in Movies/TV Shows, country-wise distribution, release years, and other patterns.

----------

## 📁  **Project Workflow**

### **1. Load Dataset**

The script loads the dataset:

`df = pd.read_csv('netflix.csv')` 

The dataset must contain at least these columns:

-   `show_id`
    
-   `type`
    
-   `title`
    
-   `director`
    
-   `country`
    
-   `release_year`
    

----------

# 🧼  **2. Data Cleaning Steps**

### ✔ Replace Missing Director Names

`df['director'].fillna('Not Available', inplace=True)` 

### ✔ Remove Entries with Missing Title

`df.dropna(subset=['title'], inplace=True)` 

### ✔ Remove Duplicate Entries

`df.drop_duplicates(inplace=True)` 

### ✔ Inspect Data

-   First 5 rows
    
-   Dataset summary
    
-   Null values count
    

`df.head()
df.info()
df.isnull().sum()` 

----------

# 🎯  **3. Analysis Performed**

### **📌 Movies Released in 2024**

Extract all titles released in the year 2024:

`movies_in_2024 = df[df['release_year'] == 2024]` 

### **📌 Top 10 Countries (Most Titles Produced)**

`top_countries = df['country'].value_counts().head(10)` 

----------

# 📊  **4. Visualizations**

### **1️⃣ Movies vs TV Shows Count**

A countplot comparing the frequency of Movies vs TV Shows:

`sns.countplot(data=df, x='type', palette='pastel')` 

----------

### **2️⃣ Distribution of Release Years**

A histogram showing how titles are spread across years:

`sns.histplot(df['release_year'], bins=30, kde=True)` 

----------

### **3️⃣ Boxplot of Release Years by Type**

Shows whether Movies or TV Shows tend to be older or newer:

`sns.boxplot(data=df, x='type', y='release_year')` 

----------

### **4️⃣ Top 5 Countries – Bar Plot**

Based on number of titles produced:

`top_countries.plot(kind='bar', color='coral')` 

----------

### **5️⃣ Number of Releases Over Time (Line Plot)**

Shows trends in Netflix releases each year:

`releases_per_year = df.groupby('release_year').size()
releases_per_year.plot(kind='line')` 

----------

# 🔧  **Libraries Used**

`pandas
numpy
matplotlib
seaborn
faker (for dataset generation)` 

----------

# 🚀  **How to Run the Project**

### **1. Install Requirements**

`pip install pandas numpy matplotlib seaborn faker` 

### **2. Place  `netflix.csv`  in the same folder**

### **3. Run the Script**

`python analysis.py` 

All plots will automatically display.

----------

# 📌  **Conclusion**

This project provides a complete data-analysis workflow:

-   Data loading
    
-   Cleaning
    
-   Exploration
    
-   Insight generation
    
-   Visual storytelling using graphs
    

It can be extended with additional features like:

-   Genre-wise analysis
    
-   Trend prediction
    
-   Interactive dashboards
