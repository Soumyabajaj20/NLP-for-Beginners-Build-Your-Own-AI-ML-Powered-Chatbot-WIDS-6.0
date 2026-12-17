# Week 1: Python from Zero

[Home](../README.md) > Week 1 | [Roadmap](../ROADMAP.md)

Welcome to the first week. This week is all about getting comfortable with Python, the programming language used for almost all of AI and data science. I'm assuming you have never written code before, so we start right at the beginning.

Since this is an NLP project, everything here is taught with **text** in mind. You'll learn the usual basics (variables, loops, functions), but the examples and exercises are about sentences, words and reviews rather than random numbers. By Sunday you'll have written your own small text-processing toolkit and used it to build a simple program that decides whether a review is positive or negative. It's a rough version of what real sentiment analysis models do.

**Time needed:** around 7 to 9 hours across the week
**Prerequisites:** none

---

## Notebooks for this week

| Notebook | What it's for | Link |
|----------|---------------|------|
| Learn notebook | Explanations, examples and small exercises for every topic below. Work through it alongside the readings. | [Open in Colab](https://colab.research.google.com/github/Soumyabajaj20/NLP-for-Beginners-Build-Your-Own-AI-ML-Powered-Chatbot-WIDS-6.0/blob/main/Week_1_Python_Basics/Week1_Learn.ipynb) |
| Assignment | This week's graded assignment. Each question has a check cell that tells you if your answer is correct. | [Open in Colab](https://colab.research.google.com/github/Soumyabajaj20/NLP-for-Beginners-Build-Your-Own-AI-ML-Powered-Chatbot-WIDS-6.0/blob/main/Week_1_Python_Basics/Week1_Assignment.ipynb) |
| Cheat sheet | A one-page summary of the Python you'll use this week. Keep it open while coding. | [Python_Cheatsheet.md](Python_Cheatsheet.md) |

After opening a notebook in Colab, go to File > Save a copy in Drive before you start editing, otherwise your changes won't be saved.

---

## Topics

Go through these in order. Each topic folder has a README with a fuller explanation, the videos and readings, and a few questions to check yourself at the end.

### 1. [Setup and the big picture](01-Setup-and-Big-Picture/README.md)
*About 1 hour. Learn notebook: Section 0*

Before writing any code, it helps to see where we're heading. You'll watch two short videos on what NLP is and how large language models like ChatGPT work, then set up Google Colab, which is where you'll write all your code for the next five weeks.

### 2. [Python fundamentals](02-Python-Fundamentals/README.md)
*1.5 to 2 hours. Learn notebook: Sections 1, 2 and 4*

This is the grammar of Python. A **variable** is a name that stores a value, like `name = "Riya"`. Values come in different **types**: text (strings), whole numbers, decimals and True/False. An **if statement** lets your program make decisions ("if the rating is above 3, call it positive"), and a **loop** lets it repeat something for every item in a list ("for every word in this sentence, do this"). Almost every program you'll ever write is built out of these pieces.

### 3. [Strings and text processing](03-Strings-and-Text-Processing/README.md)
*1 to 1.5 hours. Learn notebook: Section 3*

In Python, a piece of text is called a **string**. Strings come with built-in tools: `lower()` makes text lowercase, `replace()` swaps characters, `strip()` removes extra spaces and `split()` breaks a sentence into a list of words. Breaking text into words is called **tokenization**, and it's the first step of every NLP system, from a spam filter to GPT. This topic matters a lot for the rest of the project, so take your time with it.

### 4. [Lists, dictionaries and sets](04-Lists-Dictionaries-Sets/README.md)
*About 1.5 hours. Learn notebook: Sections 5 and 6*

Once a sentence is split into words, you need somewhere to keep them. A **list** stores items in order, so it's good for keeping the words of a sentence in sequence. A **set** keeps only unique items, which gives you the vocabulary of a text. A **dictionary** stores pairs, such as each word and how many times it appears. Counting words with a dictionary is a key idea this week, because next week's machine learning models represent text in almost exactly this way.

### 5. [Functions](05-Functions/README.md)
*About 1 hour. Learn notebook: Sections 7 and 8*

A **function** is a block of code with a name that you can reuse. Instead of writing the same five lines to clean every sentence, you write a `clean_text()` function once and call it whenever you need it. You'll also see how small functions can be chained into a pipeline: clean the text, split it into words, remove common words, then score it.

### 6. [NumPy, pandas and Matplotlib](06-NumPy-Pandas-Matplotlib/README.md)
*1.5 to 2 hours. Learn notebook: Sections 9 and 10*

Real datasets have thousands of rows, usually stored in CSV files. These three libraries are what data scientists use every day to handle them. **NumPy** handles arrays of numbers efficiently. **pandas** gives you tables, called DataFrames, where you can apply your own function to an entire column in one line. **Matplotlib** draws charts. From Week 2 onwards, every assignment starts with loading a dataset in pandas, so this topic is your bridge into the rest of the project.

---

## Day-by-day plan

This is only a suggestion. Move things around to fit your schedule, but try not to leave everything for the weekend.

| Day | What to do | Learn notebook |
|-----|-----------|----------------|
| Day 1 | Topic 1: set up Colab and watch the introduction videos | Section 0 |
| Day 2 | Topic 2, first half: variables, data types, if/else | Sections 1 and 2 |
| Day 3 | Topic 2, second half (loops) and Topic 3 (strings) | Sections 3 and 4 |
| Day 4 | Topic 4: lists, dictionaries and sets | Sections 5 and 6 |
| Day 5 | Topic 5: functions, plus the small text-analyser project | Sections 7 and 8 |
| Day 6 | Topic 6: NumPy, pandas and Matplotlib | Sections 9 and 10 |
| Day 7 | Do the assignment and submit it | Assignment notebook |

---

## Assignment: Build your own text-processing toolkit

Open `Week1_Assignment.ipynb`. You'll write a set of small functions that together form a basic NLP pipeline. Each question builds on the previous one, so do them in order. After each question there's a check cell. If it runs without an error, your answer is correct.

The sentiment analyser you build in Q5 won't be perfect, and that's deliberate. At the end of the assignment you'll look at the reviews it gets wrong and think about why. Fixing those mistakes is exactly what machine learning does in Week 2.

---

## Before moving to Week 2

You should be able to answer "yes" to these. If one of them feels shaky, go back to that topic before starting Week 2.

- Can you create a Colab notebook, run cells and save a copy to your Drive?
- Can you write an if/elif/else block and a for loop without looking anything up?
- Can you take a sentence, clean it (lowercase, no punctuation) and split it into words?
- Can you count how many times each word appears in a text using a dictionary?
- Can you write a function that takes some text and returns a result?
- Can you load data into a pandas DataFrame, add a new column with `.apply()` and make a simple plot?

---

## More practice

If you want extra practice beyond the notebook, any of these are good:

- [Kaggle Learn: Python](https://www.kaggle.com/learn/python): short interactive lessons with exercises in the browser
- [W3Schools Python Exercises](https://www.w3schools.com/python/python_exercises.asp): quick questions on each topic
- [CS50's Introduction to Programming with Python (Harvard)](https://cs50.harvard.edu/python/): a full course if you want to go deeper
- [The official Python tutorial](https://docs.python.org/3/tutorial/)

## If you get stuck

1. Read the error message. The last line usually tells you what went wrong. The cheat sheet has a table of common errors and what they mean.
2. Search for the error online, or ask an AI tool to explain it. Ask it to explain, not to fix your assignment for you.
3. If you're still stuck after half an hour, ask in the WhatsApp group or directly to me.

---

[Home](../README.md) | [Roadmap](../ROADMAP.md) | [Start with Topic 1](01-Setup-and-Big-Picture/README.md) | [Next: Week 2](../Week_2_Text_as_Data/README.md)
