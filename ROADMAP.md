# Roadmap

[Home](README.md) > Roadmap

This is the full plan for the five weeks. Each week builds directly on the one before it, so by the end the pieces come together into a working chatbot.

Every week follows the same pattern:

- **Topic READMEs** explain each concept in plain language, link the videos and readings, and end with a few self-check questions.
- **A Learn notebook** walks you through the code with explanations, runnable examples and small exercises.
- **An assignment** at the end of the week, with check cells that tell you whether your answers are right.

The plan for Weeks 2 to 5 may change slightly depending on how the batch is doing.

---

## Week 1: Python from Zero

The goal of the first week is to get comfortable writing small Python programs, especially programs that work with text, and to handle a small dataset with pandas. No prior coding is assumed.

| # | Topic | What it covers |
|---|-------|----------------|
| 1 | Setup and the big picture | Google Colab, what NLP and LLMs are, where this project is heading |
| 2 | Python fundamentals | Variables, data types, input and output, if/else, loops |
| 3 | Strings and text processing | String methods, slicing, cleaning text, splitting text into words |
| 4 | Lists, dictionaries and sets | Storing words, counting how often each word appears, finding unique words |
| 5 | Functions | Writing reusable code and combining small functions into a pipeline |
| 6 | NumPy, pandas and Matplotlib | Arrays, tables of data, applying a function to a whole column, simple plots |

**Assignment:** build a small text-processing toolkit from scratch (a text cleaner, a tokenizer, a word counter and a stopword remover), use it to make a rule-based sentiment analyser, check how accurate it is on a set of reviews with pandas, and plot the most common words.

---

## Week 2: Text as Data and Classical Machine Learning

In Week 1 we wrote the rules ourselves. This week we let the computer learn them from examples. The main idea is turning text into numbers so a machine learning model can work with it.

| # | Topic | What it covers |
|---|-------|----------------|
| 1 | What is machine learning? | Supervised learning, features and labels, training and test data, overfitting (intuition only) |
| 2 | Text preprocessing | Tokenization with NLTK, stopwords, stemming and lemmatization, a little regex |
| 3 | Bag-of-Words and TF-IDF | Representing a document by the words in it, using `CountVectorizer` and `TfidfVectorizer` |
| 4 | Classifiers | Naive Bayes and Logistic Regression with scikit-learn |
| 5 | Evaluating a model | Accuracy, precision, recall, F1, confusion matrix, and why accuracy can be misleading |

**Resources:** StatQuest videos on machine learning basics, Bag-of-Words, TF-IDF, Naive Bayes, Logistic Regression and the confusion matrix; scikit-learn's "Working with Text Data" tutorial; the NLTK book; Google's Machine Learning Crash Course on precision and recall. All linked in the [Week 2 folder](Week_2_Text_as_Data/README.md).

**Assignment:** a spam detector trained on real SMS messages, going from raw text to TF-IDF features and Naive Bayes and Logistic Regression models, evaluated with a confusion matrix, precision, recall and F1.

---

## Midterm: Your Own Text Classifier (end of Week 2)

You pick a text dataset (airline tweets, clothing reviews, or one you find yourself) and build a classifier for it from start to finish. The notebook gives you goals and hints, but the decisions are yours.

You'll submit:
- `midterm.ipynb`, covering exploration, cleaning, your own rules, features, two models, evaluation, mistakes and your explanations
- a short `README.md` in your midterm folder describing the dataset, your approach and your results

The full instructions are in the [Midterm folder](Midterm/README.md).

---

## Week 3: Words as Vectors

Bag-of-Words only counts words. It has no idea that "good" and "great" mean similar things. This week we look at embeddings, which represent each word or sentence as a list of numbers in a way that captures meaning. We'll also build an intuition for Transformers, the architecture behind every modern LLM.

| # | Topic | What it covers |
|---|-------|----------------|
| 1 | Limits of Bag-of-Words | No sense of meaning or word order, very large sparse vectors |
| 2 | Word embeddings | Word2Vec and GloVe, `king - man + woman ≈ queen`, cosine similarity |
| 3 | Sentence embeddings | Comparing whole sentences with `sentence-transformers` |
| 4 | Semantic search | Finding results by meaning instead of exact keywords |
| 5 | A short intro to neural networks | Neurons, layers and gradient descent, just enough to follow the next topic |
| 6 | Transformers (intuition) | Attention, encoders and decoders, sub-word tokens, why GPT predicts the next token |

**Planned resources:** StatQuest on Word2Vec, 3Blue1Brown's neural network and Transformer videos, Jay Alammar's Illustrated Word2Vec and Illustrated Transformer, the TensorFlow Embedding Projector.

**Assignment:** a semantic search engine over a set of FAQs or movie plots, where you type a question and get back the most similar entries.

---

## Week 4: Hugging Face and LLM APIs

This week we start using models other people have already trained. First the Hugging Face library, then calling an LLM directly from Python and building a chatbot around it.

| # | Topic | What it covers |
|---|-------|----------------|
| 1 | Hugging Face pipelines | Sentiment analysis, summarisation, translation and zero-shot classification in a few lines |
| 2 | How LLMs are trained | Pretraining, instruction tuning and RLHF, at a high level |
| 3 | Calling an LLM API | API keys and keeping them safe, free tiers (Gemini, Groq), messages, temperature |
| 4 | Prompting | System prompts, few-shot examples, step-by-step reasoning, asking for structured output |
| 5 | A chatbot with memory | Keeping the conversation history, giving the bot a persona |

**Planned resources:** the Hugging Face pipelines documentation and the first chapter of the Hugging Face course, the Prompt Engineering Guide, and the quick-start guides of whichever LLM provider we use.

**Assignment:** a console chatbot with a persona and memory, plus a short comparison of a Hugging Face pipeline and an LLM on the same task.

---

## Week 5: RAG and the Final Project

An LLM only knows what it saw during training, and it sometimes makes things up. Retrieval-Augmented Generation fixes part of this by first finding the relevant parts of your documents and then giving them to the LLM along with the question. This is what the final project is built around.

| # | Topic | What it covers |
|---|-------|----------------|
| 1 | Why RAG? | Hallucinations, knowledge cut-off, RAG compared with fine-tuning |
| 2 | Chunking and indexing | Splitting documents, embedding the chunks, storing them in FAISS or Chroma |
| 3 | Retrieve, augment, generate | Building the prompt from the retrieved chunks, pointing to sources |
| 4 | A simple web interface | A chat page with Streamlit |
| 5 | Testing your chatbot | Writing test questions, finding where it fails, making it say "I don't know" |

**Planned resources:** sentence-transformers and FAISS documentation, the Streamlit chat tutorial, and a quick look at the original RAG paper.

**Final project:** a RAG chatbot over documents of your choice (course notes, institute rules, a book, a club's FAQs), submitted as a GitHub repo with a README, a short demo video or GIF, and a brief write-up of what works and what doesn't.

---

## A typical week (7 to 9 hours)

| Days | What to do |
|------|-----------|
| Days 1 to 5 | Roughly one topic a day: watch or read the resources, then do the matching section of the Learn notebook |
| Day 6 | Go back over anything that didn't click, using the self-check questions |
| Day 7 | Do the assignment and submit it |

[Home](README.md) | [Start Week 1](Week_1_Python_Basics/README.md)
