# 1. What is Machine Learning?

[Home](../../README.md) > [Week 2](../README.md) > What is Machine Learning?

Week 2, Topic 1 of 5 | Prerequisites: [Week 1](../../Week_1_Python_Basics/README.md) | Time: about 1.5 hours | Learn notebook: Sections 0 and 1

---

## Why this topic

In Week 1 you told the computer exactly what to do: "if the word is in this list, add one to the score". That's traditional programming. You write the rules, the computer follows them.

Machine learning turns this around. You give the computer examples along with the correct answers, and it works out the rules itself. This matters for language because the rules are too many and too subtle to write by hand. Nobody could list every way of saying something positive. But given a few thousand reviews already labelled positive or negative, a model can learn the patterns on its own.

Everything else in this project, up to and including the LLMs in Week 4, builds on the ideas in this topic.

## The ideas, briefly

**Supervised learning.** This is the kind of machine learning we'll use. Every training example comes with the correct answer, so the model learns under "supervision". Spam detection, sentiment analysis and topic classification are all supervised problems.

**Features and labels.**
- The **features** are what the model looks at: the numbers that describe each example. For an SMS message they could be the number of exclamation marks, whether it contains "free", or (as we'll see in Topic 3) counts of every word.
- The **label** is the answer we want the model to predict: `spam` or `ham`, `pos` or `neg`.

By convention, features are stored in `X` (a table, one row per example) and labels in `y` (one value per example).

**Classification and regression.** When the label is a category (spam/ham, positive/negative), the task is called **classification**. When it's a number (a house price, a rating out of 10), it's called **regression**. Everything this week is classification.

**Training.** Training means showing the model the examples and letting it adjust its internal settings until its predictions match the labels as well as possible. In scikit-learn this is a single line: `model.fit(X, y)`. Afterwards, `model.predict(X_new)` gives predictions for new examples.

**Training set and test set.** If you test a model on the same examples it learned from, you'll get a flattering score that means very little. It's like a student who has memorised last year's exam answers. So we always split the data:
- the **training set** (usually 70 to 80%) is what the model learns from
- the **test set** (the rest) is kept hidden during training and used only at the end, to see how the model does on examples it has never seen

The test score is the honest estimate of how the model will do in real use.

**Overfitting.** A model that is too flexible can learn the training data *too* well. It memorises the noise and quirks of those particular examples instead of the general pattern. It then scores very highly on the training set and much worse on the test set. The opposite problem, **underfitting**, is when the model is too simple to capture the pattern at all and does badly on both. A good model sits in between. Comparing training and test scores is the simplest way to spot overfitting.

## How this connects to NLP

The plan for the rest of the week follows directly from this:
1. turn each message into **features** (Topics 2 and 3)
2. **train** a model on the training set (Topic 4)
3. **evaluate** it honestly on the test set (Topic 5)

---

## Resources

**Videos:**
- [A Gentle Introduction to Machine Learning, by StatQuest](https://www.youtube.com/watch?v=Gv9_4yMHFhI). A short, clear explanation of training data, testing data and why we need both.
- [Machine Learning Fundamentals: Bias and Variance, by StatQuest](https://www.youtube.com/watch?v=EuBBz3bI-aA). Explains overfitting and underfitting with a simple picture.

**Interactive:**
- [The Bias Variance Tradeoff, by MLU-Explain](https://mlu-explain.github.io/bias-variance). A visual, scrollable explanation of overfitting. Worth a look if the video didn't fully click.

**For practice:** the first few lessons of [Kaggle Learn: Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning), which walk through `fit` and `predict` on a simple dataset.

**For reference:** [scikit-learn's `train_test_split`](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html).

**In the Learn notebook:** Sections 0 and 1.

---

## The scikit-learn pattern

Almost every model in scikit-learn is used in exactly the same way, so once you know this you can try any of them:

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

model = LogisticRegression()        # 1. create
model.fit(X_train, y_train)         # 2. train on the training set
y_pred = model.predict(X_test)      # 3. predict on the test set
model.score(X_test, y_test)         # 4. accuracy on the test set
```

`random_state` just fixes how the data is shuffled, so you get the same split each time you run the code.

---

## Check yourself

- In your own words, how is machine learning different from the rule-based approach you used in Week 1?
- For a spam filter, what could the features be, and what is the label?
- Why can't we judge a model on the same data it was trained on?
- A model gets 99% accuracy on its training set and 70% on its test set. What has probably happened?

---

[Week 2 overview](../README.md) | [Next: Text preprocessing](../02-Text-Preprocessing/README.md)
