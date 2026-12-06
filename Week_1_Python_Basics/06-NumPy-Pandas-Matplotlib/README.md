# 6. NumPy, pandas and Matplotlib

[Home](../../README.md) > [Week 1](../README.md) > NumPy, pandas and Matplotlib

Week 1, Topic 6 of 6 | Prerequisites: [Functions](../05-Functions/README.md) | Time: 1.5 to 2 hours | Learn notebook: Sections 9 and 10

---

## Why this topic

Real NLP datasets, like thousands of product reviews, tweets or emails, usually come as tables stored in CSV files. Going through them one row at a time with loops works, but it's slow and messy. NumPy, pandas and Matplotlib are the three libraries data scientists use every day to load, clean, analyse and visualise this kind of data.

A **library** is a collection of code someone else has written that you can use in your own programs. You load one with `import`, for example `import pandas as pd`. Colab already has all three installed.

## The ideas, briefly

**NumPy** works with arrays of numbers. A NumPy array looks like a list, but you can do maths on all of it at once: if `a = np.array([1, 2, 3])`, then `a * 2` gives `[2, 4, 6]` with no loop needed. You'll only need the basics this week. It becomes important in Week 3, when every word gets represented as an array of numbers (an embedding).

**pandas** gives you **DataFrames**, which are tables with named columns, a bit like an Excel sheet you control with code. The main things you'll do this week:
- create a DataFrame, or load one from a CSV file with `pd.read_csv()`
- look at the first few rows with `df.head()` and the size with `df.shape`
- select a column with `df["review"]`
- filter rows, for example `df[df["rating"] >= 4]` to keep only high ratings
- count how often each value appears with `df["label"].value_counts()`
- use `.apply()` to run a function on every row of a column

`.apply()` is the most useful one for us. It lets you take the functions you wrote earlier this week and run them on a whole dataset in one line:
```python
df["clean"]     = df["review"].apply(clean_text)   # clean every review
df["sentiment"] = df["clean"].apply(sentiment)     # score every review
```

**Matplotlib** draws charts. A bar chart of the most common words, or a histogram of review lengths, often tells you more about your data than staring at the table. pandas can also plot directly, for example `df["label"].value_counts().plot(kind="bar")`.

## How this connects to NLP

From Week 2 onwards, every assignment starts with loading a dataset into pandas, cleaning the text column with `.apply()` and looking at the data with a few plots before building a model. This topic is the bridge between writing small Python programs and working with real data.

---

## Resources

**NumPy (pick one, about 30 minutes is enough):**
- Video: [Complete Python NumPy Tutorial, by Keith Galli](https://www.youtube.com/watch?v=QUT1VHiLmmI). Watch the first 30 minutes or so.
- Reading: [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html), from the official documentation

**pandas (pick one):**
- Video: [Complete Python Pandas Data Science Tutorial, by Keith Galli](https://www.youtube.com/watch?v=vmEHCJofslg). Watch up to the part on filtering data.
- Interactive: [Kaggle Learn: Pandas](https://www.kaggle.com/learn/pandas)
- Reading: [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html), from the official documentation

**Matplotlib:**
- Reading: the first part of the official [Pyplot tutorial](https://matplotlib.org/stable/tutorials/pyplot.html), covering line and bar plots

**In the Learn notebook:** Sections 9 and 10.

---

## pandas in a few lines

```python
import pandas as pd
df = pd.read_csv("reviews.csv")      # load a dataset
df.head()                            # look at the first 5 rows
df["review"].apply(len)              # run a function on every row of a column
df[df["rating"] >= 4]                # keep only the rows that match a condition
df["label"].value_counts()           # count how many rows have each label
```

---

## Check yourself

- Can you create a NumPy array and find its mean?
- Can you load a CSV file into pandas and look at the first few rows?
- Can you add a new column to a DataFrame using `.apply()` with one of your own functions?
- Can you filter rows by a condition and count categories with `value_counts()`?
- Can you draw a bar chart with a title and axis labels?

That's the end of the Week 1 topics. Next, do the [assignment](../README.md#assignment-build-your-own-text-processing-toolkit).

---

[Previous: Functions](../05-Functions/README.md) | [Week 1 overview](../README.md)
