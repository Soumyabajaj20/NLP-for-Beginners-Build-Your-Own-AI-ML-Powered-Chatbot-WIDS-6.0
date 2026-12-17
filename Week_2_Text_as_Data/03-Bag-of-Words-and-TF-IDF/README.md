# 3. Bag-of-Words and TF-IDF

[Home](../../README.md) > [Week 2](../README.md) > Bag-of-Words and TF-IDF

Week 2, Topic 3 of 5 | Prerequisites: [Text preprocessing](../02-Text-Preprocessing/README.md) | Time: about 1.5 hours | Learn notebook: Sections 4 and 5

---

## Why this topic

Machine learning models only understand numbers. Before a model can learn anything from a review or a message, every piece of text has to become a list of numbers of the same length. This step is called **vectorization**, and the list of numbers is called a **vector**. It's the most important idea of the week, and it comes back in a more powerful form in Week 3.

## The ideas, briefly

**Bag-of-Words (BoW).** The simplest way to vectorize text:

1. Go through all the documents and build a **vocabulary**: the list of every unique word.
2. Represent each document as a row of numbers, one column per vocabulary word, where each number is how many times that word appears in the document.

For these three documents:
```
"the movie was brilliant"
"the movie was terrible"
"great acting great story"
```
the vocabulary is `acting, brilliant, great, movie, story, terrible, the, was`, and the counts are:

| | acting | brilliant | great | movie | story | terrible | the | was |
|---|---|---|---|---|---|---|---|---|
| doc 1 | 0 | 1 | 0 | 1 | 0 | 0 | 1 | 1 |
| doc 2 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 1 |
| doc 3 | 1 | 0 | 2 | 0 | 1 | 0 | 0 | 0 |

It's called a "bag" of words because the order is thrown away, as if you'd cut the words out and shaken them in a bag. Only which words appear, and how often, is kept. This is the Week 1 word-counting dictionary, done for every document with a shared vocabulary.

**Sparse matrices.** A real dataset might have 20,000 vocabulary words, while each message uses maybe 15 of them. So almost every number in the table is 0. scikit-learn stores the table as a **sparse matrix**, which only remembers the non-zero entries. You don't need to do anything special with it. Just don't call `.toarray()` on a large one, or it will try to build the full table in memory.

**n-grams.** Plain BoW counts single words, called **unigrams**. You can also count pairs of neighbouring words (**bigrams**) like "not good", or triples (**trigrams**). This gives the model a little bit of word order back, at the cost of a much bigger vocabulary. In scikit-learn: `CountVectorizer(ngram_range=(1, 2))`.

**TF-IDF.** Raw counts have a problem: the most frequent words are often the least informative. In movie reviews, "film" and "movie" appear everywhere, so they say nothing about whether a review is positive. **TF-IDF** (Term Frequency, Inverse Document Frequency) reweights the counts:

- **Term frequency (TF):** how often the word appears in this document. More often means more important *to this document*.
- **Inverse document frequency (IDF):** based on how many documents contain the word at all. The rarer the word across the whole dataset, the higher its IDF.

The TF-IDF score is roughly TF multiplied by IDF. A word scores high when it's common in this document but rare elsewhere. Words that appear in every document score close to zero. In the example above, "brilliant" gets a higher score in doc 1 than "the", "movie" or "was", because those three also appear in doc 2.

**fit and transform.** A vectorizer has two steps:
- `fit` learns the vocabulary (and, for TF-IDF, the IDF weights) from some text
- `transform` turns text into vectors using what was learned

`fit_transform` does both at once. The important rule: **fit only on the training data**, then use `transform` for the test data and any new text. If the vectorizer learned from the test set, information about the test data would leak into training, and your test score would look better than it really is. Words that weren't in the training vocabulary are simply ignored at `transform` time.

## How this connects to NLP

Once every message is a row of numbers, any machine learning model can learn from it, which is what Topic 4 is about. Bag-of-Words and TF-IDF have real limits, though. They don't know that "good" and "great" mean similar things, and they ignore word order, so "the dog bit the man" and "the man bit the dog" look identical. Week 3 fixes the first problem with word embeddings, and the Transformers behind modern LLMs fix both.

---

## Resources

**Videos (watch both, about 15 minutes total):**
- [Bag of Words, Clearly Explained, by StatQuest](https://www.youtube.com/watch?v=UFtXy0KRxVI)
- [TF-IDF, Clearly Explained, by StatQuest](https://www.youtube.com/watch?v=OymqCnh-uqc)

**Reading:**
- [scikit-learn: Working with Text Data](https://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html). The official tutorial. The sections on extracting features and TF-IDF match this topic.
- [scikit-learn user guide: Text feature extraction](https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction). A more detailed reference on `CountVectorizer` and `TfidfVectorizer`, including n-grams.

**In the Learn notebook:** Sections 4 and 5.

---

## The code in a few lines

```python
from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer

vectorizer = TfidfVectorizer()                      # or CountVectorizer()
X_train_vec = vectorizer.fit_transform(X_train)     # learn vocabulary from training text, then vectorize it
X_test_vec  = vectorizer.transform(X_test)          # vectorize test text with the same vocabulary

vectorizer.get_feature_names_out()                  # the vocabulary words, in column order
X_train_vec.shape                                   # (number of documents, vocabulary size)
```

Useful options: `ngram_range=(1, 2)` adds bigrams, `min_df=2` ignores words that appear in fewer than 2 documents, and `stop_words="english"` removes scikit-learn's own stopword list.

---

## Check yourself

- Write out the Bag-of-Words vectors for "I love NLP" and "I love love pizza" by hand.
- Why does Bag-of-Words produce sparse matrices?
- In TF-IDF, which gets the higher score: a word that appears in every document, or one that appears in only a few? Why?
- Why must the vectorizer be fitted on the training set only?
- Give two sentences with different meanings that look the same to Bag-of-Words.

---

[Previous: Text preprocessing](../02-Text-Preprocessing/README.md) | [Week 2 overview](../README.md) | [Next: Classifiers](../04-Classifiers/README.md)
