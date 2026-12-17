# Week 2 Cheat Sheet: Regex, NLTK and scikit-learn

[Home](../README.md) > [Week 2](README.md) > Cheat Sheet

A one-page reference for the code we use in Week 2. For basic Python, see the [Week 1 cheat sheet](../Week_1_Python_Basics/Python_Cheatsheet.md).

---

## Regular expressions
```python
import re

re.findall(r"\d+", "call 0800 or 0900")        # ['0800', '0900']  every match
re.sub(r"\d+", "<NUM>", "call 0800 now")       # 'call <NUM> now'   replace every match
re.sub(r"[^a-z\s]", " ", text.lower())         # keep only lowercase letters and whitespace
re.search(r"free", text)                       # first match, or None if there isn't one
```

| Pattern | Means |
|---------|-------|
| `\d` `\w` `\s` | a digit / a letter, digit or underscore / whitespace |
| `[abc]` `[a-z]` | one of these characters / any lowercase letter |
| `[^a-z]` | any character that is NOT a lowercase letter |
| `+` `*` `?` | one or more / zero or more / zero or one of the previous item |
| `{2,}` | two or more of the previous item |
| `.` | any single character |
| `\.` | a literal full stop (escape special characters with `\`) |

## NLTK
```python
import nltk
for pkg in ["punkt", "punkt_tab", "stopwords", "wordnet", "omw-1.4"]:
    nltk.download(pkg, quiet=True)             # once per Colab session

from nltk import word_tokenize
word_tokenize("Don't stop!")                   # ['Do', "n't", 'stop', '!']

from nltk.corpus import stopwords
STOPWORDS = set(stopwords.words("english"))    # about 200 common English words

from nltk.stem import PorterStemmer, WordNetLemmatizer
PorterStemmer().stem("studies")                # 'studi'
WordNetLemmatizer().lemmatize("studies")       # 'study'
WordNetLemmatizer().lemmatize("running", pos="v")   # 'run'  (v = verb, a = adjective)
```

## A typical preprocessing function
```python
def preprocess(text):
    text = re.sub(r"[^a-z\s]", " ", text.lower())
    tokens = word_tokenize(text)
    tokens = [t for t in tokens if t not in STOPWORDS and len(t) > 1]
    tokens = [stemmer.stem(t) for t in tokens]
    return " ".join(tokens)

df["clean"] = df["text"].apply(preprocess)
```

## Train and test split
```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    df["clean"], df["label"], test_size=0.2, random_state=42, stratify=df["label"])
```

## Vectorizing text
```python
from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer

vectorizer = TfidfVectorizer()                 # options: ngram_range=(1, 2), min_df=2, stop_words="english"
X_train_vec = vectorizer.fit_transform(X_train)   # fit on training text ONLY
X_test_vec = vectorizer.transform(X_test)         # transform, never fit, the test text

vectorizer.get_feature_names_out()             # vocabulary, in column order
X_train_vec.shape                              # (documents, vocabulary size)
X_small.toarray()                              # sparse matrix to normal table (small data only)
```

## Training and predicting
```python
from sklearn.naive_bayes import MultinomialNB
from sklearn.linear_model import LogisticRegression

model = MultinomialNB()                        # or LogisticRegression(max_iter=1000)
model.fit(X_train_vec, y_train)
y_pred = model.predict(X_test_vec)
model.classes_                                 # class names, in alphabetical order

# Top words of a Logistic Regression model
import numpy as np
words = vectorizer.get_feature_names_out()
order = np.argsort(model.coef_[0])             # smallest weight first
words[order[-10:][::-1]]                       # 10 words pushing most towards model.classes_[1]
words[order[:10]]                              # 10 words pushing most towards model.classes_[0]
```

## Evaluating
```python
from sklearn.metrics import (accuracy_score, confusion_matrix, ConfusionMatrixDisplay,
                             precision_score, recall_score, f1_score, classification_report)

accuracy_score(y_test, y_pred)
cm = confusion_matrix(y_test, y_pred, labels=["ham", "spam"])     # rows = actual, columns = predicted
ConfusionMatrixDisplay(cm, display_labels=["ham", "spam"]).plot()
precision_score(y_test, y_pred, pos_label="spam")
recall_score(y_test, y_pred, pos_label="spam")
f1_score(y_test, y_pred, pos_label="spam")
print(classification_report(y_test, y_pred))
```

| Measure | Question it answers |
|---------|---------------------|
| Accuracy | What fraction of all predictions were right? |
| Precision | Of everything flagged as spam, how much really was spam? TP / (TP + FP) |
| Recall | Of all the real spam, how much did we catch? TP / (TP + FN) |
| F1 | A balance of precision and recall. Better than accuracy for imbalanced data. |

## Predicting on new text
```python
def predict(text):
    vec = vectorizer.transform([preprocess(text)])   # same preprocessing, same vectorizer
    return model.predict(vec)[0]
```

## Common errors and what they mean

| Error | What it usually means |
|-------|-----------------------|
| `LookupError: Resource punkt not found` | Run the `nltk.download(...)` cell first. |
| `ValueError: Found input variables with inconsistent numbers of samples` | `X` and `y` have different lengths. Check that both come from the same split. |
| `ValueError: X has 5000 features, but ... is expecting 7000` | You called `fit_transform` on the test set. Use `transform`. |
| `ValueError: empty vocabulary` | Preprocessing removed every word. Print a few cleaned examples to check. |
| `ConvergenceWarning` from LogisticRegression | It needs more steps: use `LogisticRegression(max_iter=1000)`. |
| `UndefinedMetricWarning` | The model never predicted one of the classes, so precision for it is undefined. Look at the confusion matrix. |
