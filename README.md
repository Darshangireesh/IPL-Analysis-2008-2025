# IPL-Analysis-2008-2025
IPL Data Analysis (2008 - 2025 ) Dashboard using Power BI
# 🏏 IPL Analysis Dashboard (2008 - 2025)

![IPL Logo](images/ipl_logo.png)

A comprehensive **Indian Premier League (IPL) Data Analysis Dashboard** built using **Power BI**, covering all seasons from 2008 to 2025.

---

## 📊 Dashboard Overview

This dashboard provides deep insights into IPL statistics including:

- 🏆 Season Champions & Runner Up
- 🟠 Orange Cap (Top Run Scorer)
- 🟣 Purple Cap (Top Wicket Taker)
- 4️⃣ Top Fours Hitter
- 6️⃣ Top Sixes Hitter
- 📋 Points Table with Net Run Rate
- 📈 Team Performance Statistics

---

## 🖼️ Dashboard Preview

![Dashboard Preview](images/dashboard_preview.png)

---

## 📁 Project Structure
```
IPL-Analysis-2008-2025/
│
├── 📂 Data/
│   ├── ipl_matches_data.csv        # Match level data
│   ├── ball_by_ball_data.csv       # Ball by ball data
│   ├── players-data-updated.csv    # Players info & images
│   └── teams_data.csv              # Teams info & images
│
├── 📂 Images/
│   ├── ipl_logo.png
│   └── dashboard_preview.png
│
├── IPL_Analysis_Dashboard.pbix     # Main Power BI file
└── README.md
```

---

## 📌 Features

### 🏆 Season Summary
- Champion Team & Runner Up per season
- Season slicer to filter all visuals dynamically

### 🟠 Orange Cap Stats
- Top run scorer per season
- Player image, team name, total runs

### 🟣 Purple Cap Stats
- Top wicket taker per season
- Player image, team name, total wickets

### 4️⃣ Top Fours
- Player with most fours in a season
- Player image, team name, fours count

### 6️⃣ Top Sixes
- Player with most sixes in a season
- Player image, team name, sixes count

### 📋 Points Table
| Column | Description |
|--------|-------------|
| Team | Team name with logo |
| Matches Played | Total matches played |
| Matches Won | Total matches won |
| Matches Lost | Total matches lost |
| Tied | Tied matches |
| No Result | Abandoned matches |
| Points | Total points earned |
| NRR | Net Run Rate |

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|------|-------|
| **Power BI Desktop** | Dashboard development |
| **DAX** | Data Analysis Expressions for measures |
| **Power Query** | Data transformation |
| **CSV Files** | Raw data source |

---

## 📐 DAX Measures Used

- Orange Cap Player Name, Image, Team
- Purple Cap Player Name, Image, Team
- Top Fours Player Name, Image, Team, Count
- Top Sixes Player Name, Image, Team, Count
- Matches Played, Won, Lost
- Tied Played, No Result Matches
- Total Points
- Net Run Rate (NRR)
- Team Rank

---

## 📊 Data Sources

| File | Rows | Description |
|------|------|-------------|
| `ipl_matches_data.csv` | 1,095+ | Match results, winners, venues |
| `ball_by_ball_data.csv` | 250,000+ | Every ball bowled in IPL history |
| `players-data-updated.csv` | 500+ | Player details and image URLs |
| `teams_data.csv` | 15+ | Team details and image URLs |

---

## ⚙️ How to Use

1. **Clone the repository**
```bash
git clone https://github.com/YourUsername/IPL-Analysis-2008-2025.git
```

2. **Open Power BI Desktop**
   - Download from [powerbi.microsoft.com](https://powerbi.microsoft.com)

3. **Open the .pbix file**
   - File → Open → `IPL_Analysis_Dashboard.pbix`

4. **Refresh Data**
   - Home → Refresh
   - Update file paths in Power Query if needed

5. **Use the Season Slicer**
   - Select any season from 2008 to 2025
   - All visuals update automatically

---

## 🔗 Data Relationships
```
ipl_matches_data
    ├── match_id → ball_by_ball_data[match_id]
    ├── team1   → teams_data[team_name]
    ├── team2   → teams_data[team_name]
    └── winner  → teams_data[team_name]

ball_by_ball_data
    ├── batter  → players-data-updated[player_name]
    └── bowler  → players-data-updated[player_name]
```

---

## 📈 Points System

| Result | Points |
|--------|--------|
| Win | 2 |
| Tied | 1 |
| No Result | 1 |
| Loss | 0 |

---

## 🏏 IPL Seasons Covered

| Year | Champion |
|------|----------|
| 2008 | Rajasthan Royals |
| 2009 | Deccan Chargers |
| 2010 | Chennai Super Kings |
| 2011 | Chennai Super Kings |
| 2012 | Kolkata Knight Riders |
| 2013 | Mumbai Indians |
| 2014 | Kolkata Knight Riders |
| 2015 | Mumbai Indians |
| 2016 | Sunrisers Hyderabad |
| 2017 | Mumbai Indians |
| 2018 | Chennai Super Kings |
| 2019 | Mumbai Indians |
| 2020 | Mumbai Indians |
| 2021 | Chennai Super Kings |
| 2022 | Gujarat Titans |
| 2023 | Chennai Super Kings |
| 2024 | Kolkata Knight Riders |
| 2025 | Royal Challengers Bangalore |

---

 👤 Author

**Your Name**
- GitHub:(https://github.com/Darshangireesh)
- LinkedIn: (https://linkedin.com/in/gireesh25)

---


⭐ Support

If you found this project helpful, please give it a ⭐ on GitHub!

---

*Data sourced from publicly available IPL match records*
