# 📊 Zomato Data Vision

![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql) ![Python](https://img.shields.io/badge/Python-Data%20Analysis-blue?logo=python) ![Tableau](https://img.shields.io/badge/Visualization-Tableau-orange?logo=tableau) ![Status](https://img.shields.io/badge/Project-Major%20Project-success)

---

## 🚀 Introduction

**Zomato Data Vision** is an end-to-end **data analytics case study** focused on analyzing Zomato restaurant, food, menu, order, and customer data.

The project demonstrates how raw datasets can be transformed into meaningful business insights using **PostgreSQL, Python, and data visualization techniques**.

### 🎯 Project Highlights

* 📂 Analyzed large-scale Zomato restaurant and order data
* 🍽️ Worked with multiple relational datasets covering restaurants, menus, orders, users, and food items
* 🗄️ Designed and implemented a relational database using **PostgreSQL**
* 🧹 Performed data cleaning, validation, transformation, and exploratory analysis
* 📊 Created multiple visualizations to identify ordering, cuisine, pricing, and restaurant trends
* 💡 Generated actionable insights related to customers, restaurants, cuisines, pricing, and order behavior

---

## 📂 Dataset

The project uses a Zomato restaurant and food-order dataset containing information related to restaurants, food items, menus, orders, and customers.

### Major Data Components

* **Food** → Food item ID, name, and Veg/Non-Veg classification
* **Menu** → Food pricing, cuisine information, and restaurant mapping
* **Orders** → Order details, timestamps, users, restaurants, and food items
* **Restaurant** → Restaurant location, ratings, cost, and cuisine information
* **Users** → Customer demographics and behavioral information

### 🔧 Data Preparation

The dataset was prepared before analysis through multiple data-cleaning and transformation steps:

* ✔ Handled missing and inconsistent values
* ✔ Removed duplicate records
* ✔ Standardized data types
* ✔ Validated relationships between datasets
* ✔ Checked referential integrity
* ✔ Prepared datasets for SQL analysis and visualization

---

## 📂 Folder Structure

```text
Zomato-Data-Vision/
│
├── Dataset/                    # Raw datasets
├── Images/                     # ERD and analysis visualizations
├── SQL/                        # SQL scripts and queries
├── Solutions/                  # Query solutions and analysis outputs
├── Requirements.txt            # Project dependencies
├── README.md                   # Project documentation
└── Licence                     # License information
```

---

## 🗄️ Database Schema & ERD

The project uses **PostgreSQL** to organize the datasets into a relational database structure with appropriate primary keys, relationships, and constraints.

<p align="center">
  <img src="Images/database_schema_erd.png" alt="Zomato Database ERD" width="80%">
</p>

---

## 🔎 Workflow

The following workflow was followed to perform the complete analysis:

### 1. SQL Table Formation

The database schema was designed according to the structure of the source datasets. Appropriate data types, primary keys, and relationships were defined.

### 2. Data Upload

The raw CSV datasets were imported into the respective PostgreSQL tables.

### 3. Data Cleaning

Missing values, duplicates, inconsistent data types, and invalid records were identified and handled before performing the analysis.

### 4. Relationship Formation

Relationships between the datasets were established using appropriate keys and constraints to maintain data integrity.

### 5. SQL Analysis

SQL queries were developed to analyze:

* Restaurant performance
* Order trends
* Cuisine popularity
* Food-item performance
* Customer behavior
* Pricing patterns
* Order frequency

### 6. Data Visualization

The analyzed results were converted into visualizations using Python and visualization tools to make the findings easier to understand.

---

## 💡 Key Questions Solved

The analysis focuses on answering important business questions such as:

* Which restaurants receive the highest number of orders?
* Which food items are most frequently ordered?
* Which cuisines are most popular?
* What are the major price groups?
* What is the Veg vs Non-Veg distribution?
* Which restaurants and food items perform best?
* How does order volume change over time?
* Which days and months have higher order activity?
* Which restaurants have a wider variety of food items?
* What patterns can be identified from restaurant and order data?

---

## 📊 Data Visualizations

The project contains multiple visualizations created during the exploratory data analysis.

### 📈 Analysis Plots

<p align="center">
  <img src="Images/analysis_plot_01.png" alt="Analysis Plot 01" width="49%">
  <img src="Images/analysis_plot_02.png" alt="Analysis Plot 02" width="49%">
</p>

<p align="center">
  <img src="Images/analysis_plot_03.png" alt="Analysis Plot 03" width="49%">
  <img src="Images/analysis_plot_04.png" alt="Analysis Plot 04" width="49%">
</p>

<p align="center">
  <img src="Images/analysis_plot_05.png" alt="Analysis Plot 05" width="49%">
  <img src="Images/analysis_plot_06.png" alt="Analysis Plot 06" width="49%">
</p>

<p align="center">
  <img src="Images/analysis_plot_07.png" alt="Analysis Plot 07" width="49%">
  <img src="Images/analysis_plot_08.png" alt="Analysis Plot 08" width="49%">
</p>

<p align="center">
  <img src="Images/analysis_plot_09.png" alt="Analysis Plot 09" width="49%">
  <img src="Images/analysis_plot_10.png" alt="Analysis Plot 10" width="49%">
</p>

<p align="center">
  <img src="Images/analysis_plot_11.png" alt="Analysis Plot 11" width="49%">
  <img src="Images/analysis_plot_12.png" alt="Analysis Plot 12" width="49%">
</p>

<p align="center">
  <img src="Images/analysis_plot_13.png" alt="Analysis Plot 13" width="49%">
  <img src="Images/analysis_plot_14.png" alt="Analysis Plot 14" width="49%">
</p>

---

## 🥗 Veg vs Non-Veg Analysis

The dataset was also analyzed to understand the distribution of vegetarian and non-vegetarian food items.

<p align="center">
  <img src="Images/veg_vs_non_veg.png" alt="Veg vs Non-Veg Distribution" width="35%">
</p>

---

## 🍽️ Cuisine Distribution

Cuisine-level analysis was performed to identify the distribution and popularity of different cuisines within the dataset.

<p align="center">
  <img src="Images/distribution_of _cuisine.png" alt="Cuisine Distribution" width="45%">
</p>

---

## 💰 Price Group Analysis

Food items were grouped according to their price ranges to understand pricing patterns within the dataset.

<p align="center">
  <img src="Images/price_groups.png" alt="Price Groups" width="40%">
  <img src="Images/price-groups_bar.png" alt="Price Groups Bar Chart" width="40%">
</p>

---

## 🏆 Top Food & Restaurant Analysis

The analysis also identifies the most frequently occurring food items and restaurants based on order activity.

### Top 20 Food Items

<p align="center">
  <img src="Images/top_20_f_id.png" alt="Top 20 Food Items" width="60%">
</p>

### Top 20 Restaurants

<p align="center">
  <img src="Images/top_20_r_id.png" alt="Top 20 Restaurants" width="60%">
</p>

### Top Order Dates

<p align="center">
  <img src="Images/top_20_order_date.png" alt="Top 20 Order Dates" width="60%">
</p>

---

## 📅 Order Trend Analysis

Order activity was analyzed across different time periods to identify changes in demand.

### Order Count by Year & Month

<p align="center">
  <img src="Images/order_count_y_and_m.png" alt="Order Count by Year and Month" width="65%">
</p>

### Order Count by Day

<p align="center">
  <img src="Images/order_count_day.png" alt="Order Count by Day" width="65%">
</p>

---

## 🔑 Key Insights

The analysis helped identify several important patterns in the Zomato dataset:

* 📊 Order activity varies significantly across different dates and time periods.
* 🍽️ Certain cuisines and food categories have considerably higher demand.
* 🏆 A relatively small group of restaurants and food items contributes significantly to overall order activity.
* 💰 Price groups reveal different levels of customer demand across food categories.
* 🥗 Veg and Non-Veg food items show distinct distribution patterns.
* 📅 Order-date analysis helps identify periods with higher customer activity.
* 🏪 Restaurant-level analysis can be used to compare performance and popularity.

---

## 🛠️ Tech Stack

| Technology      | Purpose                                                 |
| --------------- | ------------------------------------------------------- |
| **PostgreSQL**  | Database design, data storage, and SQL analysis         |
| **Python**      | Data cleaning, transformation, and exploratory analysis |
| **Pandas**      | Data manipulation and analysis                          |
| **Matplotlib**  | Data visualization                                      |
| **Seaborn**     | Statistical visualization                               |
| **SQL**         | Data querying and business analysis                     |
| **Excel / CSV** | Dataset inspection and preprocessing                    |

---

## 🌍 Practical Applications

The analysis can support different business use cases in the food-tech and restaurant industry.

### 📍 Restaurant Strategy

Identify high-performing restaurants and understand restaurant-level demand.

### 🍽️ Menu Optimization

Analyze popular food items, cuisines, and price groups to improve menu decisions.

### 👥 Customer Analysis

Study customer ordering behavior and identify purchasing patterns.

### 📈 Demand Analysis

Analyze historical order trends to understand periods of higher and lower demand.

### 💰 Pricing Strategy

Use price-group analysis to understand the relationship between food pricing and demand.

---

## 📌 Project Outcomes

Through this project, the complete analytics workflow was implemented:

**Raw Data → Data Cleaning → PostgreSQL → SQL Analysis → Exploratory Data Analysis → Visualization → Business Insights**

The project demonstrates practical experience in **relational database management, SQL querying, Python-based data analysis, exploratory data analysis, and business-oriented visualization**.

---

## 📬 Author

👨‍💻 **Shashank Shekhar**

📧 **Email:** [theshashannkk@gmail.com](mailto:theshashannkk@gmail.com)

🔗 **LinkedIn:** [linkedin.com/in/theshashannkk](https://www.linkedin.com/in/theshashannkk)

🌐 **GitHub:** [github.com/theshashannkk](https://github.com/theshashannkk)

---

⭐ If you find this project useful, consider giving the repository a star!
