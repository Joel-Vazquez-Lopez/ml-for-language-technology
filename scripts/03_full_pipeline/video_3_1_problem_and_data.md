# Video 3.1 · First ML pipeline, part 1: the problem and the data

Narration script, one section per scene. The *On screen* lines describe the animation. The draft videos use a temporary synthetic voice; these words are what gets recorded.

## 1. Intro

Congratulations. It is your first day as a machine learning intern.

A team of field researchers walks in. For weeks, every time they found a mushroom, they recorded its shape, colour, odour and habitat, and whether it was edible or poisonous.

Their question: can we build a system that predicts whether a mushroom we have never seen is edible or poisonous? In this mini series, we build it step by step, and ask the right question at every step.

*On screen:* An office door, a clipboard of field notes, a mushroom with a question mark.

## 2. Q1: Do we need ML?

Question one: do we actually need machine learning? Could we just write rules, like with the fruit?

If the mushroom is white, it is edible. Sounds reasonable? Here are two white mushrooms. One is a field mushroom, which is edible. The other is a destroying angel, which is deadly.

Simple rules break quickly. When many features matter at once, learning patterns from examples makes sense.

*On screen:* Two near-identical white mushrooms; one gets a teal tick, the other a red skull warning.

## 3. Q2: What data?

Question two: what data do we actually have? The researchers send us their notes.

Look closely. White, written once with a capital W. Woods in one row, forest in another. A question mark. Some cells empty.

Real-world data rarely arrive ready for machine learning. Some problems are easy to fix. Others need questions: does the question mark mean unknown, or unsure?

*On screen:* A messy table; problem cells get circled one by one.

## 4. Existing datasets

Luckily, we do not always have to collect everything ourselves. Places like Kaggle, Hugging Face and the UCI Machine Learning Repository share datasets.

UCI has a mushroom dataset: 8,124 mushrooms, with 22 features each. But the values look like this: x, s, n, t, p.

What do they mean? The documentation tells us: for cap shape, x means convex. For cap colour, n means brown. And the labels: e for edible, p for poisonous. A dataset is only useful if you understand it.

*On screen:* A clean coded table; a documentation card decodes the letters.

## 5. Q3: Features and target

Question three: what exactly are we predicting? We split the table into two parts.

The features, called X: everything we know about the mushroom. And the target, called y: the answer we want to predict, edible or poisonous.

*On screen:* The table splits: a wide X block and a single y column.

## 6. Q4: Ready?

Question four: are the data ready? We check a few things.

Missing values: the stalk root feature is missing for almost one third of the mushrooms. Deleting all those mushrooms would throw away a lot of data, so here we remove that feature instead. That is a choice, not a rule.

Duplicates: none. And the classes: slightly more edible than poisonous, but both well represented.

Why does that matter? Imagine 8,000 edible mushrooms and only 100 poisonous ones. A model that always says edible would be right almost 99 percent of the time, and completely useless. High accuracy does not always mean a good model.

*On screen:* A checklist: missing (30.5% bar), duplicates (0), balance (two bars: 4,208 vs 3,916), then an imbalanced 8,000 vs 100 bar.

## 7. Train and test

One more thing. The researchers asked about unseen mushrooms. If we test on mushrooms the model already learned from, a good score tells us nothing about new ones.

So we split the data: 6,499 mushrooms for training, and 1,625 kept aside for testing. The test set is a small simulation of the future.

Next part: turning mushrooms into numbers, and a baseline to beat.

*On screen:* A bar of 8,124 dots splits 80/20 into training and a locked test set.
