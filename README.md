# ML for Language Technology

Short, visual explanations of machine learning for Language Technology and Computational Linguistics students, with a notebook for every idea so you can try it yourself.

The goal is not to replace a full ML course. It is to make the first contact with ML feel less sudden: a simple map first (what ML is, what kinds of problems it solves, how a full workflow fits together), then, step by step, all the way down to building a neural network and a transformer from scratch.

**Intuition first, details later.** Every video takes one idea, shows it working on a tiny example, and hands you a notebook to play with.

**Watch on YouTube:** [youtube.com/@joelvazquez-AI](https://www.youtube.com/@joelvazquez-AI)

**Try git without breaking anything:** [open the git playground](https://joel-vazquez-lopez.github.io/ml-for-language-technology/playgrounds/git/) (runs in your browser, nothing to install), and keep the [git commands cheat sheet](docs/git-cheatsheet.md) next to it

**Recommended videos:** [beginner-friendly videos by other creators](docs/recommended-videos.md), matched to each episode

## Start here

1. Watch [Episode 0](https://youtu.be/OGY4ru4S_bE) (git and GitHub), [Episode 0.5](https://youtu.be/32Ctzy1inVU) (everyday git commands) and [Episode 0.9](https://youtu.be/y9YDu2IWlXc) (Jupyter notebooks).
2. Open [`notebook_0_your_first_notebook.ipynb`](notebooks/00_getting_started/notebook_0_your_first_notebook.ipynb) in Colab, using the button in the table below. Nothing to install.
3. Then follow the videos in order. Each one points to its notebook.
4. Want another explanation of an idea? Check the [recommended videos](docs/recommended-videos.md) for that episode.

## The student bridge (Layer 1)

| # | Video | Notebook | Topics |
| --- | --- | --- | --- |
| 0 | [Git and GitHub, explained visually](https://youtu.be/OGY4ru4S_bE) ▶ | – | [topics](videos/00_getting_started/episode_0_git_and_github.md) |
| 0.5 | [Everyday git commands (and the ones that can hurt)](https://youtu.be/32Ctzy1inVU) ▶ | [git playground](https://joel-vazquez-lopez.github.io/ml-for-language-technology/playgrounds/git/) | [topics](videos/00_getting_started/episode_0_5_everyday_git_commands.md) |
| 0.9 | [Jupyter notebooks: run your first cell](https://youtu.be/y9YDu2IWlXc) ▶ | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Joel-Vazquez-Lopez/ml-for-language-technology/blob/main/notebooks/00_getting_started/notebook_0_your_first_notebook.ipynb) | [topics](videos/00_getting_started/episode_0_9_jupyter_notebooks.md) |
| 1 | What is machine learning? | – | [topics](videos/01_what_is_machine_learning/video_1_what_is_machine_learning.md) |
| 2.1 | Classification: which category? | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Joel-Vazquez-Lopez/ml-for-language-technology/blob/main/notebooks/02_ml_tasks/01_classification/notebook_1_classification.ipynb) | [topics](videos/02_ml_tasks/video_2_1_classification.md) |
| 2.2 | Regression: what number? | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Joel-Vazquez-Lopez/ml-for-language-technology/blob/main/notebooks/02_ml_tasks/02_regression/notebook_2_regression.ipynb) | [topics](videos/02_ml_tasks/video_2_2_regression.md) |
| 2.3 | Similarity and clustering: which are alike? | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Joel-Vazquez-Lopez/ml-for-language-technology/blob/main/notebooks/02_ml_tasks/03_similarity_or_clustering/notebook_3_similarity_and_clustering.ipynb) | [topics](videos/02_ml_tasks/video_2_3_similarity_and_clustering.md) |
| 2.4 | Decision trees: which questions to ask? | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Joel-Vazquez-Lopez/ml-for-language-technology/blob/main/notebooks/02_ml_tasks/04_decision_trees/notebook_4_decision_trees.ipynb) | [topics](videos/02_ml_tasks/video_2_4_decision_trees.md) |
| 2.5 | Generation: what comes next? | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Joel-Vazquez-Lopez/ml-for-language-technology/blob/main/notebooks/02_ml_tasks/05_generation_or_sequence_prediction/notebook_5_generation_sequence_prediction.ipynb) | [topics](videos/02_ml_tasks/video_2_5_generation.md) |
| 2.6 | Putting the pieces together | – | [topics](videos/02_ml_tasks/video_2_6_putting_the_pieces_together.md) |
| 3.1 | First ML pipeline, part 1: the problem and the data | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Joel-Vazquez-Lopez/ml-for-language-technology/blob/main/notebooks/03_full_pipeline/from_data_to_decisions_first_ml_pipeline.ipynb) | [topics](videos/03_full_pipeline/video_3_1_problem_and_data.md) |
| 3.2 | Part 2: numbers, baseline, model | same notebook | [topics](videos/03_full_pipeline/video_3_2_numbers_baseline_model.md) |
| 3.3 | Part 3: is the model good? | same notebook | [topics](videos/03_full_pipeline/video_3_3_is_the_model_good.md) |

