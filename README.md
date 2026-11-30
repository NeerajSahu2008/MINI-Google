# MINI-Google
Mini Google 1998 is a simple search engine inspired by Google's original design. It compares keyword frequency ranking with Google's PageRank algorithm using a 100,000-move Random Surfer simulation. Built with HTML, CSS, and JavaScript as a first-year AI lab project.
# 🔍 Mini Google 1998

A mini search engine inspired by Google's original 1998 design, built to demonstrate the difference between traditional keyword-based ranking and Google's PageRank algorithm.

## 🚀 About the Project

Mini Google 1998 is a beginner-friendly search engine developed as a First-Year Artificial Intelligence Lab project.

It allows users to search through a collection of six webpages and compare two different ranking methods:

- **Old Way:** Ranks webpages based on keyword frequency.
- **PageRank Way:** Ranks webpages based on their importance using the Random Surfer Model.

## ✨ Features

- Classic Google-inspired 1998 interface.
- Case-insensitive keyword searching.
- Keyword frequency-based ranking.
- PageRank implementation using 100,000 random-surfer moves.
- Two-column comparison of search results.
- PageRank scores displayed as percentages.
- Responsive design for desktop and mobile.
- No external libraries or dependencies.
- Works offline directly in a web browser.

## 🧠 Algorithms Used

### 1. Keyword Frequency

Counts how many times the searched keyword appears in each webpage's text and ranks pages in descending order.

### 2. PageRank – Random Surfer Model

The simulation follows these rules:

1. Start at a randomly selected webpage.
2. Perform 100,000 moves.
3. With a 15% probability, jump to a random webpage.
4. Otherwise, follow a randomly selected outgoing link.
5. Count visits to each webpage.

**PageRank Formula:**

\[
PageRank = \frac{\text{Page Visits}}{\text{Total Moves}}\times100
\]

The final score is displayed as a percentage.

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript

## 📂 Project Structure

```text
Mini-Google-1998/
│
└── index.html
```

Everything is contained in a single HTML file, including the styling, webpage data, and JavaScript logic.

## ▶️ How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Double-click `index.html`.
4. Start searching!

No installation, server, or additional setup is required.

## 📊 Ranking Comparison

| Old Way | PageRank Way |
|---|---|
| Keyword frequency | Page importance |
| Counts word occurrences | Counts simulated visits |
| Content-based ranking | Link-based ranking |
| Ranks by keyword matches | Ranks by PageRank score |

## 🎯 Learning Objectives

- Understand how search engines work.
- Learn keyword-based information retrieval.
- Understand Google's original PageRank concept.
- Explore graph-based ranking algorithms.
- Understand the Random Surfer Model.
- Compare different search-ranking techniques.

## 👨‍💻 Author

**Neeraj Kumar Sahu**

First-Year B.Tech – Computer Science Engineering (AI & ML)

## 📜 License

This project is created for educational and academic purposes.
