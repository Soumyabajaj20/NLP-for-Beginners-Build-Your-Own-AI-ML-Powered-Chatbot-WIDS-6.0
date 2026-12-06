# 3. Strings and Text Processing

[Home](../../README.md) > [Week 1](../README.md) > Strings and Text Processing

Week 1, Topic 3 of 6 | Prerequisites: [Python fundamentals](../02-Python-Fundamentals/README.md) | Time: 1 to 1.5 hours | Learn notebook: Section 3

---

## Why this topic

Text is the raw material of NLP, and in Python text is stored as a **string**. Before any model can learn from text, the text has to be cleaned up: made lowercase, stripped of extra spaces and punctuation, and split into individual words. This step is called **preprocessing**, and in real projects it often takes more time than building the model itself. If you get comfortable with strings now, you'll find the rest of the project much easier.

## The ideas, briefly

**What a string is.** A string is a sequence of characters inside quotes: `"Hello"` or `'Hello'`. Each character has a position, called its **index**, starting from 0.

**Indexing and slicing.** `text[0]` gives the first character and `text[-1]` gives the last. `text[0:5]` gives the characters from position 0 up to (but not including) position 5. `text[::-1]` reverses the string.

**String methods.** Strings come with built-in functions, called methods, that you call with a dot:

| Method | What it does | Example | Result |
|--------|--------------|---------|--------|
| `lower()` | makes everything lowercase | `"NLP".lower()` | `"nlp"` |
| `upper()` | makes everything uppercase | `"nlp".upper()` | `"NLP"` |
| `strip()` | removes spaces at the start and end | `"  hi  ".strip()` | `"hi"` |
| `replace(a, b)` | replaces every `a` with `b` | `"a-b".replace("-", " ")` | `"a b"` |
| `split()` | breaks text into a list of words | `"a b c".split()` | `["a", "b", "c"]` |
| `join(list)` | glues a list of words back together | `" ".join(["a", "b"])` | `"a b"` |
| `count(x)` | counts how many times `x` appears | `"banana".count("a")` | `3` |

**Checking for a word.** `"free" in message` returns `True` if the word "free" appears anywhere in the message. Very simple spam filters work this way.

**Tokenization.** Splitting text into smaller pieces (usually words) is called tokenization, and each piece is a **token**. `split()` is the simplest possible tokenizer: it just splits on spaces. It isn't perfect, since "great!" and "great" end up as different tokens, which is why we remove punctuation first.

## How this connects to NLP

Here's what cleaning and tokenizing a spam message looks like:

```
"  WIN a FREE iPhone NOW!!!  "
        lower(), strip(), remove punctuation
"win a free iphone now"
        split()
["win", "a", "free", "iphone", "now"]
```

That final list of tokens is what a model actually works with. Every NLP system, from a spam filter to GPT, starts with some version of this. Next week you'll use a library called NLTK for smarter tokenization, and in Week 3 we'll look at how GPT splits words into even smaller sub-word pieces.

---

## Resources

**Read these carefully.** This is the most important topic of the week for NLP.
- [W3Schools: Strings](https://www.w3schools.com/python/python_strings.asp). Also go through the sub-pages on slicing, modifying, concatenating and formatting strings.
- [W3Schools: String Methods](https://www.w3schools.com/python/python_strings_methods.asp). You don't need to memorise all of them. Focus on `lower`, `split`, `replace`, `strip`, `join`, `count` and `find`.

**Video:**
- The second half of [Mosh's Python in 1 Hour](https://www.youtube.com/watch?v=kqtD5dpn9C8) covers strings and string methods.

**In the Learn notebook:** Section 3. The exercise with the spam message is a small version of what real spam filters do.

---

## Check yourself

- How would you turn `"  Hello, World!!  "` into `"hello world"`?
- Can you split a sentence into a list of words and count how many words it has?
- What does tokenization mean? Explain it in one sentence.
- How would you get the first three and the last three characters of a word using slicing?

---

[Previous: Python fundamentals](../02-Python-Fundamentals/README.md) | [Week 1 overview](../README.md) | [Next: Lists, dictionaries and sets](../04-Lists-Dictionaries-Sets/README.md)
