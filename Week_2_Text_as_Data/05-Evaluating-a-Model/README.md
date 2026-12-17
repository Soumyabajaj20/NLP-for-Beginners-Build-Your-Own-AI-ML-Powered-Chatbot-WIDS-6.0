# 5. Evaluating a Model

[Home](../../README.md) > [Week 2](../README.md) > Evaluating a Model

Week 2, Topic 5 of 5 | Prerequisites: [Classifiers](../04-Classifiers/README.md) | Time: about 1 hour | Learn notebook: Sections 9 and 10

---

## Why this topic

Training a model takes one line of code. Knowing whether it's actually any good takes more thought. A single accuracy score can hide serious problems, and a model that looks great on paper can be useless in practice. This topic gives you the tools to judge a model honestly, which you'll need for the assignment, the midterm and the final project.

## The ideas, briefly

**Accuracy** is the fraction of predictions that are correct. It's easy to understand, but it can be very misleading when one class is much more common than the other.

Say 95 out of 100 messages are normal and 5 are spam. A "model" that labels every single message as normal gets 95% accuracy while catching no spam at all. The SMS dataset in the assignment is like this: only about 13% of the messages are spam. This situation is called **class imbalance**, and it's very common in real data (fraud, rare diseases, spam).

**The confusion matrix** shows exactly what kinds of mistakes a model makes. For a spam filter, with spam as the class we care about ("positive"):

| | predicted ham | predicted spam |
|---|---|---|
| **actually ham** | true negative (TN) | false positive (FP): a real message sent to the spam folder |
| **actually spam** | false negative (FN): spam that reached the inbox | true positive (TP) |

The correct predictions are on the diagonal. Everything off the diagonal is a mistake, and the two kinds of mistake usually don't cost the same. Losing an important real message to the spam folder is arguably worse than seeing one extra spam message.

**Precision** answers: *of all the messages the model flagged as spam, how many really were spam?*
precision = TP / (TP + FP). High precision means few false alarms.

**Recall** answers: *of all the messages that really were spam, how many did the model catch?*
recall = TP / (TP + FN). High recall means little spam slips through.

There's usually a trade-off: a model that flags more messages catches more spam (higher recall) but also flags more real messages by mistake (lower precision).

**F1 score** combines precision and recall into one number (their harmonic mean). It's only high when *both* are reasonably high, which makes it a much better single summary than accuracy when the classes are imbalanced.

**Spotting overfitting.** Compare the model's score on the training set with its score on the test set. A small gap is normal. A big gap (say 99% on training and 80% on test) means the model has memorised its training data rather than learning general patterns.

## How this connects to NLP

Every model from here on, including your midterm classifier and your final chatbot, needs to be evaluated honestly. For classifiers, the habit to build is simple: always look at the confusion matrix and the per-class precision and recall, not just accuracy. Then look at a few examples the model got wrong. Reading the mistakes usually tells you more than the numbers do.

---

## Resources

**Video:**
- [Machine Learning Fundamentals: The Confusion Matrix, by StatQuest](https://www.youtube.com/watch?v=Kdsp6soqA7o)

**Reading:**
- [Classification: Accuracy, recall, precision, and related metrics](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall), from Google's Machine Learning Crash Course. It uses spam filtering as its example, so it matches the assignment closely.

**In the Learn notebook:** Sections 9 and 10.

---

## The code in a few lines

```python
from sklearn.metrics import (accuracy_score, confusion_matrix, ConfusionMatrixDisplay,
                             precision_score, recall_score, f1_score, classification_report)

accuracy_score(y_test, y_pred)

cm = confusion_matrix(y_test, y_pred, labels=["ham", "spam"])
ConfusionMatrixDisplay(cm, display_labels=["ham", "spam"]).plot()

precision_score(y_test, y_pred, pos_label="spam")    # pos_label = the class you care about
recall_score(y_test, y_pred, pos_label="spam")
f1_score(y_test, y_pred, pos_label="spam")

print(classification_report(y_test, y_pred))         # all of the above for every class

model.score(X_train_vec, y_train), model.score(X_test_vec, y_test)   # check for overfitting
```

---

## Check yourself

- Why can a model with 95% accuracy still be useless? Give an example.
- In a confusion matrix for a spam filter, what is a false positive and what is a false negative?
- Explain precision and recall in your own words, without formulas.
- For a spam filter, would you rather have high precision or high recall? Why?
- How would you check whether a model is overfitting?

That's the end of the Week 2 topics. Next, do the [assignment](../README.md#assignment-build-a-spam-detector).

---

[Previous: Classifiers](../04-Classifiers/README.md) | [Week 2 overview](../README.md)
