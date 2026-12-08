# 🎵 Song Popularity in the Digital Era: Spotify & Last.fm APIs

> **Team project** · Adalab Data Analytics Bootcamp, Module 2

---

## 🎯 Project overview

**MusicStream**, a (fictional) music streaming platform, wants to better understand music trends and improve its users' experience.

This project analyzes the **popularity of songs released between 2000 and 2005**, using data extracted from the **Spotify API** and the **Last.fm API**.

The analysis is based on:
- User ratings
- Number of plays
- Scores
- Release year
- Genre and the artist's country of origin

---

## 💡 Goal

Identify the **most popular songs and artists of 2000–2005** by extracting, structuring and analyzing the data.
All data is loaded into a relational SQL database, which is then queried to draw conclusions about the trends of the period.

---

## 🧩 Project phases

### 🔹 Phase 1: Data extraction
Song and artist data pulled from the **Spotify** and **Last.fm** APIs with Python.

![Last.fm API extraction](apilastfm.png)

![Spotify API extraction](Apispoti.png)

### 🔹 Phase 2: Data modeling and storage
Data structured and loaded into a **MySQL** relational database.

Database schema (ERD):

![Database ERD](Diagrama_ERD-BBDD.png)

### 🔹 Phase 3: Analysis and queries
SQL queries to answer business questions such as:

- 🎤 Which artist released the most songs between 2000 and 2005?
- 🎧 Which genre has the highest rating?
- 📅 In which year were the most songs released?
- ⭐ What is the highest-rated song?
- 🏆 Which artist has the highest average rating?
- 🌍 Which country has the most artists?
- ⏳ Which artist has been active the longest, and how many songs do they have?

![SQL queries](sql.png)

---

## 📂 Repository structure

```
├── APIs/
│   ├── Spotify_ipynb/        # Spotify API extraction notebooks
│   ├── LastFM_ipynb/         # Last.fm API extraction notebooks
│   ├── CSVs/                 # Extracted data
│   └── csv_to_mysql.ipynb    # Load into MySQL
├── MySQL/
│   ├── Squema_MusicStream.sql  # Schema
│   ├── MusicStream.sql         # Database
│   ├── Queries.sql             # Analysis queries
│   └── Diagrama_ERD-BBDD.png
└── README.md
```

---

## 🧠 Tech stack

| Category | Tools |
|---|---|
| Programming language | Python |
| Database | SQL (MySQL) |
| APIs | Spotify, Last.fm |
| Version control | Git · GitHub |
| Methodology | Scrum (Agile) |

---

## 👩‍💻 Team

Developed by students of the **Adalab Data Analytics Bootcamp** as part of **Module 2**.
The aim was to consolidate **Python**, **SQL** and **collaborative work** with **Git and GitHub**.
