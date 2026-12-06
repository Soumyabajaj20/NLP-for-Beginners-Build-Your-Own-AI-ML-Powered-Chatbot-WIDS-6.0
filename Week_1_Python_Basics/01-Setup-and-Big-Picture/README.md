# 1. Setup and the Big Picture

[Home](../../README.md) > [Week 1](../README.md) > Setup and the Big Picture

Week 1, Topic 1 of 6 | Prerequisites: none | Time: about 1 hour | Learn notebook: Section 0

---

## Why start here

Before we write any code, I want you to have a rough idea of where this project is going. Over five weeks we'll build a chatbot that can read your documents and answer questions about them. Each small thing you learn this week, like splitting a sentence into words or counting them, is a step towards that. Knowing the bigger picture makes the basics feel a lot less random.

The second half of this topic is practical: getting Google Colab running, since that's where you'll write all your code.

## What is NLP?

**Natural Language Processing (NLP)** is the part of AI that deals with human language. Whenever a computer has to read, understand or produce text or speech, that's NLP. You already use it every day:

- your email's spam filter deciding which messages are junk
- autocomplete suggesting the next word as you type
- Google Translate
- voice assistants like Siri or Alexa
- ChatGPT, Gemini and other chatbots

Language is hard for computers because it's messy. The same word can mean different things ("bank" of a river and a "bank" for money), sarcasm flips the meaning of a sentence, and people make spelling mistakes all the time. Much of NLP is about turning this messy text into something a computer can work with.

## What is a Large Language Model?

A **Large Language Model (LLM)**, like the one behind ChatGPT, is at heart a program trained to do one thing: given some text, predict the next word. It learns to do this by reading an enormous amount of text from the internet. It turns out that when a model gets very good at predicting the next word, it also picks up grammar, facts and some ability to reason. The 3Blue1Brown video below explains this beautifully in 8 minutes.

You don't need to understand all of it yet. We'll come back to LLMs properly in Week 4.

## What is Google Colab?

**Google Colab** is a free tool from Google that lets you write and run Python code in your browser. There's nothing to install, and your work is saved in your Google Drive. A Colab file is called a **notebook**, and it's made up of **cells**:

- **Code cells** contain Python code. Click a cell and press Shift + Enter to run it. The output appears just below.
- **Text cells** contain explanations, like the ones in the Learn notebook.

---

## Resources

**Watch these two (about 20 minutes total):**
- [Large Language Models explained briefly, by 3Blue1Brown](https://www.youtube.com/watch?v=LPZh9BOjkQs) (8 min). The clearest short explanation of how ChatGPT works.
- [Introduction to Natural Language Processing](https://www.youtube.com/watch?v=fLvJ8VdHLA0). A high-level overview of what NLP is and why it's difficult.

**Getting started with Colab (pick one):**
- Video: [Colab 101: Your Ultimate Beginner's Guide](https://www.youtube.com/watch?v=Ii6gs9zADEA)
- Reading: [Welcome to Colaboratory](https://colab.research.google.com/notebooks/intro.ipynb), Google's own introduction notebook

**Then try it yourself:**
1. Open the [Week 1 Learn notebook](https://colab.research.google.com/github/Soumyabajaj20/NLP-for-Beginners-Build-Your-Own-AI-ML-Powered-Chatbot-WIDS-6.0/blob/main/Week_1_Python_Basics/Week1_Learn.ipynb) in Colab.
2. Go to File > Save a copy in Drive.
3. Run Section 0.

## Common Colab problems

| Problem | What to do |
|---------|-----------|
| `NameError: name 'x' is not defined` | You probably skipped a cell. Run the cells above it first, in order. |
| The notebook is behaving strangely | Go to Runtime > Restart session, then run the cells again from the top. |
| Your changes disappeared | Make sure you're editing your own copy in Drive, not the original link. |
| You want to add notes | Click "+ Text" at the top to add a text cell. |

---

## Check yourself

- Can you explain in one sentence what NLP is, and give two examples of where it's used?
- What is an LLM trained to predict?
- Have you saved your own copy of the Learn notebook and run a cell in it?

---

[Week 1 overview](../README.md) | [Next: Python fundamentals](../02-Python-Fundamentals/README.md)
