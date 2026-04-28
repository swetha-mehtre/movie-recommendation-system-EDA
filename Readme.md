# Netflix Content Strategy: Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project is an end-to-end Exploratory Data Analysis (EDA) on a dataset containing nearly **10,000 Netflix movie records**. The primary objective is to uncover content trends, rating distributions, and historical production growth to understand how Netflix has scaled its library over the decades.

## 📊 The Dataset
The dataset includes critical metadata for each movie:
* **Release Date:** The official date the movie was premiered.
* **Popularity:** A numerical metric representing user engagement.
* **Vote Average:** User-provided ratings.
* **Genre:** Categorical descriptions (often nested in a single string).

### **The Challenges (The "Messy" Data)**
* **Nested Genres:** Most entries had multiple genres separated by commas (e.g., "Action, Comedy, Sci-Fi"). Calculating the true frequency of a genre required a complex **"Explode" operation**, expanding the data from ~9,000 rows to **25,793 individual genre entries**.
* **Abstract Metrics:** Raw popularity and vote numbers needed context. I implemented **Statistical Binning** to transform ratings into human-readable categories (*Popular, Average, etc.*).

---

## 🎯 Problem Statements
During this EDA, I addressed the following core questions:
1.  **Content Diversity:** Which genres dominate the Netflix library, and which are underrepresented?
2.  **Growth Trajectory:** How has the volume of movie production changed over the last century?
3.  **Quality Assessment:** What is the standard distribution of user ratings across the platform?
4.  **Top Performance:** Which specific titles have achieved the highest historical popularity scores?

---

## 🛠️ Data Engineering & Outcomes

### **1. Genre Distribution (Post-Expansion)**
By splitting nested strings, I identified the true leaders in the library.
* **Outcome:** **Drama** is significantly the most frequent genre, followed by Comedy and Action.
* **Insight:** Netflix leans heavily on character-driven narratives (Drama) to sustain its content library.

![Genre Analysis](Screenshot%202026-04-28%20133339.png)

---

### **2. Rating Categorization**
To visualize quality, I used quartiles to bin the `Vote_Average` into four categories.
* **Outcome:** The distribution is surprisingly balanced, with a slight peak in the **'Average'** rating category.
* **Insight:** Very few movies fall into the "Failure" category, suggesting a strong baseline for content quality.

![Rating Distribution](Screenshot%202026-04-28%20133404.png)

---

### **3. Production Growth by Year**
I analyzed the release years to map the "Streaming Era" explosion.
* **Outcome:** Production remained steady for decades but began an exponential climb after 2000, reaching its **peak in 2021**.
* **Challenge:** 2021 showed the highest surge, likely due to post-pandemic content releases and the peak of the streaming wars.

![Growth Trend](Screenshot%202026-04-28%20133440.png)

---

### **4. Final Integrated Dashboard**
I consolidated all findings into a high-level summary view for executive decision-making.

![Final Dashboard](Screenshot%202026-04-28%20133503.png)

**Final Summary Stats:**
* **Most Frequent Genre:** Drama
* **Peak Production Year:** 2021
* **Total Data Points Analyzed:** 25,793 (Post-Genre Expansion)

---

## 🚀 Skills Demonstrated
* **Advanced Data Cleaning:** String splitting and data frame "Explosion."
* **Statistical Analysis:** Binning and Quartile distribution.
* **Data Visualization:** Customizing Seaborn/Matplotlib for multi-plot dashboards.
* **Insight Generation:** Translating raw charts into business conclusions.
