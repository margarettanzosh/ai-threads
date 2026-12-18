# ai-threads

**How machines learned to predict: from a 1975 readability formula to large language models.**

![How machines learned to predict](posters/how-machines-learned-to-predict.png)

Every topic here answers the same question:

> Given what I've seen before, what comes next, or what is this?

The history is mostly about **who writes the rules: a person, or the data.** The methods fall into four threads. Three of them grow up separately and come back together inside large language models. The fourth branches off on its own.

| Thread | The idea | Where it ends up |
|---|---|---|
| **Weighted sums** | Multiply features by weights, add them up | Every layer of a neural network |
| **Counting** | Tally what happens, turn tallies into probabilities | Tokenizers and next-token prediction |
| **Similarity** | Measure how close a new thing is to things already seen | Embeddings, attention, retrieval |
| **Rules** | Ask yes-or-no questions, follow the branches | Decision trees (not part of LLMs) |

```mermaid
flowchart TB
    subgraph WS[Weighted sums]
        A1[Regression 1805] --> A2[Perceptron 1958] --> A3[Coleman-Liau 1975] --> A4[Backpropagation 1986] --> A5[Deep learning 2012]
    end
    subgraph CT[Counting]
        B1[Markov 1913] --> B2[Shannon n-grams 1948] --> B3[TF-IDF 1972] --> B4[Bag of words / Naive Bayes] --> B5[Byte-pair tokenizers]
    end
    subgraph SM[Similarity]
        C1[Nearest neighbor 1951] --> C2[Vector space search] --> C3[Recommenders] --> C4[Word embeddings 2013] --> C5[Attention 2017]
    end
    subgraph RL[Rules]
        D1[Logic-based AI] --> D2[Decision trees 1984] --> D3[Random forests 2001] --> D4[Gradient boosting]
    end
    A5 --> LLM[Large language models]
    B5 --> LLM
    C5 --> LLM
```

---

## Thread 1: Weighted sums

*Coleman-Liau, regression, classifying by weights, neurons*

**Coleman-Liau is a regression model in disguise.** The formula is

```
index = 0.0588 × L − 0.296 × S − 15.8
```

That is the same shape as `w1x1 + w2x2 + b`. L and S are the **features** (letters and sentences per 100 words), 0.0588 and −0.296 are the **weights**, and −15.8 is the **bias**. Coleman and Liau didn't make those numbers up. In 1975 they fit them with regression against reading comprehension test scores, and designed the formula so a computer could score text just by counting characters. So the CS50 readability problem set already contains a trained model: someone learned the weights from data once, then froze them.

**Regression** is the same thing with the learning step visible. Pick features, start with guessed weights, measure the error, and adjust the weights to shrink it. The output is a **number**.

**Classifying by weights** (a perceptron spam filter) keeps the same weighted sum and adds a threshold: a score above the line means "spam," below means "not spam." Now the output is a **label**. Replace the hard threshold with a smooth S-curve and you get logistic regression, which gives a probability.

**An artificial neuron is exactly that unit.** A neuron *is* a regression or a linear classifier. Training it uses the same loop: nudge the weights to reduce the error.

**A neural network stacks neurons.** One neuron can only draw a straight line between classes. Layers of neurons with a nonlinearity between them can bend that boundary. The big change with deep learning is that hidden neurons invent their own features. For Coleman-Liau, a person decided that letters and sentences matter. A deep network starts from raw input and works out for itself what to measure.

---

## Thread 2: Counting

*Tokenization, cleaning, frequency counts, bag of words, Naive Bayes, n-grams*

A model can only do math on numbers, so text has to become numbers first.

1. **Tokenization** decides what counts as one "thing."
2. **Cleaning** decides which things are the same (`Dog` = `dog`).
3. **Frequency counts** tally them.

Coleman-Liau belongs on this thread too: counting letters and sentences is feature extraction from text. **Bag of words** does the same thing with many more features, one count per word in the vocabulary, so every document becomes a long list of numbers. Once text is a list of numbers, all of Thread 1 and Thread 3 can work on it.

