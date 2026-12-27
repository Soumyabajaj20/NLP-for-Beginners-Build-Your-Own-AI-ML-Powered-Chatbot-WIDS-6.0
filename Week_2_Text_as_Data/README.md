# Week 2: Text as Data and Classical Machine Learning

[Home](../README.md) > Week 2 | [Roadmap](../ROADMAP.md)

Last week you built a sentiment analyser by writing the rules yourself: you chose which words count as positive and which count as negative. It worked on simple sentences, but it fell apart quickly ("I expected it to be great, but it was a letdown"). Writing rules by hand for every case just doesn't scale.

This week the computer learns the rules for itself. You'll give it thousands of examples where the answer is already known, and it will work out which words matter. To make that possible, we first need a way to turn text into numbers, because machine learning models can only work with numbers. By the end of the week you'll have trained real classifiers on 2,000 movie reviews and built a spam filter for 5,500 SMS messages that gets close to 97% accuracy.

This week has more new ideas than Week 1, but much less new Python. You'll keep using pandas, functions and list comprehensions, plus two new libraries: **NLTK** for text processing and **scikit-learn** for machine learning. You'll find that scikit-learn does most of the heavy lifting in a few lines. The real skill this week is understanding what those lines are doing.

**Time needed:** around 7 to 9 hours across the week
**Prerequisites:** [Week 1](../Week_1_Python_Basics/README.md), especially strings, dictionaries, functions and pandas

---

## Notebooks for this week

