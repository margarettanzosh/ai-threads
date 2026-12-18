# Key terms

A companion to [How machines learned to predict](README.md). Each section matches a thread on the poster.

![Key terms](posters/key-terms.png)

## Weighted sums

| Term | What it means |
|---|---|
| **Feature** | A measurable input, like letters per 100 words |
| **Weight** | How much one feature counts toward the prediction |
| **Regression** | Predicts a number from a weighted sum of features |
| **Least squares** | Picks the weights that make squared errors smallest |
| **Coleman-Liau index** | Reading grade level from letters and sentences per 100 words |
| **Perceptron** | Frank Rosenblatt's trainable neuron (1958): score vs. threshold |
| **Backpropagation** | Sends error backward through layers to adjust every weight |
| **Deep learning** | Many-layered networks that learn their own features |

## Counting

| Term | What it means |
|---|---|
| **Andrey Markov** | Russian mathematician who counted letter pairs in a Pushkin poem (1913) |
| **Markov chain** | Predicts the next item from the current one alone |
| **Claude Shannon** | American founder of information theory; generated text from n-grams |
| **N-gram** | A run of n tokens in a row; a bigram is two |
| **TF-IDF** | Term frequency × inverse document frequency: common here, rare elsewhere |
| **Bag of words** | A document as word counts, with word order thrown away |
| **Naive Bayes** | Classifies with word probabilities, assuming words are independent |
| **Byte-pair encoding** | Builds tokens by merging the most frequent pairs of symbols |

## Similarity

| Term | What it means |
|---|---|
| **Euclidean distance** | Straight-line distance between two points, in any number of features |
| **Manhattan distance** | Add up the differences in each feature, like walking city blocks |
| **Nearest neighbor** | Labels a new point using the closest stored examples |
| **Vector space search** | Documents and queries as points; results ranked by closeness |
| **Recommender** | Suggests what people similar to you liked |
| **Embedding** | A learned list of numbers that places a word in space |
| **Attention** | Each token scores how relevant every other token is |

## Rules

| Term | What it means |
|---|---|
| **Logic-based AI** | People write the if-then rules by hand |
| **Brittle** | Breaks on cases the rule writers never planned for |
| **Combinatorial explosion** | Too many cases to write a rule for each one |
| **Decision tree** | Learns yes-or-no questions that split data into groups |
| **Random forest** | Many slightly different decision trees vote |
| **Gradient boosting** | Adds trees one at a time, each fixing earlier mistakes |

## Where the threads meet

| Term | What it means |
|---|---|
| **Token** | A chunk of text a model reads: a word, part of a word, or a symbol |
| **Large language model** | A neural network trained to predict the next token on huge amounts of text |
| **Hallucination** | A statement an AI system makes up and presents as fact |

## When does a formula become AI?

When its rules come from data instead of a person, and it handles inputs it has never seen. Coleman-Liau sits right on that line: its weights came from data, but only once, from two features a person chose.