**Naive Bayes** turns counts into probabilities ("free" shows up in 30% of spam and 2% of normal mail). The hidden connection: take logarithms, and Naive Bayes becomes adding up one weight per word and comparing the total to a threshold. That's a linear classifier again, with weights computed straight from counts instead of learned by trial and error.

**Bag of words throws away word order.** N-grams bring back a little of it by counting pairs or triples. A **Markov chain** uses those counts to predict: given the last word, what probably comes next? A bigram sentence generator is a real language model, just a tiny one. Its limits set up everything that follows:

- It only sees one or two words back.
- It has no idea that "cat" and "dog" are related, so what it learns about one doesn't carry over to the other.
- The count table grows explosively as *n* increases.

---

## Thread 3: Similarity

*Nearest neighbor and its descendants*

**Nearest neighbor is the opposite of weights.** A weighted model squeezes the training data into a few numbers and then throws the examples away. k-NN keeps every example and learns no rule at all: it finds the closest stored points and lets them vote. With Euclidean or Manhattan distance, "similar" can mean "close together in a space with many dimensions."

That idea comes back in modern AI:

- **Embeddings** give each token a list of hundreds or thousands of numbers, which puts it at a point in space. Similar words land near each other. This fixes the n-gram problem where "cat" and "dog" had nothing in common.
- **Retrieval** (AI agents with knowledge) is nearest-neighbor search. The system turns your question into an embedding, finds the stored text closest to it, and hands that text to the model.
- **Attention**, the core of a transformer, scores how relevant each token is with a dot product, which is a similarity measure. In effect, every token asks "which earlier tokens are closest to what I need?"

---

## Thread 4: Rules

*Logic-based AI, decision trees*

The oldest kind of AI had **people write the rules** by hand. It ran into three problems: tacit knowledge (experts can't put everything they know into words), brittleness (it breaks on cases nobody planned for) and combinatorial explosion (too many cases to write a rule for each one).

**Decision trees** keep the rule format but learn the questions from data. **Random forests** let many slightly different trees vote, and **gradient boosting** adds trees one at a time, each fixing the last one's mistakes. This thread doesn't feed LLMs, but trees are still a top choice for data in tables, like spreadsheets.

---

## Where the threads meet: LLMs

An LLM does the same job as a bigram model: **predict the next token** from the tokens before it, choose one using those probabilities, and repeat. All three main threads are inside it:

- **Counting:** the tokenizer (byte-pair encoding) is built by repeatedly merging the *most frequent pair* of symbols in a huge body of text. Frequency counts and bigrams literally build the vocabulary. And training pushes the model to match the statistics of that text, the same job the Markov chain's count table did.
- **Weighted sums:** every layer is neurons computing `w1x1 + w2x2 + ... + b`, billions of times over, trained with the same reduce-the-error loop as regression.
- **Similarity:** embeddings and attention let it use thousands of tokens of context instead of one, and carry what it learns across words with similar meanings.

The very last step is a **classification**: a weighted sum for every token in the vocabulary (around 100,000 labels), turned into probabilities. Generating text is classification repeated over and over. That also explains **hallucination**, a statement an AI system makes up and presents as fact. Like a Markov chain producing grammatical nonsense, the model produces a *likely* continuation, and nothing in that step checks whether it's true.

---

## When does a formula become "AI"?

There's no single moment. The math barely changes from the 1975 formula to an LLM's final layer. What changes is how much a person hands over to the data:

| | Who picks the features | Who sets the weights | Keeps learning? |
|---|---|---|---|
| Logic-based AI | Person | Person writes the rules | No |
| Coleman-Liau | Person (2 counts) | Data, fit once | No, frozen |
| Regression / perceptron | Person | Data, trained | Can be retrained |
| Bag of words / Naive Bayes | Semi-automatic (every word) | Counts from data | Can be retrained |
| Deep network / LLM | **The network itself** | Data, billions of weights | Can be retrained |

A working definition for students: a program starts being called AI when **its rules come from data instead of a person**, and when **it handles inputs it has never seen**. Coleman-Liau meets the first test only weakly, with two hand-picked features fit once.

There's also the "AI effect": once a technique becomes ordinary, people stop calling it AI. In 1975, scoring readability by computer probably felt like AI. Today it's a CS50 problem set.

---

See [terms.md](terms.md) for definitions of every term on the poster.