| Notebook | What it's for | Link |
|----------|---------------|------|
| Learn notebook | Explanations, examples and small exercises for every topic below, using 2,000 movie reviews. Work through it alongside the readings. | [Open in Colab](https://colab.research.google.com/github/Soumyabajaj20/NLP-for-Beginners-Build-Your-Own-AI-ML-Powered-Chatbot-WIDS-6.0/blob/main/Week_2_Text_as_Data/Week2_Learn.ipynb) |
| Assignment | Build a spam detector for SMS messages from start to finish. Each question has a check cell that tells you if your answer is correct. | [Open in Colab](https://colab.research.google.com/github/Soumyabajaj20/NLP-for-Beginners-Build-Your-Own-AI-ML-Powered-Chatbot-WIDS-6.0/blob/main/Week_2_Text_as_Data/Week2_Assignment.ipynb) |
| Cheat sheet | A one-page summary of the regex, NLTK and scikit-learn code you'll use this week. | [ML_Cheatsheet.md](ML_Cheatsheet.md) |

As before, after opening a notebook in Colab, go to File > Save a copy in Drive before you start editing. The first cell of each notebook downloads some NLTK data, which takes about half a minute the first time.

---

## Topics

Go through these in order. Each topic folder has a README with a fuller explanation, the videos and readings, and a few questions to check yourself at the end.

### 1. [What is machine learning?](01-What-is-Machine-Learning/README.md)
*About 1.5 hours. Learn notebook: Sections 0 and 1*

Machine learning means learning patterns from examples instead of following hand-written rules. In **supervised learning**, every example comes with the correct answer (its **label**), and the model learns to predict that answer from the example's **features**. You'll see why we always split the data into a **training set** the model learns from and a **test set** we judge it on, and what **overfitting** means: a model that has memorised its training data instead of learning something general. These ideas apply to every model in the rest of the project, including the LLMs in Week 4.

### 2. [Text preprocessing](02-Text-Preprocessing/README.md)
*About 1.5 hours. Learn notebook: Sections 2 and 3*

Real text is messy: capital letters, punctuation, numbers, emojis, different forms of the same word. Preprocessing cleans it up before modelling. You'll learn **regular expressions** for finding and replacing patterns of characters, NLTK's **tokenizer** (smarter than `split()`), its standard **stopword** list, and two ways to reduce words to a base form: **stemming** ("studies" becomes "studi") and **lemmatization** ("studies" becomes "study"). You'll put all of it together into one `preprocess()` function.

### 3. [Bag-of-Words and TF-IDF](03-Bag-of-Words-and-TF-IDF/README.md)
*About 1.5 hours. Learn notebook: Sections 4 and 5*

This is the key idea of the week: how to turn a piece of text into a list of numbers. **Bag-of-Words** builds a vocabulary of every word in the dataset and represents each document by how many times each word appears. It's the word-counting dictionary from Week 1, done for thousands of documents at once. **TF-IDF** improves on raw counts by giving less weight to words that appear everywhere (like "movie" in movie reviews) and more weight to words that are distinctive. scikit-learn does both in one line with `CountVectorizer` and `TfidfVectorizer`.

### 4. [Classifiers](04-Classifiers/README.md)
*About 1.5 hours. Learn notebook: Sections 6, 7 and 8*

Now we train models. **Naive Bayes** learns how likely each word is to appear in each class (for example in spam versus normal messages) and combines those probabilities to make a decision. **Logistic Regression** learns a weight for every word and adds them up. Both are fast, simple and surprisingly strong on text, and Logistic Regression lets you look inside and see which words it thinks matter most. You'll also learn the standard workflow you'll reuse for the midterm: split, vectorize, fit, predict.

### 5. [Evaluating a model](05-Evaluating-a-Model/README.md)
*About 1 hour. Learn notebook: Sections 9 and 10*

A single accuracy number can be very misleading. If 95% of messages are normal, a "model" that calls everything normal gets 95% accuracy while catching no spam at all. This topic covers the **confusion matrix**, which shows exactly which mistakes a model makes, and three measures built from it: **precision**, **recall** and **F1 score**. You'll also learn how to spot overfitting by comparing training and test scores, and how to use a trained model on brand-new text.

---

## Day-by-day plan

As in Week 1, this is only a suggestion.

| Day | What to do | Learn notebook |
|-----|-----------|----------------|
| Day 1 | Topic 1: what machine learning is, train and test sets | Sections 0 and 1 |
| Day 2 | Topic 2: regular expressions and NLTK preprocessing | Sections 2 and 3 |
| Day 3 | Topic 3: Bag-of-Words and TF-IDF | Sections 4 and 5 |
| Day 4 | Topic 4: Naive Bayes and Logistic Regression on the movie reviews | Sections 6, 7 and 8 |
| Day 5 | Topic 5: confusion matrix, precision, recall, F1 | Sections 9 and 10 |
| Day 6 | Go back over anything that didn't click, then start the assignment | Assignment notebook |
| Day 7 | Finish the assignment and submit it | Assignment notebook |

---

## Assignment: Build a spam detector

Open `Week2_Assignment.ipynb`. You'll work with 5,572 real SMS messages, each labelled as normal (`ham`) or `spam`, and go through the full workflow from the Learn notebook on your own:

1. load and explore the data
2. write a preprocessing function with regex, NLTK tokenization, stopword removal and stemming
3. split the data into training and test sets
4. turn the messages into TF-IDF features
5. train a Naive Bayes model
6. evaluate it with a confusion matrix, precision, recall and F1, and compare it to a model that just says "ham" every time
7. train a Logistic Regression model and find the words it considers most "spammy"
8. write a function that classifies any new message you type in

A few questions also ask you to stop and think, for example which kind of mistake is worse for a spam filter. Please answer them properly. They matter as much as the code.

As before, each coding question has a check cell. If it runs without an error, your answer is correct. Use exactly the variable names the questions ask for, because the checks look for them.

---

## Before moving on

You should be able to answer "yes" to these. If one of them feels shaky, go back to that topic.

- Can you explain what features, labels, a training set and a test set are?
- Can you explain overfitting, and how you'd notice it?
- Can you write a regex that removes everything except letters, and use `re.findall` to pull out all the numbers in a string?
- Can you explain the difference between stemming and lemmatization?
- Can you explain how Bag-of-Words turns a sentence into numbers, and what TF-IDF changes?
- Do you know why the vectorizer is fitted on the training set only?
- Can you train a Naive Bayes or Logistic Regression model in scikit-learn and get predictions from it?
- Can you read a confusion matrix and explain precision and recall in your own words?

Next comes the **midterm**, where you'll build a text classifier like this one on a dataset you choose yourself. The details are in the [Midterm folder](../Midterm/README.md).

---

## More practice

- [Kaggle Learn: Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning): short interactive lessons on the basic ML workflow
- [scikit-learn: Working with Text Data](https://scikit-learn.org/1.4/tutorial/text_analytics/working_with_text_data.html): the official tutorial on text classification, close to what we do this week
- [regex101](https://regex101.com/): type a regex and some text and see what matches, with an explanation of each part

## If you get stuck

1. Read the error message, especially the last line. The cheat sheet lists the most common scikit-learn errors and what they mean.
2. Search for the error online, or ask an AI tool to explain it. Ask it to explain, not to fix your assignment for you.
3. If you're still stuck after half an hour, ask in the WhatsApp group or directly to me.

---

[Home](../README.md) | [Roadmap](../ROADMAP.md) | [Start with Topic 1](01-What-is-Machine-Learning/README.md) | [Next: Midterm](../Midterm/README.md)