Video links will be added here as each episode goes up on [the YouTube channel](https://www.youtube.com/@joelvazquez-AI).

The five task notebooks are intentionally small. Each one shows a different kind of answer an ML system can give:

| Notebook | Main question |
| --- | --- |
| Classification | Which category does this belong to? |
| Regression | What number should we predict? |
| Similarity / Clustering | Which examples are alike or belong together? |
| Decision Trees | Which questions help us make a decision? |
| Generation / Sequence Prediction | What comes next? |

The full pipeline notebook then puts everything together in one workflow:

```text
problem -> data -> representation -> train/test split -> model -> prediction -> evaluation -> improvement
```

## Practice without risk: the git playground

[The git playground](https://joel-vazquez-lopez.github.io/ml-for-language-technology/playgrounds/git/) is a git simulator that runs in the browser. You type real git commands, watch the commit graph, branches and a pretend GitHub update live, and try the dangerous ones (`reset --hard`, `push --force`) where nothing can break. Open it from the link above, or download [`playgrounds/git/index.html`](playgrounds/git/index.html) and open it in any browser, even offline. The terminal behaves like a normal one (`ls`, `cd`, `cat`, `touch`, Tab completion, arrow keys for history), and the [git commands cheat sheet](docs/git-cheatsheet.md) lists every useful command, including the ones the playground does not simulate.

## Running the notebooks on your own computer

Colab needs nothing installed. To run everything locally instead:

```bash
git clone https://github.com/Joel-Vazquez-Lopez/ml-for-language-technology.git
cd ml-for-language-technology
pip install -r requirements.txt
jupyter lab
```

Before experimenting, make your own copy of a notebook (for example `my_notebook_1.ipynb`), so `git pull` can bring in course updates without merge conflicts.

## Repository layout

```text
ml-for-language-technology/
|-- notebooks/        practice notebooks, one folder per section
|   |-- 00_getting_started/
|   |-- 02_ml_tasks/
|   `-- 03_full_pipeline/
|-- videos/           what each video covers: key topics and words to know
|-- videos/           slide decks used in the videos
|-- playgrounds/      interactive pages (git playground)
|-- docs/             roadmap, papers series, recommended videos
|-- specializations/  community tracks, plus a template to start your own
|-- CONTRIBUTING.md   how to ask, fix and build
`-- requirements.txt
```

## What comes next

The project grows in three layers, plus two extra series:

- **Layer 1 · Student bridge** (this page): what ML is, the main task types, one full pipeline.
- **Layer 2 · Deep understanding:** the maths toolkit, data done properly, classic models rebuilt from scratch, a neural network from scratch, embeddings and language models, and a small transformer built and trained piece by piece.
- **Layer 3 · Language Technology projects:** language identification, sentiment analysis, document and semantic search, NER, a tiny autocomplete, a small RAG system and more.
- **Papers that shaped NLP and AI:** landmark papers explained right after you have built their idea yourself, then an ongoing series of interesting papers.
- **AI specialization:** AI beyond language, using AI well, and AI and society.

The full plan is in [`docs/roadmap.md`](docs/roadmap.md), and the paper list in [`docs/papers.md`](docs/papers.md).

## Questions

Stuck on a notebook, or something in a video didn't click? Ask in [Discussions → Q&A](https://github.com/Joel-Vazquez-Lopez/ml-for-language-technology/discussions/categories/q-a). Answers there stay findable for everyone who gets stuck in the same place. Found something broken? [Open an issue](https://github.com/Joel-Vazquez-Lopez/ml-for-language-technology/issues/new/choose).

## Make it your own

The core course is the shared foundation. If you want to go further in one direction (a field, a language, a kind of model), build a **specialization**: fork the repository, copy [`specializations/_template/`](specializations/_template/), and grow your own track on top of the course. Tracks can stay in your fork, or come back here through a pull request.

See [`specializations/`](specializations/) for the current tracks and [CONTRIBUTING.md](CONTRIBUTING.md) for how it works. Not sure an idea fits? Propose it in [Discussions → Ideas](https://github.com/Joel-Vazquez-Lopez/ml-for-language-technology/discussions/categories/ideas).

## Who this is for

Mainly Language Technology / Computational Linguistics students who know some Python and NLP basics but do not yet feel comfortable with machine learning. It is meant to help with questions like:

- What is machine learning actually doing?
- What kind of answer does a model produce?
- Why do different ML tasks feel related?
- How does data go into a model and come out as a prediction?
- Where do these ideas appear later in NLP and Language Technology?

## Licence and credits

- **Code:** [MIT](LICENSE). **Everything else** (notebook text, video topics, slides, docs, videos): [CC BY 4.0](LICENSE-CONTENT.md). Reuse it in your own teaching; just give credit.
- **Mushroom data** (full pipeline notebook): Mushroom [Dataset]. (1981). UCI Machine Learning Repository. https://doi.org/10.24432/C5959T, licensed under CC BY 4.0.
- **Made with AI help:** [Claude](https://claude.ai) (Anthropic) was used to create the animations in the videos and to organize this repository.

## Status

Layer 1 is complete in draft: 13 videos with temporary narration, all notebooks, and the git playground. Final narration and YouTube uploads come next, then the first batch of Layer 2.
