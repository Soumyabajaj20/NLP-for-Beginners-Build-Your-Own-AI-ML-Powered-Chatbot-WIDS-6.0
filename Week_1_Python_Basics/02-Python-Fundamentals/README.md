# 2. Python Fundamentals

[Home](../../README.md) > [Week 1](../README.md) > Python Fundamentals

Week 1, Topic 2 of 6 | Prerequisites: [Setup and the big picture](../01-Setup-and-Big-Picture/README.md) | Time: 1.5 to 2 hours | Learn notebook: Sections 1, 2 and 4

---

## Why this topic

Python is the main language of AI and data science. Every library we'll use later (scikit-learn, Hugging Face, PyTorch) is written for it. This topic covers the basic grammar of the language: how to store values, how to make decisions and how to repeat things. It sounds simple, and it is, but everything else in the project is built on it.

## The ideas, briefly

**Variables.** A variable is a name you give to a value so you can use it later. `name = "Riya"` stores the text "Riya" under the name `name`. The `=` sign here means "store this", not "is equal to".

**Data types.** Every value has a type. The four basic ones are:

| Type | What it holds | Example |
|------|---------------|---------|
| `str` (string) | text | `"hello"` |
| `int` (integer) | whole numbers | `42` |
| `float` | decimal numbers | `3.14` |
| `bool` (boolean) | True or False | `True` |

You can check a value's type with `type(value)`. Types matter because Python treats them differently: `"3" + "4"` gives `"34"` (joining text), but `3 + 4` gives `7`.

**Printing and input.** `print()` shows something on the screen. f-strings let you put variables inside text: `print(f"Hello {name}")`. `input()` asks the user to type something, and always gives you back a string, so use `int(input())` if you need a number.

**If statements.** These let your program make decisions:
```python
if rating >= 4:
    print("positive")
elif rating == 3:
    print("neutral")
else:
    print("negative")
```
Python checks each condition from top to bottom and runs the first block that's true. Notice the colon at the end of each line and the indentation (4 spaces) of the code inside. Python uses indentation to know which lines belong to the `if`.

**Loops.** A `for` loop repeats code once for each item in a sequence:
```python
for word in ["I", "love", "NLP"]:
    print(word)
```
`range(5)` gives you the numbers 0 to 4, which is handy when you want to repeat something a fixed number of times. A `while` loop keeps going as long as a condition is true.

## How this connects to NLP

A simple sentiment analyser is really just these pieces put together: loop over every word in a review, use an `if` to check whether the word is positive or negative, and keep a running count. You'll build exactly that in this week's assignment.

---

## Resources

**Main video:**
- [Python Tutorial for Beginners: Learn Python in 1 Hour, by Programming with Mosh](https://www.youtube.com/watch?v=kqtD5dpn9C8). I'd split it across two days: the first half on Day 2 and the second half on Day 3.

**If you already know a little Python** and just want a refresher, this 10-minute video is enough:
- [Learn Python in Less than 10 Minutes for Beginners](https://www.youtube.com/watch?v=fWjsdhR3z3c)

**For reference while coding:**
- [W3Schools: Variables](https://www.w3schools.com/python/python_variables.asp)
- [W3Schools: Data Types](https://www.w3schools.com/python/python_datatypes.asp)
- [W3Schools: If...Else](https://www.w3schools.com/python/python_conditions.asp)
- [W3Schools: For Loops](https://www.w3schools.com/python/python_for_loops.asp) and [While Loops](https://www.w3schools.com/python/python_while_loops.asp)

**For practice:** the first three lessons of [Kaggle Learn: Python](https://www.kaggle.com/learn/python).

**In the Learn notebook:** do Sections 1, 2 and 4, including the "Try it yourself" exercises.

---

## Mistakes almost everyone makes at first

| Mistake | Example | Fix |
|---------|---------|-----|
| Using `=` instead of `==` | `if x = 5:` | `=` stores a value, `==` compares. Write `if x == 5:` |
| Forgetting the colon | `if x > 3` | Every `if`, `elif`, `else`, `for`, `while` and `def` line ends with `:` |
| Wrong indentation | the code inside an `if` isn't indented | Indent it by 4 spaces. Colab usually does this for you after a colon. |
| Treating input as a number | `input() + 1` gives an error | `input()` returns text. Use `int(input()) + 1` |

---

## Check yourself

- Can you create a variable of each of the four basic types and print them in one sentence using an f-string?
- Can you write an if/elif/else that says whether a number is positive, negative or zero?
- Can you write a for loop that counts the vowels in a word?
- What's the difference between `=` and `==`?

---

[Previous: Setup](../01-Setup-and-Big-Picture/README.md) | [Week 1 overview](../README.md) | [Next: Strings and text processing](../03-Strings-and-Text-Processing/README.md)
