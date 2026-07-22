# ML for Language Technology

A lightweight bridge into Machine Learning for NLP, designed for Language Technology / Computational Linguistics students.

This project is meant to help students understand the map before the Machine Learning in NLP course becomes technically demanding. It focuses on short explanations, small notebooks, and simple examples that connect everyday machine learning ideas to language technology.

## Goal

The goal is not to replace a machine learning course.

The goal is to make the first steps easier by explaining:

- why machine learning is useful
- what kinds of tasks ML can solve
- how data becomes examples
- how language becomes numbers
- how models learn patterns
- how predictions are checked
- why language creates special difficulties

## Core Idea

```text
real-world problem
    -> data
    -> representation
    -> model
    -> prediction
    -> checking
    -> error analysis
```

## Repository Structure

```text
ml-for-language-technology/
|
|-- README.md
|-- docs/
|   |-- project_overview.md
|   |-- video_plan.md
|   `-- notebook_plan.md
|
|-- videos/
|   `-- video_1_what_is_ml/
|       |-- README.md
|       |-- script.md
|       |-- notes.md
|       `-- slides/
|
|-- notebooks/
|   |-- README.md
|   |-- 01_what_can_ml_do.ipynb
|   |-- 02_from_problem_to_dataset.ipynb
|   |-- 03_text_to_numbers.ipynb
|   |-- 04_vectors_embeddings.ipynb
|   `-- 05_learning_evaluation.ipynb
|
|-- deep_math/
|   |-- README.md
|   |-- linear_algebra/
|   |-- calculus/
|   `-- probability_statistics/
|
|-- student_handout/
|   `-- README.md
|
`-- assets/
    |-- images/
    `-- diagrams/
```

## Student-Facing Video Pipeline

The student-facing material should stay lightweight. Most videos should be around 8-12 minutes.

### Core Videos

1. **What is machine learning, and why do Language Technology students need it?**
2. **What kinds of tasks can ML solve?**
3. **From problem to dataset to model**
4. **Text to numbers: tokens, IDs, and vectors**
5. **What does it mean for a model to learn?**
6. **How do we know if a model works?**

### Optional Supporting Videos

- working with Colab, VS Code, notebooks, and server folders
- vectors, embeddings, Euclidean distance, and cosine similarity
- PyTorch `Dataset` and `DataLoader`
- linguistic error analysis

## ML Task Families

The project introduces ML through everyday task types before connecting them to NLP.

| Task family | Question | Everyday example | Language Technology example |
|---|---|---|---|
| Classification | Which category? | Sorting fruit | POS tagging, topic classification |
| Regression | What number? | Predicting rent | Readability score |
| Clustering / similarity | Which things are close? | Grouping songs | Document clustering |
| Ranking / retrieval | Which comes first? | Ranking restaurants | Search, RAG retrieval |
| Recommendation | What should we suggest? | Music recommendation | Learning-resource recommendation |
| Generation | What can we create? | Meal plan | Summarization, translation, dialogue |
| Sequence prediction | What comes next? | Next song | Next-token prediction |
| Anomaly detection | What is unusual? | Strange transaction | Spam or unsafe output |

## Notebooks

The notebooks are small guided examples. They should not feel like heavy tutorials.

Planned notebooks:

1. **What can ML do?**
   - everyday mini examples of different ML task families
2. **From problem to dataset**
   - examples, labels, features, train/test split
3. **Text to numbers**
   - tokenization, vocabulary, token IDs, simple vectors
4. **Vectors and embeddings**
   - one-hot vectors, embeddings, distance, similarity
5. **Learning and evaluation**
   - prediction, mistakes, repeated improvement, checking results

## Deep Math Track

The deeper math notes are mainly for building stronger understanding behind the simple explanations.

Planned areas:

- linear algebra for vectors and embeddings
- calculus for learning and gradient descent
- probability/statistics for prediction and evaluation

## Status

Work in progress.

The first focus is:

> Video 1: What is machine learning, and why do Language Technology students need it?

## Intended Use

Students can use this as preparation before Machine Learning in NLP.

The material is designed to make the official course easier to enter, not to replace it.
