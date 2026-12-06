# 4. Lists, Dictionaries and Sets

[Home](../../README.md) > [Week 1](../README.md) > Lists, Dictionaries and Sets

Week 1, Topic 4 of 6 | Prerequisites: [Strings and text processing](../03-Strings-and-Text-Processing/README.md) | Time: about 1.5 hours | Learn notebook: Sections 5 and 6

---

## Why this topic

Once you've split a sentence into words, you need somewhere to store those words and a way to count them. Python has three built-in data structures that handle this, and you'll use all three constantly in NLP.

| Structure | Example | What we use it for |
|-----------|---------|--------------------|
| List | `["i", "love", "nlp"]` | the words of a sentence, in order |
| Set | `{"i", "love", "nlp"}` | the unique words in a text (its vocabulary) |
| Dictionary | `{"love": 2, "nlp": 1}` | how many times each word appears |

## The ideas, briefly

**Lists.** A list holds several items in order, inside square brackets. You can get items by position (`words[0]`), take slices (`words[1:3]`), add items (`words.append("hi")`), remove them (`words.remove("hi")`), find the length (`len(words)`) and loop over them with a `for` loop. When you call `split()` on a sentence, the result is a list.

**List comprehensions.** These are a short way to build a new list from an existing one, and you'll see them everywhere in NLP code:
```python
lower_words = [w.lower() for w in words]          # lowercase every word
long_words  = [w for w in words if len(w) > 3]    # keep only words longer than 3 letters
```
Read the first one as "w.lower() for every w in words".

**Sets.** A set is like a list, but it only keeps unique items and has no fixed order. `set("the cat and the hat".split())` gives `{"the", "cat", "and", "hat"}`, with the repeated "the" removed. The number of items in this set is the **vocabulary size** of the text.

**Dictionaries.** A dictionary stores **key-value pairs**, like a real dictionary that maps each word to its meaning. You look things up by key rather than by position:
```python
student = {"name": "Aarav", "year": 1}
student["name"]          # "Aarav"
student["hostel"] = 4    # adds a new key
```
`.get(key, default)` returns the value if the key exists and the default if it doesn't, which avoids errors. `.items()` lets you loop over both keys and values together.

## The word-counting pattern

This is the most important piece of code this week:
```python
freq = {}
for word in text.split():
    freq[word] = freq.get(word, 0) + 1
```
In words: for each word, look up its current count (0 if we haven't seen it yet), add 1, and store it back. At the end, `freq` holds every word and how many times it appeared.

Python also has a shortcut, `Counter` from the `collections` module, which does the same thing in one line. For the assignment, though, you'll write it yourself first so you understand what's going on.

## How this connects to NLP

A dictionary of word counts is the core idea behind **Bag-of-Words**, the first way we'll turn text into numbers for a machine learning model in Week 2. The model looks at which words appear and how often, and ignores their order. So the word-counting pattern you learn here is something you'll keep using.

---

## Resources

**Video:**
- [Python Tutorial for Beginners 4: Lists, Tuples, and Sets, by Corey Schafer](https://www.youtube.com/watch?v=W8KRzm-HUcc)

**Reading:**
- [W3Schools: Lists](https://www.w3schools.com/python/python_lists.asp)
- [W3Schools: List Comprehension](https://www.w3schools.com/python/python_lists_comprehension.asp)
- [W3Schools: Sets](https://www.w3schools.com/python/python_sets.asp)
- [W3Schools: Dictionaries](https://www.w3schools.com/python/python_dictionaries.asp). Read this one carefully, since you need it for the assignment.

**For practice:** the lessons on lists and on strings and dictionaries in [Kaggle Learn: Python](https://www.kaggle.com/learn/python).

**In the Learn notebook:** Sections 5 and 6.

---

## Check yourself

- Can you write a list comprehension that keeps only the words longer than 3 letters?
- How would you find the number of unique words in a sentence?
- Can you build a word-frequency dictionary from scratch, without using `Counter`?
- Can you loop over a dictionary and print each key along with its value?

---

[Previous: Strings](../03-Strings-and-Text-Processing/README.md) | [Week 1 overview](../README.md) | [Next: Functions](../05-Functions/README.md)
