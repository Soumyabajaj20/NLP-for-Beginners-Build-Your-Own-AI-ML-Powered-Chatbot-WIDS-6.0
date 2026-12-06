# Python Cheat Sheet

[Home](../README.md) > [Week 1](README.md) > Cheat Sheet

A one-page reference for everything we use in Week 1. Keep it open in another tab while you work on the notebooks.

---

## Basics
```python
name = "Riya"            # str (text)
count = 3                # int (whole number)
score = 0.75             # float (decimal)
is_spam = False          # bool (True / False)

print(f"{name} has {count} messages")   # f-string: variables inside {}
type(score)                             # <class 'float'>
n = int(input("Number: "))              # input() always returns text, so convert it
```

## Conditions
```python
if score > 0.5:
    label = "positive"
elif score == 0.5:
    label = "neutral"
else:
    label = "negative"

# comparisons: ==  !=  >  <  >=  <=
# combining:   and  or  not
```

## Loops
```python
for word in ["i", "love", "nlp"]:
    print(word)

for i in range(3):              # 0, 1, 2
    print(i)

while count > 0:
    count -= 1

for i, word in enumerate(words):   # position and value together
    print(i, word)
```

## Strings
```python
s = "  Hello, World!  "
s.lower()             # "  hello, world!  "
s.strip()             # "Hello, World!"
s.replace("!", "")    # removes every "!"
s.split()             # ["Hello,", "World!"]   (tokenizing)
" ".join(["a", "b"])  # "a b"
"lo" in s             # True
s[0], s[-1], s[2:5]   # first character, last character, a slice
s[::-1]               # reversed

import string
string.punctuation    # all punctuation characters: !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~
```

## Lists
```python
tokens = ["the", "cat", "sat"]
tokens.append("down")      # add to the end
tokens.remove("the")       # remove an item
len(tokens)                # number of items
sorted(tokens)             # sorted copy
tokens[1:3]                # slice

[t.upper() for t in tokens]          # list comprehension
[t for t in tokens if len(t) > 3]    # with a condition
```

## Sets
```python
vocab = set("the cat sat on the mat".split())   # unique words only
len(vocab)                                       # vocabulary size
"cat" in vocab                                   # fast membership check
```

## Dictionaries
```python
freq = {"cat": 2, "sat": 1}
freq["cat"]               # 2
freq["mat"] = 1           # add or update a key
freq.get("dog", 0)        # 0, because "dog" isn't a key
for word, c in freq.items():
    print(word, c)

# The word-counting pattern
freq = {}
for w in text.split():
    freq[w] = freq.get(w, 0) + 1

# Most frequent words first
sorted(freq, key=freq.get, reverse=True)[:5]

# The shortcut
from collections import Counter
Counter(text.split()).most_common(5)
```

## Functions
```python
def clean_text(text):
    """Lowercase the text and remove punctuation."""
    text = text.lower()
    for p in string.punctuation:
        text = text.replace(p, "")
    return text.strip()

def shout(text, times=1):          # times has a default value
    return (text.upper() + "!") * times

square = lambda x: x * x           # a one-line function
```

## NumPy
```python
import numpy as np
a = np.array([1, 2, 3])
a * 2                   # array([2, 4, 6]), applied to every element
a.mean(), a.sum(), a.shape
```

## pandas
```python
import pandas as pd
df = pd.read_csv("data.csv")              # or pd.DataFrame({...})
df.head(), df.shape, df.columns
df["text"]                                # one column
df["clean"] = df["text"].apply(clean_text) # run a function on every row
df[df["label"] == "spam"]                 # keep matching rows
df["label"].value_counts()                # count each category
df.groupby("label")["length"].mean()      # average per group
```

## Matplotlib
```python
import matplotlib.pyplot as plt
plt.bar(["a", "b", "c"], [5, 3, 1])
plt.title("Top words")
plt.xlabel("word")
plt.ylabel("count")
plt.show()

df["label"].value_counts().plot(kind="bar")   # plotting straight from pandas
```

## Common errors and what they mean

| Error | What it usually means |
|-------|-----------------------|
| `NameError` | The variable doesn't exist yet. Run the earlier cells, or check the spelling. |
| `IndentationError` | The spacing is off after an `if`, `for` or `def` line. |
| `SyntaxError` | Something is missing: a colon, a bracket or a quote. |
| `TypeError` | You're mixing types, like `"3" + 4`. Convert first: `int("3") + 4`. |
| `KeyError` | That key isn't in the dictionary. Use `.get(key, default)` instead. |
| `IndexError` | The position is past the end of the list. Check `len()`. |
