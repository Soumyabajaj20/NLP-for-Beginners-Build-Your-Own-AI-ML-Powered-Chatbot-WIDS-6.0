# 4. Classifiers

[Home](../../README.md) > [Week 2](../README.md) > Classifiers

Week 2, Topic 4 of 5 | Prerequisites: [Bag-of-Words and TF-IDF](../03-Bag-of-Words-and-TF-IDF/README.md) | Time: about 1.5 hours | Learn notebook: Sections 6, 7 and 8

---

## Why this topic

Now that every document is a vector of numbers, we can finally train a model. A **classifier** is a model that predicts a category: spam or ham, positive or negative. This topic covers two classic classifiers for text. They are decades old, but they train in under a second, are easy to understand, and are still the first thing people try on a new text problem. Whatever fancier model you try later, these are the baseline it has to beat.

## The ideas, briefly

**Naive Bayes.** Naive Bayes is built on probabilities. During training, it learns two things from the data:
- how common each class is overall (for example, about 13% of SMS messages are spam)
- for each word, how likely that word is to appear in each class ("prize" turns up far more often in spam than in normal messages)

To classify a new message, it starts from how common each class is, then goes word by word, multiplying in how likely each word is under each class. Whichever class ends up with the higher score wins.

It's called **naive** because it assumes every word is independent of every other word, as if "free" and "prize" had nothing to do with each other. That's clearly not true, but in practice the model works very well on text anyway. The version for word counts and TF-IDF is called **Multinomial Naive Bayes** (`MultinomialNB` in scikit-learn).

**Logistic Regression.** Logistic Regression learns a **weight** for every word in the vocabulary. To classify a message, it multiplies each word's TF-IDF value by its weight and adds everything up. A large total pushes the prediction towards one class, a large negative total towards the other. The total is then squashed into a probability between 0 and 1 by an S-shaped curve called the sigmoid. Training means finding the weights that make the predictions match the labels as closely as possible.

Despite its name, Logistic Regression is a classification model, not a regression model. The name is historical.

The nice thing about it is that you can look inside. Words with large positive weights push towards one class, words with large negative weights towards the other. Printing the top words is a quick way to check that the model has learned something sensible, and sometimes to discover it has learned something silly, like a person's name that happened to appear in a lot of positive reviews.

**The workflow.** Every text classification task in this project follows the same steps:

1. preprocess the text
2. split into training and test sets
3. fit the vectorizer on the training text, transform both sets
4. fit the classifier on the training vectors
5. predict on the test vectors and evaluate (Topic 5)

**Using the model on new text.** New text has to go through exactly the same steps as the training data: the same preprocessing function and the same fitted vectorizer, using `transform`, never `fit_transform`. Then call `model.predict`.

## How this connects to NLP

In Week 1 your sentiment analyser used about 30 words you chose by hand. The Logistic Regression model in the Learn notebook learns a weight for nearly 20,000 words from the data, without a single word list written by hand. That shift, from hand-written rules to rules learned from data, is the main idea of this week. In Week 4 you'll meet models that take it much further.

---

## Resources

**Videos:**
- [Naive Bayes, Clearly Explained, by StatQuest](https://www.youtube.com/watch?v=O2L2Uv9pdDA). Uses spam detection as the running example, so it lines up well with the assignment.
- [Logistic Regression, by StatQuest](https://www.youtube.com/watch?v=yIYKR4sgzI8). The main ideas in about 9 minutes. You don't need the follow-up videos on coefficients and maximum likelihood.

**Reading:**
- [scikit-learn user guide: Naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html). The section on Multinomial Naive Bayes mentions text classification directly.
- The "Training a classifier" section of [scikit-learn: Working with Text Data](https://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html).

**In the Learn notebook:** Sections 6, 7 and 8.

---

## The code in a few lines

```python
from sklearn.naive_bayes import MultinomialNB
from sklearn.linear_model import LogisticRegression

nb_model = MultinomialNB()
nb_model.fit(X_train_vec, y_train)
y_pred = nb_model.predict(X_test_vec)

lr_model = LogisticRegression(max_iter=1000)    # max_iter gives it enough steps to finish training
lr_model.fit(X_train_vec, y_train)

# Looking inside Logistic Regression
words = vectorizer.get_feature_names_out()
weights = lr_model.coef_[0]                     # one weight per word, for the second class
```

scikit-learn sorts class names alphabetically, so with labels `ham` and `spam`, `spam` is the second class (`lr_model.classes_` shows the order). Large positive weights in `coef_[0]` push towards that second class.

---

## Check yourself

- What two things does Naive Bayes learn from the training data?
- Why is Naive Bayes called "naive"?
- What does Logistic Regression learn for each word, and how does it use those to make a prediction?
- Why is it useful to look at the words with the largest weights?
- List the five steps of the text classification workflow.

---

[Previous: Bag-of-Words and TF-IDF](../03-Bag-of-Words-and-TF-IDF/README.md) | [Week 2 overview](../README.md) | [Next: Evaluating a model](../05-Evaluating-a-Model/README.md)
