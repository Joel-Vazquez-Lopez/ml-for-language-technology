# ML for Language Technology

A lightweight video and notebook bridge into Machine Learning for Language Technology students.

This repository is meant to help students understand the main ideas before the Machine Learning in NLP course becomes technically demanding. The material should stay simple, practical, and easy to follow: short videos first, small Colab notebooks when a concrete example helps.

## Goal

The goal is not to replace the course.

The goal is to make the first steps easier by showing:

- why machine learning is useful for language problems
- what kinds of tasks ML can solve
- how the same basic pipeline appears in different ML problems
- how examples become data for a model
- how students can start experimenting in notebooks

## Structure

```text
ml-for-language-technology/
|
|-- README.md
|
|-- videos/
|   |-- 01_what_is_machine_learning/
|   `-- 02_ml_tasks/
|       |-- 01_classification/
|       |-- 02_regression/
|       |-- 03_similarity_or_clustering/
|       |-- 04_ranking_retrieval_or_recommendation/
|       `-- 05_generation_or_sequence_prediction/
|
`-- notebooks/
    `-- 02_ml_tasks/
        |-- 01_classification/
        |-- 02_regression/
        |-- 03_similarity_or_clustering/
        |-- 04_ranking_retrieval_or_recommendation/
        `-- 05_generation_or_sequence_prediction/
```

## Video Plan

### 1. What Is Machine Learning?

This first video gives students a mental model of machine learning before formulas, loss functions, vectors, or evaluation metrics appear.

It should explain:

- a simple everyday problem
- why rules can become difficult
- the basic idea of learning from examples
- the general ML pipeline
- where this appears in Language Technology

### 2. ML Task Types

The second section is divided into five short videos. Each video introduces one task type with a small, concrete example.

1. **Classification**
   - Question: Which category does this belong to?
   - Example: choosing whether a short message asks for study help, technical help, deadline help, or general information.

2. **Regression**
   - Question: What number should we predict?
   - Example: estimating how difficult a text is to read.

3. **Similarity or Clustering**
   - Question: Which things are close to each other?
   - Example: grouping similar questions or finding similar texts.

4. **Ranking, Retrieval, or Recommendation**
   - Question: Which result should come first?
   - Example: choosing the most relevant answer, resource, or document.

5. **Generation or Sequence Prediction**
   - Question: What should come next, or what text should be produced?
   - Example: predicting the next word, creating a short answer, or rewriting text.

## Notebooks

Notebooks are added only when they support a video with a practical example.

The first notebook for this section is:

- `notebooks/02_ml_tasks/01_classification/`

Each notebook should stay small enough for students to explore at their own pace in Colab.

## Status

Work in progress.

Final videos and notebooks will be added as they are prepared.

## Intended Use

Students can use this as preparation before Machine Learning in NLP.

The material is designed to make the official course easier to enter.
