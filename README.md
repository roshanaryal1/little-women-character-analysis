# Little Women – Character Analysis

**IA727001 – Artificial Intelligence & Data Science**
**Assessment 1 – Task 2**

| | |
|---|---|
| **Student** | Roshan Aryal |
| **Student ID** | 1000123440 |
| **Lecturer** | Dr. Mohsen Pashna |
| **Date** | 7 March 2026 |

---

## About

This project analyses the novel *Little Women* by Louisa May Alcott using Python. I look at how often each main character is mentioned across the 47 chapters and create visualisations from the data.

## What I Did

1. Loaded the full text of *Little Women* from a URL
2. Split the text into 47 chapters
3. Counted mentions of **Jo**, **Meg**, **Amy**, **Beth**, and **Laurie** in each chapter
4. Built a table of character mentions per chapter
5. Created a bar chart showing total mentions
6. Created a scatter plot comparing chapter length vs number of sentences

## Results

### Character Mentions Bar Chart

![Character Mentions](character_mentions.png)

**Jo** is the most mentioned character in the book, which makes sense since she is the main protagonist.

### Chapter Length vs Sentences Scatter Plot

![Scatter Plot](scatter_plot.png)

Longer chapters tend to have more sentences, showing a fairly consistent writing style throughout the novel.

## Tools Used

- **Python 3**
- **datascience** library (UC Berkeley Data 8)
- **matplotlib** for plotting

## How to Run

1. Install dependencies:
   ```
   pip install datascience matplotlib
   ```
2. Open `Untitled.ipynb` in Jupyter Notebook or VS Code
3. Run all cells
