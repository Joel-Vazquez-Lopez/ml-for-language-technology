# Video 2.6 · Putting the pieces together

Narration script, one section per scene. The *On screen* lines describe the animation. The draft videos use a temporary synthetic voice; these words are what gets recorded.

## 1. Intro

Over the last five notebooks, we have built several small machine learning systems.

We sorted notifications into categories, and predicted download times. We grouped books, guessed animals with yes or no questions, and generated sentences one word at a time.

At first, they might have felt like completely different problems. So, what have we actually learned?

*On screen:* Six small task cards scattered across the page, each with its own little picture.

## 2. Six questions

Each notebook introduced a different way that machine learning can solve a problem.

Classification asks: which category? Regression asks: what number? Similarity asks: which things are alike? And clustering asks: which things belong together?

Decision trees showed how a model can make a decision step by step. Strictly, a decision tree is a kind of model rather than a task, but it shows very clearly how a prediction is made.

And generation asks: what comes next?

Together, they form a first map of some of the most common machine learning tasks. We will keep returning to these ideas.

*On screen:* The six cards line up in a grid, each gaining its question. A tag on decision trees: a model, not a task.

## 3. How much of the map?

So, how much of that map have we already explored?

Here is a bigger map of machine learning tasks. Six of them, we have already covered.

Others come later. Ranking: in what order should the results appear? Retrieval: which information is relevant? Structured prediction: what structure or sequence should be predicted? Recommendation: what might a user like? Anomaly detection: which examples are unusual? And reinforcement learning: which action should be taken next?

Many of the remaining tasks are extensions or combinations of ideas you have already seen.

*On screen:* A map of twelve tiles: six filled in as covered, six outlined as later, each with its question.

## 4. Combinations

Take ranking. It starts with similarity: how well does each result match what you searched for? Then it sorts the results by that score.

Recommendation combines similarity and prediction: find things similar to what a user liked, and predict what they will like next.

One common way to spot unusual examples turns similarity around: an anomaly is an example that is far from all the others.

Not everything is a combination. Reinforcement learning, where a system learns which action to take from rewards, brings genuinely new ideas. But even there, you will recognise many of the pieces.

*On screen:* Tiles combine like equations: similarity + sorting = ranking; similarity + prediction = recommendation; one dot far from a cluster; RL marked as new.

## 5. Everywhere in Language Technology

These ideas appear everywhere in Language Technology.

Spam filtering and sentiment analysis are classification. Part of speech tagging and named entity recognition are classification too, combined with sequence prediction.

Search engines combine similarity with ranking. Recommendation systems combine similarity and prediction. Machine translation and summarisation are generation.

Question answering with RAG is retrieval plus generation. And a chatbot can use all three: classification, retrieval and generation.

*On screen:* A table builds: Language Technology topic, then its ML task shape as coloured tags.

## 6. Same ideas, more power

So, where do we go from here? The rest of the programme develops these same ideas further.

Our small classifier becomes a neural classifier, and later a transformer. Comparing features becomes embeddings and vector search. Distance-based grouping becomes topic discovery and corpus exploration.

A simple decision tree grows into random forests and gradient boosting. Counting previous contexts becomes transformers and large language models. And simple comparison becomes retrieval with BM25, dense retrieval and RAG.

*On screen:* Three columns: idea, what we did in the bridge, what it becomes later in the programme.

## 7. Next

You will learn richer ways to represent data, more powerful models, how to evaluate and improve them, larger datasets, and more realistic applications.

Although the methods become more sophisticated, the underlying ideas remain surprisingly familiar.

Next, we put everything together in one complete project: from a real dataset, all the way to a decision we can trust.

*On screen:* Five growth arrows; the key sentence highlighted; end card: Next, a full ML pipeline.
