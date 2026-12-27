# Midterm: Your Own Text Classifier

[Home](../README.md) > Midterm | [Roadmap](../ROADMAP.md)

You've learned Python from scratch, cleaned text, turned it into numbers, trained two models and measured them. So far you've done these one question at a time, with a function to fill in and a check to tell you if it was right. In the midterm you put it all together yourself.

You'll take a messy, real dataset and build a program that reads a piece of text and predicts its label. The goal is not the highest score. The goal is that by the end you can explain why every step is there and what would go wrong without it.

**Prerequisites:** [Week 1](../Week_1_Python_Basics/README.md) and [Week 2](../Week_2_Text_as_Data/README.md), including both assignments

**Notebook:** [Open in Colab](https://colab.research.google.com/github/Soumyabajaj20/NLP-for-Beginners-Build-Your-Own-AI-ML-Powered-Chatbot-WIDS-6.0/blob/main/Midterm/midterm.ipynb) (then File > Save a copy in Drive)

---

## Choose a dataset

The first two load directly in the notebook, with nothing to download.

| Dataset | What's in it | What you predict |
|---------|--------------|------------------|
| Airline tweets | About 14,600 tweets sent to US airlines | negative, neutral or positive |
| Clothing reviews | About 23,500 customer reviews of women's clothing | the star rating, from 1 to 5 |
| Your own | Any labelled text you find interesting | your labels |

If you're not sure, take the airline tweets. The clothing reviews are harder, because a 4-star and a 5-star review can sound almost the same.

If you bring your own dataset, it should have:
- at least 1,000 texts, each with a label
- between 2 and 8 different labels
- some labels that are more common than others, so that evaluating it is interesting
- English text, because the NLTK tools we've used are for English
- no private messages or personal details of people you know

Kaggle is a good place to look. Message me with the link before you start, so I can check that it will work.

---

## What you'll do

| Part | What you do | Ideas it uses |
|------|-------------|---------------|
| 1 | Get to know the data | pandas, plots, missing and repeated rows |
| 2 | Clean the text | strings, functions, regex, stopwords, stemming or lemmatization |
| 3 | Set some data aside | training and test sets |
| 4 | Try it with your own rules first | loops, dictionaries, word counting, if/else |
| 5 | Turn text into numbers | Bag-of-Words, TF-IDF, vocabulary |
| 6 | Train two models | Naive Bayes, Logistic Regression |
| 7 | Judge the results honestly | accuracy, precision, recall, F1, confusion matrix, overfitting |
| 8 | Look inside, and look at the mistakes | model weights, reading errors |
| 9 | Change one thing at a time | testing your own ideas |
| 10 | Use it on new text | the full pipeline in one function |
| 11 | Explain it in your own words | everything above |

Do the parts in order, because each one uses the one before it. Parts 1 to 4 are mostly Week 1 skills and Parts 5 to 8 are mostly Week 2, so that's a natural place to take a break.

---

## About the hints

Each of the first ten parts has one hint. It's a question that points you towards the idea you need, and it won't tell you which function to use or what the answer is. Under most part titles you'll also find the topic to revise.

When you're stuck, try this order:

1. Read the hint again and answer it in words, on paper, before writing any code.
2. Go back to the topic listed under the part's title, and to the [Week 1](../Week_1_Python_Basics/Python_Cheatsheet.md) and [Week 2](../Week_2_Text_as_Data/ML_Cheatsheet.md) cheat sheets.
3. Try your idea on three short sentences you made up. It's much easier to see what's going wrong with three rows than with fourteen thousand.
4. If you're still stuck after half an hour, ask in the WhatsApp group or message me directly. Tell us what you tried and what you expected to happen.

There are four checkpoints in the notebook. They catch slips such as repeated rows or a model that has seen the test data. They can't judge your decisions, and many different answers will pass. If your scores are different from a friend's, that's normal.

Using an AI tool to understand an error or a concept is fine. Please don't use it to write your code or your answers. I'd much rather read a wrong explanation that's yours than a perfect one that isn't.

---

## What to submit

Put these two files in a `Midterm/` folder in your GitHub repo, with exactly these names:

```
Midterm/
├── midterm.ipynb      your completed notebook, with all outputs visible
└── README.md          a short summary of your project
```

Your `README.md` should be about a page, written for someone who hasn't seen the notebook:

1. **Problem and data:** what you're predicting, from what, and how the labels are spread
2. **What I did:** your main cleaning choices and the reasons for them
3. **Results:** your comparison table from Part 7 and one plot or confusion matrix
4. **What I learned:** three things you found out, at least one of them about where the model fails
5. **What I'd try next**

Before you submit, choose Runtime > Restart session and run all, to make sure the notebook works from top to bottom.

---

[Home](../README.md) | [Roadmap](../ROADMAP.md) | [Back to Week 2](../Week_2_Text_as_Data/README.md)
