# 📊 Spotify Music Insights Dashboard (Tableau)

This project explores Spotify music data using an interactive Tableau dashboard built from the Spotify Audio Features dataset.  
The dashboard visualizes key musical characteristics such as danceability, energy, popularity, mode (major/minor), and genre trends.  
It provides insights into how different genres perform, which artists are most popular, and how musical attributes relate to one another.

This project demonstrates strong skills in Tableau visualization, data storytelling, and analyzing audio feature patterns within Spotify’s track dataset.

----

## 📁 Dataset Overview

This project uses the **Spotify Audio Features** dataset, containing detailed musical attributes for thousands of tracks.  
The dataset includes information about each song’s artist, genre, popularity score, and audio feature values used for classification and trend analysis.

### **Main Fields in the Dataset**

#### 🎵 Track & Artist Information
- **track_name** – Song title  
- **artist_name** – Artist associated with the track  
- **genre** – Primary musical genre  

#### 📊 Popularity & Metrics
- **popularity** – Spotify popularity score (0–100)

#### 🎼 Audio Features (Spotify API)
- **danceability** – Measure of how suitable a track is for dancing  
- **energy** – Track intensity and activity level  
- **mode** – Major (1) or Minor (0) musical key  
- **valence** – Positivity or musical “happiness”  
- **tempo** – Beats per minute  
- **loudness** – Overall volume in decibels  
- **speechiness** – Spoken word content  
- **acousticness** – Degree of acoustic sound  
- **instrumentalness** – Whether the track is instrumental  
- **liveness** – Likelihood of a live performance  
- **duration_ms** – Length of the track in milliseconds  

### **Dataset Structure**
The data source file contains a single sheet with all track-level audio features used to build the Tableau visualizations.

File Used:  
`SpotifyFeatures.xlsx`


---

## 🎯 Project Objectives

The goal of this project is to explore Spotify music trends and audio characteristics using an interactive Tableau dashboard.  
The analysis focuses on understanding how musical attributes influence popularity, how genres differ in energy and danceability, and which artists dominate the dataset.

### **Key Objectives**

- Analyze Spotify audio features such as **danceability**, **energy**, **valence**, **tempo**, and **mode**
- Identify the **most popular music genres** and how they compare
- Highlight **top-performing artists** based on popularity scores
- Explore how musical attributes relate to each other (e.g., danceability vs. energy)
- Compare the distribution of tracks in **major vs. minor modes**
- Build a visually engaging Tableau dashboard summarizing all musical insights
- Use filters and interactivity to allow deeper exploration of genre and artist patterns

----

## 🔍 Analysis Highlights

The Tableau dashboard provides an interactive view of Spotify music characteristics, including popularity, genre trends, danceability, and energy levels.  
Below are the recommended screenshots to include in the README.

---

### 🎚️ 1. Energy vs Danceability  
A scatter plot showing how tracks vary in energy and danceability.  
This helps reveal clusters of high-energy or highly-danceable music.

<img width="1700" height="1056" alt="Screenshot 2025-11-23 at 10 43 31" src="https://github.com/user-attachments/assets/867ee322-5fa8-436c-9b22-449bf5360162" />


### 🎧 2. Genre Popularity  
A chart showing the most popular music genres based on average popularity across all tracks.

<img width="1700" height="1056" alt="Screenshot 2025-11-23 at 10 44 42" src="https://github.com/user-attachments/assets/acc2d097-4ee8-4cfa-b31b-36b2e4a25879" />


### 🎼 3. Major vs Minor Tracks  
A visual comparison of tracks in the **Major mode** vs **Minor mode**.  
Useful for understanding the emotional tone of the dataset.

<img width="1278" height="978" alt="Screenshot 2025-11-23 at 10 45 32" src="https://github.com/user-attachments/assets/2e295185-412a-4904-ae3f-19009706b813" />


### 🕺 4. Most Danceable Music Genres  
A bar chart ranking genres by their average danceability score.

<img width="1692" height="1051" alt="Screenshot 2025-11-23 at 10 46 36" src="https://github.com/user-attachments/assets/d63d5b62-150f-4bc4-86d5-80b3879ec6ca" />


### 🌟 5. Most Popular Artists  
A view highlighting the top artists based on popularity scores in the dataset.

<img width="1688" height="1048" alt="Screenshot 2025-11-23 at 10 47 49" src="https://github.com/user-attachments/assets/680b6913-cc37-43e6-a3d9-9bf061f36f73" />

### 🖥️ Full Dashboard Overview
A full view of the Spotify Music Insights Dashboard showing all charts and interactive filters.

<img width="2010" height="1127" alt="Screenshot 2025-11-23 at 10 48 53" src="https://github.com/user-attachments/assets/220b4c25-e02f-48b2-9f1d-5818b97af4e5" />


These screenshots can be exported from Tableau Public using:  
**Download → Image**

----

## 🎓 Learning Outcomes

Through this Spotify dashboard project, I strengthened several important data and visualization skills:

### 🔹 Data Understanding & Preparation
- Gained experience exploring Spotify audio feature data  
- Understood musical attributes such as danceability, energy, valence, tempo, and mode  
- Prepared a clean dataset suitable for interactive dashboard creation  

### 🔹 Tableau Visualization Skills
- Built multiple worksheets:
  - Energy vs Danceability  
  - Genre Popularity  
  - Major vs Minor Tracks  
  - Most Danceable Music Genres  
  - Most Popular Artists  
- Designed an interactive dashboard combining all views  
- Applied color encoding to highlight popularity and audio feature differences  
- Added filters to explore genre and artist-specific trends  
- Customized tooltip details for better interpretation  

### 🔹 Analytical Thinking
- Identified patterns between audio features like energy and danceability  
- Compared popularity across genres and artists  
- Analyzed distribution of tracks across major and minor musical modes  
- Highlighted which genres produce highly danceable music  

These outcomes demonstrate strong skills in data analysis, Tableau dashboard design, and uncovering insights from audio feature data.

---

## 📌 Conclusion

This project provides a clear and engaging visual analysis of Spotify music characteristics using Tableau.  
By exploring audio features such as danceability, energy, popularity, valence, and musical mode, the dashboard highlights how different genres and artists vary in style and listener appeal.

Each worksheet contributes a unique perspective—from scatter plots showing relationships between musical attributes to bar charts ranking genres and artists.  
The interactive dashboard brings these insights together, allowing users to filter and explore music patterns with ease.

Overall, this project showcases strong skills in Tableau dashboard design, data visualization, and interpreting musical data from Spotify’s audio feature metrics.

-----

## 🖥️ How to Use This Project

This repository contains the files used to build the Spotify Music Insights Dashboard:

- **SpotifyFeatures.xlsx** – the dataset of Spotify audio features  
- **Spotify Music Insights Dashboard - mohamedshabab.twbx** – the Tableau workbook  

Open the Excel file to view the raw data, or open the Tableau workbook to explore the dashboard.

View the live dashboard here:  
👉 https://public.tableau.com/app/profile/mohamed.shabab/viz/SpotifyMusicInsightsDashboard_17614038856090/SpotifyMusicInsightsDashboard
