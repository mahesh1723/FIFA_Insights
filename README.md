# ⚽ FIFA 19 Player Data Analysis and Tableau Dashboard

## 📌 Project Overview

This project leverages the FIFA 19 player dataset to explore and visualize various aspects of footballers' performance, potential, market value, physical traits, and skills using **Tableau**. The goal is to create an **interactive dashboard** that simulates how analysts, scouts, and team managers can assess and compare players based on real-world attributes.

---

## 🎯 Objective

To build an insightful and interactive Tableau dashboard that answers key questions about:
- Player performance by nationality, age, and position
- Relationships between market value, wage, and rating
- Skill distributions by playing position
- Player growth potential and physical characteristics

---

## 📁 Dataset Description

The dataset used is `FIFA_Processed_Data.xlsx`, containing detailed player attributes:

| Column Name          | Description |
|----------------------|-------------|
| Name, Age, Nationality | Basic personal info |
| Overall, Potential   | Player performance ratings |
| Value, Wage          | Market metrics |
| Position, Club       | Player's primary role and club |
| Skills               | Ball Control, Long Passing, Crossing, Shooting, etc. |
| Physical Attributes  | Height, Weight, Body Type |
| Reputation / Weak Foot | Subjective ratings |
| Contract Info        | Year joined, contract expiry |

---

## 🔧 Tools & Technologies

- **Tableau Desktop**: Data visualization and dashboard development
- **Microsoft Excel**: Data preprocessing, cleaning
- **Calculated Fields**: To convert wages/values from strings to numerical
- **Filters & Parameters**: For dynamic, interactive dashboards

---

## 🛠️ What I Did

- **Cleaned and transformed** data to make attributes (e.g., Value, Wage) usable in Tableau using calculated fields.
- Built **multiple charts** to address business questions using bar charts, scatter plots, box plots, heatmaps, and treemaps.
- Integrated **interactive filters** for Position, Age, Nationality, and Club to allow real-time exploration.

---

## 📊 Key Dashboards & Visuals

### 1. 🎯 **Player Performance Analysis**
- **Question:** How do overall ratings vary by nationality, age, and position?
- **Visualization:** Heatmap/Bar chart with average rating by nationality and position
- **Insight:** Helps identify countries and roles with the most skilled players

### 2. 💰 **Market Value vs Wage**
- **Question:** Are high-value players also paid more? How does age affect this?
- **Visualization:** Scatter plot with value vs wage, color-coded by rating or age
- **Insight:** Reveals clusters of highly paid players and outliers

### 3. 🧠 **Skill Analysis by Position**
- **Question:** Which positions have higher skill levels (e.g., Ball Control, Long Shots)?
- **Visualization:** Box plot / Bar chart comparing skill ratings by position
- **Insight:** Shows specialized skill sets required for different roles

### 4. 🚀 **Potential vs Overall**
- **Question:** Which players have the highest growth potential?
- **Visualization:** Scatter plot of Potential vs Overall, colored by age or club
- **Insight:** Identifies high-potential young talents

### Additional Dashboards:
- **Age Distribution by Body Type and Work Rate**
- **Reputation vs Weak Foot Ability**
- **Contract Duration by Club vs Player Potential**
- **Height/Weight Distribution by Position**
- **Top Market Value Players by Age and Rating**
- **Top Performing Clubs by Overall Rating and Age**

---

## 🧠 Insights Gained

- Certain nationalities dominate high overall ratings (e.g., Spain, Brazil).
- High market value is often, but not always, correlated with high wages.
- Strikers typically score higher in finishing and shooting; midfielders in passing.
- Younger players tend to have higher potential but lower current overall ratings.

---

## 📂 Folder Structure

