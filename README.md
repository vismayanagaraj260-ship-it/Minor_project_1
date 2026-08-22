# GroupDNA Analysis 🧬

Python-based WhatsApp group analytics project that analyzes message activity, participant behavior, response patterns, word usage, silent streaks, and personality archetypes using Python and NumPy.

## 📌 Problem Statement

WhatsApp group chats contain a large amount of unstructured conversational data. It can be difficult to understand participant activity, communication patterns, response behavior, and overall group dynamics manually.

**GroupDNA Analysis** aims to transform raw WhatsApp chat data into meaningful and easy-to-understand insights using Python-based data analysis.

## 🎯 Objectives

* Analyze the total number of messages sent by each participant.
* Identify the most and least active participants.
* Calculate each participant's contribution percentage.
* Find the busiest day and busiest hour of the group.
* Identify frequently used words.
* Analyze individual word usage patterns.
* Calculate average response times.
* Identify the fastest and slowest repliers.
* Find the longest silent streak for each participant.
* Analyze participant activity across the dataset.
* Classify participants into personality-based group archetypes.
* Generate a clean final analytical report.

## 🛠️ Libraries Used

### Python

Used as the primary programming language for data processing, text processing, calculations, and report generation.

### NumPy

Used for numerical calculations, arrays, statistical operations, and processing analytical results.

### Python Standard Libraries

* `re` — text cleaning and pattern matching
* `datetime` — date and time processing
* `collections` — counting and organizing message/word data

## 📊 Dataset

The project analyzed a WhatsApp group chat covering:

* **Duration:** 60 days
* **Date Range:** 01 April 2024 – 30 May 2024
* **Participants:** 6
* **Real Messages:** 3,174
* **Media Messages:** 32
* **Deleted Messages:** 15
* **System Messages:** 4

## 🔍 Key Features

### 1. Participant Analysis

Analyzes message counts and contribution percentages for each participant.

### 2. Activity Analysis

Identifies the busiest day and busiest hour of the group.

### 3. Word Analysis

Finds the most frequently used words and analyzes individual participants' word patterns.

### 4. Response Pattern Analysis

Calculates participant response times and identifies the fastest and slowest repliers.

### 5. Silent Streak Analysis

Identifies how long each participant remained inactive during the analyzed period.

### 6. Personality Archetypes

Uses rule-based scoring to classify participants into six group personality types:

* 📨 THE SPAMMER
* 🍱 THE GROUP MOM
* 🌙 THE NIGHT OWL
* 📖 THE STORYTELLER
* 👑 THE DRAMA QUEEN
* 👻 THE GHOST

### 7. Final Report

Generates a structured console report summarizing the major findings from the analysis.

## 🚧 Problems / Challenges Faced

During the development of the project, several challenges were encountered:

* Parsing WhatsApp exported chat data into a structured format.
* Separating real messages from system messages.
* Handling media messages and deleted messages.
* Cleaning punctuation and unnecessary characters during word analysis.
* Handling date and time information correctly.
* Calculating response times between different participants.
* Identifying consecutive inactive days for silent streak analysis.
* Working with NumPy arrays while formatting analytical results.
* Avoiding duplicate or inconsistent calculations across different analysis sections.
* Converting raw numerical results into meaningful personality classifications.
* Designing a final report that presents multiple analytical results clearly.

## 💡 Key Learning Outcomes

Through this project, I gained practical experience in:

* Python programming
* NumPy
* Text processing
* Data cleaning
* Data aggregation
* Date and time handling
* Statistical calculations
* Pattern analysis
* Working with real-world unstructured data
* Presenting analytical results in a readable format

## 📈 Sample Insights

The final analysis identified:

* **Most Active Participant:** Rahul — 953 messages
* **Least Active Participant:** Vikas — 24 messages
* **Busiest Day:** 04/05/2024
* **Busiest Hour:** 18:00
* **Fastest Replier:** Rahul — 34.95 minutes
* **Slowest Replier:** Aman — 55.36 minutes
* **Longest Silent Streak:** Vikas — 11 days

## 🔐 Privacy Note

The project is based on WhatsApp chat data. Raw/private chat data should not be publicly shared without the consent of the people involved.

For public repositories, use a sanitized, anonymized, or sample dataset instead of uploading private conversations.

## 🚀 Future Improvements

* Add interactive visualizations.
* Build a dashboard using Power BI or another visualization tool.
* Add sentiment analysis.
* Analyze emojis and media usage.
* Analyze conversations by day and time.
* Add more advanced personality classification techniques.
* Allow users to upload different chat exports automatically.

## 👩‍💻 Project

**Project Name:** GroupDNA Analysis
**Technology:** Python, NumPy, Google Colab
**Project Type:** Python / Data Analytics Project
