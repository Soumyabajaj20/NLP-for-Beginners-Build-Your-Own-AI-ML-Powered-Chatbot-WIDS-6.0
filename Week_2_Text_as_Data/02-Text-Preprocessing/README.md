# 2. Text Preprocessing

[Home](../../README.md) > [Week 2](../README.md) > Text Preprocessing

Week 2, Topic 2 of 5 | Prerequisites: [What is machine learning?](../01-What-is-Machine-Learning/README.md) | Time: about 1.5 hours | Learn notebook: Sections 2 and 3

---

## Why this topic

To a computer, "Movie", "movie", "movies" and "movie!!!" are four completely different strings. If we feed raw text to a model, it has to learn about each of them separately, and it wastes effort on things like punctuation and numbers that usually don't help. Preprocessing cleans and standardises the text first, so that the model sees fewer, more meaningful words.

You already did a simple version of this in Week 1 with `lower()`, `replace()` and `split()`. This week we use proper tools for it.

## The ideas, briefly

**Regular expressions (regex).** A regex is a small pattern that describes a set of strings. Instead of replacing characters one at a time, you describe what to match and Python finds every match. Python's `re` module has two functions you'll use most:

- `re.findall(pattern, text)` returns a list of every match
- `re.sub(pattern, replacement, text)` replaces every match

The building blocks you need for now:

| Pattern | Matches | Example |
|---------|---------|---------|
| `\d` | any digit | `re.findall(r"\d+", "call 0800 now")` gives `['0800']` |
| `\w` | any letter, digit or underscore | |
| `\s` | any whitespace (space, tab, newline) | |
| `[abc]` | any one of a, b or c | |
| `[a-z]` | any lowercase letter | |
| `[^a-z]` | any character that is *not* a lowercase letter | |
| `+` | one or more of the previous item | `\d+` means "one or more digits" |
| `*` | zero or more of the previous item | |

The most common cleaning step in this project is:
```python
re.sub(r"[^a-z\s]", " ", text.lower())
```
which reads as: "lowercase the text, then replace anything that is not a lowercase letter or whitespace with a space". Write regex patterns as `r"..."` strings so that Python leaves the backslashes alone.

**Tokenization.** In Week 1, `split()` was our tokenizer. It only splits on spaces, so "great!" stays attached to its punctuation. NLTK's `word_tokenize` splits punctuation off and handles contractions: "Don't" becomes `["Do", "n't"]`.

**Stopwords.** Very common words like "the", "is" and "and" appear in almost every text and usually carry little meaning, so we often remove them. NLTK has a standard English list of about 200. Be careful though: it includes "not" and "no", which matter a lot for sentiment. Preprocessing choices always depend on the task.

**Stemming.** A stemmer chops words down to a rough root by cutting off common endings using simple rules. The Porter stemmer turns "running" and "runs" into "run". It's fast but crude, and the result isn't always a real word: "studies" becomes "studi".

**Lemmatization.** A lemmatizer looks words up in a dictionary (NLTK uses one called WordNet) and returns the proper base form, called the **lemma**: "studies" becomes "study", "mice" becomes "mouse". It's slower but gives real words. By default NLTK's lemmatizer treats every word as a noun, so it leaves verbs like "running" unchanged unless you tell it the part of speech.

Both stemming and lemmatization do the same job: group different forms of a word together so the model treats them as one.

## How this connects to NLP

Here is what preprocessing does to an SMS message:

```
"WINNER!! You've won a FREE prize. Call 0800 now!"
        lowercase, regex: keep only letters
"winner   you ve won a free prize  call      now "
        word_tokenize, remove stopwords and 1-letter tokens
["winner", "free", "prize", "call"]
        stem
"winner free prize call"
```

Notice how much was thrown away and how much was kept. Whether that's a good trade depends on the task: for spam detection, numbers and capital letters might actually be useful signals. It's always worth checking what your preprocessing does to a few real examples.

---

## Resources

**Reading (pick what you need):**
- [W3Schools: Python RegEx](https://www.w3schools.com/python/python_regex.asp). A short, beginner-friendly introduction with examples.
- [Regular Expression HOWTO](https://docs.python.org/3/howto/regex.html), from the official Python documentation. More detailed; read the first sections on simple patterns.
- [Natural Language Processing with Python, Chapter 3: Processing Raw Text](https://www.nltk.org/book/ch03.html), the free NLTK book. Sections 3.4 to 3.7 cover regex, stemming, lemmatization and tokenization.

**Practice:**
- [regex101](https://regex101.com/). Paste in some text, type a pattern and see what matches, with an explanation of every part. Choose the Python "flavor" on the left.

**In the Learn notebook:** Sections 2 and 3.

---

## Stemming or lemmatization?

| | Stemming | Lemmatization |
|---|----------|---------------|
| How it works | cuts off word endings using rules | looks the word up in a dictionary |
| Output | may not be a real word ("studi") | always a real word ("study") |
| Speed | very fast | slower |
| NLTK | `PorterStemmer().stem(word)` | `WordNetLemmatizer().lemmatize(word)` |

For classifiers like the ones this week, both work about equally well. The assignment uses stemming. The Learn notebook uses lemmatization, so you'll have seen both.

---

## Check yourself

- Write a regex that finds all the numbers in a string, and one that removes everything except letters and spaces.
- What does `word_tokenize` do better than `split()`?
- Why might removing stopwords be a bad idea for sentiment analysis? Give an example.
- What would a stemmer and a lemmatizer each do to the word "studies"?

---

[Previous: What is machine learning?](../01-What-is-Machine-Learning/README.md) | [Week 2 overview](../README.md) | [Next: Bag-of-Words and TF-IDF](../03-Bag-of-Words-and-TF-IDF/README.md)
