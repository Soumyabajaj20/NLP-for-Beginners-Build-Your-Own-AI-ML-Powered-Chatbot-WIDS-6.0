# 5. Functions

[Home](../../README.md) > [Week 1](../README.md) > Functions

Week 1, Topic 5 of 6 | Prerequisites: [Lists, dictionaries and sets](../04-Lists-Dictionaries-Sets/README.md) | Time: about 1 hour | Learn notebook: Sections 7 and 8

---

## Why this topic

So far, the code you've written runs once on one piece of text. A **function** lets you package that code and reuse it on any input. Write a `clean_text()` function once and you can use it on five reviews or five million. Every library we'll use later is really a large, well-organised collection of functions, so understanding how they work makes everything else easier to follow.

## The ideas, briefly

**Defining and calling a function.** You define a function with `def`, give it a name and list the inputs it takes (called **parameters**) in brackets. The code inside is indented. `return` sends a result back to whoever called the function.
```python
def count_words(text):
    return len(text.split())

count_words("functions make code reusable")   # gives back 4
```
Defining a function doesn't run it. It only runs when you call it by name with an input.

**Parameters and default values.** A function can take several inputs, and you can give some of them default values that are used when nothing is passed:
```python
def shout(text, times=1):
    return (text.upper() + "! ") * times

shout("hi")            # "HI! "
shout("hi", times=3)   # "HI! HI! HI! "
```

**Docstrings.** A short description in triple quotes on the first line of a function, explaining what it does. It's good practice, and it helps whoever reads your code later, including you.

**Lambda functions.** A tiny one-line function without a name: `lambda x: x * 2`. You won't write many yourself this week, but you'll see them with pandas in the next topic, for example `df["text"].apply(lambda t: len(t))`.

## print vs return

This confuses almost everyone at first:
```python
def add_print(a, b):
    print(a + b)      # shows 5 on screen, but gives back nothing (None)

def add_return(a, b):
    return a + b      # gives back 5, which you can store and use later

x = add_return(2, 3)  # x is 5
y = add_print(2, 3)   # 5 is printed, but y is None
```
`print` is only for showing things to a human. `return` is for passing a value on to the rest of your program. The check cells in the assignment test what your functions *return*, so make sure every function ends with a `return`.

## How this connects to NLP

A real NLP pipeline is a chain of small functions, each doing one job:
```
raw text -> clean_text() -> tokenize() -> remove_stopwords() -> sentiment()
```
This is exactly the chain you'll build in this week's assignment, one function per question. Splitting the work up like this makes each step easy to test and fix on its own.

---

## Resources

**Reading:**
- [W3Schools: Functions](https://www.w3schools.com/python/python_functions.asp)
- [W3Schools: Lambda](https://www.w3schools.com/python/python_lambda.asp)

**If you prefer video:**
- The functions part of [Mosh's Python in 1 Hour](https://www.youtube.com/watch?v=kqtD5dpn9C8), or the short topic videos in the [W3Schools Python video series](https://www.w3schools.com/python/python_videos.asp).

**For practice:** the lesson on functions in [Kaggle Learn: Python](https://www.kaggle.com/learn/python).

**In the Learn notebook:** Sections 7 and 8. Section 8 builds a complete text analyser using everything from this week, so go through it line by line.

---

## Check yourself

- Can you write a function that takes a sentence and returns the number of words in it?
- What's the difference between `print` and `return`?
- Can you call one of your functions from inside another function?
- Can you write a function with a default argument?

---

[Previous: Lists, dictionaries and sets](../04-Lists-Dictionaries-Sets/README.md) | [Week 1 overview](../README.md) | [Next: NumPy, pandas and Matplotlib](../06-NumPy-Pandas-Matplotlib/README.md)
