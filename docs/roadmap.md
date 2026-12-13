# Roadmap

Layer 1, the student bridge, is done in draft. This page is the plan for everything after it. Section numbers continue the notebook folders (`notebooks/04_...` and onwards).

Every deep episode follows the same six steps:

1. **A question from language.** For example: how does a phone know that "thank" is usually followed by "you"?
2. **The intuition, animated.** No symbols yet.
3. **The maths, one symbol at a time.** Each symbol appears next to the part of the picture it stands for.
4. **Build it from scratch.** The 20 to 40 lines of NumPy that matter.
5. **Check it against the library.** Same data in scikit-learn or PyTorch, same answer.
6. **Where it shows up in Language Technology.**

Each episode gets a notebook (from-scratch version, library check, three exercises) and one or two shorts.

## Layer 1.5 · Task deep dives, no maths needed

Each of the five task types gets a deeper series that stays intuition first: every idea shown in code and pictures, with the maths pointed to in Layer 2 for anyone curious. Classification goes first.

### Shared episodes

Five of the six follow one thread, from counting words to how a transformer reads context, and build one small search engine over the course notes along the way.

| Episode | Topic | The idea, without maths |
|---|---|---|
| F.1 | Word counts | A text becomes a list of how often each word appears |
| F.2 | TF-IDF | A word that appears everywhere tells you little; a rare word tells you a lot |
| F.3 | BM25 | How search engines rank: the tenth mention of a word adds less than the first, and long documents should not win just by being long |
| F.4 | Semantic embeddings | Texts with similar meaning get similar numbers, even with no words in common |
| F.5 | Context and attention | A word's meaning depends on its neighbours; attention lets each word look at the others and mix in what matters |
| F.6 | Is my model any good? | Test on unseen data, beat a simple baseline, notice overfitting |

### Five parts per task

1. How the real method works, intuitively
2. A second method to compare it with
3. The way of measuring success that fits this task
4. Where it breaks: data problems and typical mistakes
5. A real Language Technology case, with an optional maths appendix

| Task | Real method | Compared with | Measuring success | LT case | Maths in Layer 2 |
|---|---|---|---|---|---|
| Classification | Naive Bayes | Logistic regression | Precision, recall, confusion matrix | Sentiment or language identification | Section 6 |
| Regression | Linear regression | Nearest-neighbour regression | Size of the errors | How hard a text is to read | Sections 4 and 6 |
| Similarity and clustering | Cosine similarity on TF-IDF | K-means | Silhouette score, reading the clusters | Grouping news, finding duplicate questions | Sections 6 and 8 |
| Decision trees | One tree, step by step | Random forest | Accuracy against tree depth | Routing customer messages | Section 6 |
| Generation | N-gram model | A small pretrained language model | Perplexity, explained as surprise | Predictive keyboard | Sections 8 to 10 |

## Layer 2 · Deep understanding

### Section 4 · The maths toolkit

| # | Episode | You build |
| --- | --- | --- |
| 4.1 | Words as arrows | Cosine similarity between sentences in NumPy |
| 4.2 | A layer is a matrix | A batch of sentence vectors through a weight matrix |
| 4.3 | How much does the output move? | Numerical and exact derivatives, compared |
| 4.4 | The chain rule | A gradient computed by hand, checked numerically |
| 4.5 | Walking downhill in fog | The 2.2 download-time model trained by gradient descent |
| 4.6 | Counting becomes probability | Bigram probabilities and the probability of a sentence |
| 4.7 | Scores into probabilities | Softmax, cross-entropy and perplexity |

### Section 5 · Data done properly

| # | Episode | You build |
| --- | --- | --- |
| 5.1 | Where language data comes from | Corpus statistics and a Zipf plot |
| 5.2 | Labels are human decisions | Cohen's kappa between two annotators |
| 5.3 | From text to features | TF-IDF from scratch and a small document search |
| 5.4 | Splitting the right way | k-fold cross-validation; leakage inflating a score |
| 5.5 | Imbalance and bias | Reweighting a skewed classifier; a data statement |
| 5.6 | Evaluation done right | Every metric from scratch, plus a bootstrap interval |
| 5.7 | Reading your mistakes | An error analysis of a classifier |

### Section 6 · Classic models from the inside

| # | Episode | You build |
| --- | --- | --- |
| 6.1 | Linear regression from scratch | Matching the weights from 2.2 |
| 6.2 | Logistic regression by hand | The 3.2 classifier rebuilt |
| 6.3 | Naive Bayes | The 2.1 word-count classifier, made probabilistic |
| 6.4 | Overfitting and regularisation | A curve that memorises noise, tamed with L2 |
| 6.5 | Distances and K-Means, properly | K-Means from scratch on the 24 books |
| 6.6 | Trees, forests and boosting | A tree from scratch, then a small forest |

### Section 7 · A neural network from scratch

