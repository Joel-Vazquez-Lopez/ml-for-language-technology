# ML for Language Technology

A small bridge project for students who are about to meet Machine Learning in Language Technology.

The goal is not to replace a full ML course. The goal is to make the first contact with ML feel less sudden by giving students a simple map first: what ML is, what kinds of problems it can solve, and how a complete ML workflow fits together.

## Who This Is For

This material is mainly for Language Technology / Computational Linguistics students who already know some Python and NLP basics, but may not yet feel comfortable with machine learning.

It is meant to help with questions like:

- What is machine learning actually doing?
- What kind of answer does a model produce?
- Why do different ML tasks feel related?
- How does data go into a model and come out as a prediction?
- Where do these ideas appear later in NLP and Language Technology?

## Current Structure

```text
ml-for-language-technology/
|
|-- README.md
|
|-- videos/
|   |-- 01_what_is_machine_learning/
|   |   `-- video_1_what_is_machine_learning.key
|   |
|   `-- 02_ml_tasks/
|       `-- video_2_summary.key
|
|-- notebooks/
|   |-- 02_ml_tasks/
|   |   |-- 01_classification/
|   |   |-- 02_regression/
|   |   |-- 03_similarity_or_clustering/
|   |   |-- 04_decision_trees/
|   |   `-- 05_generation_or_sequence_prediction/
|   |
|   `-- 03_full_pipeline/
|
`-- scripts/
```

## Suggested Order

### 1. What Is Machine Learning?

Start with:

- `videos/01_what_is_machine_learning/video_1_what_is_machine_learning.key`

This introduces the basic idea:

> Machine learning learns useful patterns from examples when writing every rule by hand becomes too limited.

### 2. What Can Machine Learning Do?

Then move through the five small notebooks:

1. `notebooks/02_ml_tasks/01_classification/`
2. `notebooks/02_ml_tasks/02_regression/`
3. `notebooks/02_ml_tasks/03_similarity_or_clustering/`
4. `notebooks/02_ml_tasks/04_decision_trees/`
5. `notebooks/02_ml_tasks/05_generation_or_sequence_prediction/`

These notebooks are intentionally small. Each one shows a different kind of output a machine learning system can produce:

| Notebook | Main question |
| --- | --- |
| Classification | Which category does this belong to? |
| Regression | What number should we predict? |
| Similarity / Clustering | Which examples are alike or belong together? |
| Decision Trees | Which questions help us make a decision? |
| Generation / Sequence Prediction | What comes next? |

After the notebooks, use:

- `videos/02_ml_tasks/video_2_summary.key`

This closes the section by showing that later ML and NLP topics often reuse these same task shapes with more powerful methods.

### 3. From Data to Decisions

Then use:

- `notebooks/03_full_pipeline/from_data_to_decisions_first_ml_pipeline.ipynb`

The first five notebooks show separate task types. This notebook shows one fuller workflow:

```text
problem -> data -> representation -> train/test split -> model -> prediction -> evaluation -> improvement
```

This is the point where the material becomes a little more serious, but still tries to keep the explanation beginner-friendly.

## Planned Extensions

This project can grow in three layers.

### Layer 1: Student Bridge

The current material belongs here.

Purpose:

- make ML less scary before the course
- explain the main task types
- show the full pipeline once
- keep the language simple and practical

### Layer 2: Deep Understanding

This layer will go deeper into the maths and mechanics behind ML.

Possible topics:

- vectors and matrices
- distance and similarity
- baselines
- train/test split
- loss functions
- gradient descent
- logistic regression by hand
- neural networks by hand
- backpropagation
- embeddings
- attention
- transformers by hand
- evaluation metrics
- TF-IDF
- overfitting and regularisation

### Layer 3: Language Technology Projects

This layer will apply ML to practical Language Technology problems.

Possible projects:

- text classification
- POS tagging
- named entity recognition
- document search with TF-IDF
- semantic search with embeddings
- text clustering for topic discovery
- small RAG system
- language identification
- readability prediction
- sentiment analysis with baseline vs ML model
- tiny autocomplete system
- NLP model error analysis

## Status

The first bridge version is in progress and already contains the introduction, the five task notebooks, the Section 2 summary, and one full pipeline notebook.

Some wording and small notebook details may still be polished before final recording.
