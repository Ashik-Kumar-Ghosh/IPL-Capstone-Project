# 🏏 IPL 2022 Capstone Project

## 📌 Overview
The **Indian Premier League (IPL)** is a professional T20 cricket league in India featuring franchises representing cities.  
This project analyzes **IPL 2022 match-level data** to derive meaningful insights into match outcomes, player performances, and team dynamics.  

The goal is to explore trends such as:
- Team success factors  
- Toss decisions and their impact  
- Player performance highlights  
- Venue-based analysis  

---

## 📂 Dataset Information
The dataset (`IPL.csv`) contains match-level details from IPL 2022.  

### Key Columns:
| Column Name            | Type     | Description |
|-------------------------|----------|-------------|
| date                   | string   | Match date |
| venue                  | string   | Stadium/venue |
| stage                  | string   | Stage of tournament (league, playoffs, final) |
| team1, team2           | string   | Competing teams |
| toss_winner            | string   | Team winning the toss |
| toss_decision          | string   | Bat or field decision |
| first_ings_score       | integer  | Runs scored in 1st innings |
| second_ings_score      | integer  | Runs scored in 2nd innings |
| match_winner           | string   | Winning team |
| won_by                 | string   | Mode of victory (Runs/Wickets) |
| margin                 | integer  | Victory margin |
| player_of_the_match    | string   | Awarded player |
| top_scorer             | string   | Highest run scorer |
| highscore              | integer  | Runs scored by top scorer |
| best_bowling           | string   | Best bowler |
| best_bowling_figure    | string   | Bowling figures (wickets–runs) |

---

## ⚙️ Libraries Used
- **numpy** – numerical operations  
- **pandas** – data manipulation  
- **seaborn** – statistical data visualization  
- **matplotlib** – plotting graphs  

---

## 📊 Analysis Performed

### 🔹 Basic Information
- Checked dataset dimensions and null values  
- Explored match-level statistics  

### 🔹 Team Insights
- **Most matches won** → Bar chart of team victories  
- **Toss decision trends** → Countplot of bat/field choices  
- **Toss winner vs match winner** → Percentage of matches where toss winner also won  
- **Victory type** → Runs vs wickets  

### 🔹 Player Insights
- **Top 10 Player of the Match awardees**  
- **Top scorers** → Aggregated runs by players  
- **Best bowling figures** → Extracted wickets and ranked bowlers  

### 🔹 Venue Insights
- Most matches played at each venue  

---

## 🔍 Custom Questions & Insights
- **Highest margin win (by runs)**  
- **Highest individual score in IPL 2022**  
- **Best bowling figures in IPL 2022**  

---

## 📈 Visualizations
- Bar plots for team wins, toss decisions, venues  
- Horizontal bar charts for top scorers and bowlers  
- Countplots for victory type  

---

## 🚀 Outcomes
- Identified the most successful teams and players in IPL 2022  
- Analyzed toss decisions and their correlation with match outcomes  
- Highlighted key venues hosting maximum matches  
- Extracted record-breaking performances (highest score, best bowling figures, biggest win margin)  

---

## 📌 How to Run
1. Clone the repository  
2. Install required libraries:  
   ```bash
   pip install numpy pandas seaborn matplotlib

## 👨‍💻 Author
Ashik Kumar Ghosh
- Data Analyst Enthusiast