| # | Episode | You build |
| --- | --- | --- |
| 7.1 | A neuron is logistic regression | One neuron in NumPy |
| 7.2 | Why one layer is not enough | A two-layer network that solves XOR |
| 7.3 | The forward pass in matrices | A batched forward pass with shape checks |
| 7.4 | Backpropagation by hand | Backprop, verified numerically |
| 7.5 | A tiny autograd engine | A small autograd class |
| 7.6 | The training loop | Loss curves for good and bad learning rates |
| 7.7 | Making it train | Diagnosing three broken training runs |
| 7.8 | Project: a neural text classifier | The same model in NumPy and in PyTorch |

### Section 8 · Language as vectors and sequences

| # | Episode | You build |
| --- | --- | --- |
| 8.1 | Word embeddings | A tiny skip-gram model |
| 8.2 | Sentences as vectors | Semantic search over a small set of questions |
| 8.3 | Neural language models | A character-level model that beats the 2.5 bigram |
| 8.4 | Recurrent networks | A tiny RNN generating names |
| 8.5 | The bottleneck | A toy encoder-decoder that fails on long inputs |

### Section 9 · A transformer from scratch

| # | Episode | You build |
| --- | --- | --- |
| 9.1 | Attention as a soft lookup | Attention for one sentence, by hand |
| 9.2 | Attention in matrices | Scaled dot-product attention in NumPy |
| 9.3 | No peeking at the future | Masked self-attention |
| 9.4 | Multi-head attention | Several heads, each pattern drawn |
| 9.5 | Where is each word? | Position encodings, visualised |
| 9.6 | The transformer block | One block from the earlier parts |
| 9.7 | Tokens are not words | A BPE tokenizer from scratch |
| 9.8 | A tiny GPT, trained | A small decoder-only transformer in PyTorch |
| 9.9 | Choosing the next token | Greedy, temperature, top-k, top-p |

### Section 10 · Modern language models

| # | Episode | Hands-on |
| --- | --- | --- |
| 10.1 | Encoders and decoders | Masked-word prediction with a small BERT |
| 10.2 | Pretraining and scale | From scratch vs pretrained, compared |
| 10.3 | Fine-tuning | A small model fine-tuned for sentiment or entities |
| 10.4 | From language model to assistant | Base vs instruction-tuned answers |
| 10.5 | Retrieval-augmented generation | A minimal RAG pipeline over the course notes |
| 10.6 | Limits and evaluation | Catching confident mistakes on a test set |

## Layer 3 · Language Technology projects

Ordered from easiest to hardest. Each reuses episodes students have already built.

| Project | Task type | Builds on |
| --- | --- | --- |
| Language identification | Classification | 5.3, 6.3 |
| Sentiment: baseline vs ML model | Classification | 5.6, 6.2 |
| Document search with TF-IDF | Similarity | 4.1, 5.3 |
| Readability prediction | Regression | 6.1, 6.4 |
| Text clustering for topic discovery | Clustering | 6.5, 8.2 |
| Text classification | Classification | 7.8 |
| NLP model error analysis | Evaluation | 5.6, 5.7 |
| Semantic search with embeddings | Similarity | 8.1, 8.2 |
| Tiny autocomplete | Generation | 8.3, 9.9 |
| POS tagging | Sequence labelling | 8.4 or 10.3 |
| Named entity recognition | Sequence labelling | 10.3 |
| Small RAG system | Retrieval and generation | 8.2, 10.5 |

## AI specialization · Sections 11 to 13

| # | Episode |
| --- | --- |
| **11** | **AI beyond language** |
| 11.1 | Seeing: convolutions |
| 11.2 | Images as words: vision transformers |
| 11.3 | Hearing: speech recognition |
| 11.4 | Learning by trial and error: reinforcement learning |
| 11.5 | Making images: diffusion |
| 11.6 | Pictures and text together |
| **12** | **Using AI well** |
| 12.1 | Prompting is programming |
| 12.2 | Thinking step by step |
| 12.3 | Tools and agents |
| 12.4 | Building an LT app on a language model |
| 12.5 | Evaluating AI systems |
| 12.6 | When not to use a large model |
| **13** | **AI and society** |
| 13.1 | Alignment and safety |
| 13.2 | Bias in language AI |
| 13.3 | Looking inside a model |
| 13.4 | Using AI honestly in study and research |

## Papers

Landmark papers come out right after the episode that builds their idea, followed by an ongoing series of interesting papers. See [papers.md](papers.md).

## Production order

1. **The engine:** 4.1 to 4.5, then 6.1 and 6.2.
2. **The network:** 4.6, 4.7, then 7.1 to 7.8.
3. **The transformer:** 8.1, 8.3, then 9.1 to 9.9.
4. **Filling in:** 6.3 to 6.6, 8.2, 8.4 and 8.5.
5. **Modern models and projects:** Section 10, then Layer 3 and the AI specialization.

The Section 5 data episodes go in between, one every three or four weeks. The first pilot is 4.5.
