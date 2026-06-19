# Airbnb Listings Analysis

## Overview

The **Airbnb Listings Analysis** project is a comprehensive data analytics study aimed at uncovering insights from Airbnb property listings. The project utilizes data cleaning, exploratory data analysis (EDA), statistical analysis, and data visualization techniques to understand pricing trends, listing availability, host performance, customer preferences, and neighborhood characteristics.

The goal is to provide actionable business insights that can help hosts optimize their listings and enable stakeholders to make informed decisions based on data.

---

## Problem Statement

The Airbnb marketplace contains thousands of listings with varying prices, room types, locations, availability, and host characteristics. Understanding the factors that influence listing performance and pricing can help hosts maximize occupancy and revenue while improving customer satisfaction.

---

## Objectives

* Analyze Airbnb listing data to identify pricing patterns.
* Understand the relationship between location and listing performance.
* Evaluate host activity and performance metrics.
* Examine room type distribution and popularity.
* Analyze availability and occupancy trends.
* Generate business recommendations based on data-driven insights.

---

## Dataset Description

The dataset contains information related to Airbnb listings, including:

| Feature           | Description             |
| ----------------- | ----------------------- |
| id                | Unique Listing ID       |
| name              | Listing Name            |
| host_id           | Host Identifier         |
| host_name         | Host Name               |
| neighbourhood     | Location of Property    |
| room_type         | Type of Accommodation   |
| price             | Listing Price           |
| minimum_nights    | Minimum Nights Required |
| number_of_reviews | Total Reviews           |
| reviews_per_month | Average Monthly Reviews |
| availability_365  | Days Available per Year |
| latitude          | Geographic Latitude     |
| longitude         | Geographic Longitude    |

---

## Technology Stack

| Technology         | Purpose                   |
| ------------------ | ------------------------- |
| Python             | Data Analysis             |
| Pandas             | Data Manipulation         |
| NumPy              | Numerical Computation     |
| Matplotlib         | Data Visualization        |
| Seaborn            | Statistical Visualization |
| Jupyter Notebook   | Development Environment   |
| SQL                | Data Querying             |
| Power BI / Tableau | Dashboard Creation        |

---

## Project Architecture

```text
                 ┌─────────────────────┐
                 │ Airbnb Raw Dataset  │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Data Cleaning       │
                 │ Missing Values      │
                 │ Duplicate Removal   │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Data Transformation │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Exploratory Data    │
                 │ Analysis (EDA)      │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Visualization       │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Business Insights   │
                 └─────────────────────┘
```

---

## Data Cleaning Process

The following preprocessing steps were performed:

### Handling Missing Values

* Identified null values
* Imputed missing values where appropriate
* Removed records with excessive missing information

### Duplicate Removal

* Detected duplicate entries
* Removed redundant records

### Data Type Conversion

* Converted numerical columns into appropriate formats
* Standardized categorical variables

### Outlier Detection

* Analyzed extreme price values
* Removed unrealistic listing prices

---

## Exploratory Data Analysis (EDA)

### Pricing Analysis

* Distribution of listing prices
* Average price by neighborhood
* Average price by room type

### Room Type Analysis

* Entire Home/Apartment
* Private Room
* Shared Room
* Hotel Room

### Neighborhood Analysis

* Most popular neighborhoods
* Highest revenue-generating locations
* Listing density by area

### Host Analysis

* Top hosts by number of listings
* Host activity levels
* Host performance evaluation

### Availability Analysis

* Availability throughout the year
* Occupancy indicators
* Seasonal patterns

### Review Analysis

* Listings with highest reviews
* Review frequency trends
* Customer engagement patterns

---

## Key Performance Indicators (KPIs)

### Listing KPIs

* Total Listings
* Average Listing Price
* Median Listing Price
* Maximum Listing Price
* Minimum Listing Price

### Host KPIs

* Total Hosts
* Average Listings per Host
* Top Performing Hosts

### Customer KPIs

* Total Reviews
* Average Reviews per Listing
* Reviews per Month

### Availability KPIs

* Average Availability (365 Days)
* Occupancy Rate Estimate
* Availability Distribution

---

## Visualizations

The following visualizations were created:

### Univariate Analysis

* Price Distribution Histogram
* Room Type Distribution
* Availability Distribution

### Bivariate Analysis

* Price vs Room Type
* Price vs Neighborhood
* Reviews vs Price

### Multivariate Analysis

* Correlation Heatmap
* Pairwise Feature Relationships
* Geographical Listing Analysis

### Geographic Visualization

* Listings by Location
* Price Distribution on Map
* Neighborhood Clusters

---

## Key Findings

### Pricing Insights

* Entire homes/apartments generally have higher prices compared to private and shared rooms.
* Premium neighborhoods exhibit significantly higher average listing prices.
* Price distribution is highly right-skewed, indicating the presence of luxury listings.

### Host Insights

* A small percentage of hosts manage a large number of listings.
* Professional hosts contribute significantly to total inventory.

### Availability Insights

* Highly available properties may indicate lower occupancy rates.
* Limited availability often suggests higher demand.

### Customer Insights

* Listings with more reviews tend to attract greater customer trust.
* Customer engagement varies significantly across neighborhoods.

---

## Business Recommendations

### For Hosts

* Optimize pricing based on neighborhood demand.
* Improve listing quality to increase reviews and ratings.
* Maintain competitive pricing strategies.
* Enhance amenities to justify premium pricing.

### For Airbnb

* Recommend dynamic pricing models for hosts.
* Promote high-performing listings.
* Improve visibility of quality listings.
* Encourage customer reviews through engagement programs.

### For Future Hosts

* Invest in high-demand neighborhoods.
* Focus on customer experience and service quality.
* Monitor market competition regularly.

---

## Project Workflow

```text
Data Collection
       ↓
Data Cleaning
       ↓
Data Transformation
       ↓
Exploratory Data Analysis
       ↓
Visualization
       ↓
Business Insights
       ↓
Dashboard & Reporting
```

---

## Results

The analysis successfully identified:

* Key drivers of Airbnb pricing.
* High-performing neighborhoods.
* Important host-related trends.
* Customer behavior patterns.
* Availability and occupancy insights.

The findings can support strategic decision-making for hosts, investors, and platform managers.

---

## Future Enhancements

* Predictive Price Modeling using Machine Learning
* Occupancy Forecasting
* Customer Sentiment Analysis
* Dynamic Pricing Recommendation System
* Interactive Dashboard Development
* Real-Time Market Monitoring

---

## Learning Outcomes

Through this project, the following skills were developed:

* Data Cleaning and Preprocessing
* Exploratory Data Analysis (EDA)
* Statistical Analysis
* Data Visualization
* Business Intelligence
* Insight Generation
* Dashboard Design

Author

Prateeksha Naik
B.E. Computer Science and Engineering (Data Science)
Sai Vidya Institute of Technology


