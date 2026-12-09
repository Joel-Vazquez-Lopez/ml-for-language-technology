# Video 2.4 · Decision trees

Narration script, one section per scene. The *On screen* lines describe the animation. The draft videos use a temporary synthetic voice; these words are what gets recorded.

## 1. Intro

Think of an animal. Now I ask you: is it domestic? Does it lay eggs? Does it swim? After a few questions, I can guess it.

Games like Akinator work like this. But how do you decide which question to ask first? That is exactly what a decision tree learns.

*On screen:* Question bubbles appear one by one; a set of animal tiles shrinks to one.

## 2. Features

We have twelve animals: eagle, penguin, chicken, duck, cat, dog, elephant, shark, dolphin, frog, bat and butterfly.

Each one is described with seven yes or no features: feathers, fur, flies, swims, four legs, lays eggs, and domestic. One means yes, zero means no.

Just like the fruits in the first video, these are features. The animal's name is the label.

*On screen:* A grid: 12 animals × 7 features filled with 1s and 0s.

## 3. Which question?

Imagine building the game yourself. Every answer removes some animals, until only one is left.

With twelve animals, you could design the questions by hand. With thousands, choosing the best question becomes very hard.

A decision tree learns the sequence of questions automatically, from the data.

*On screen:* Asking 'Does it have feathers?' splits the tiles into two groups; then the tiles multiply into a crowd.

## 4. The learned tree

We create the model, train it with fit, and look at what it learned.

The first question it chose is: is it domestic? That splits our twelve animals into four domestic ones and eight wild ones.

Then every branch asks its own next question: lays eggs, feathers, swims, four legs. Until every path ends with exactly one animal.

*On screen:* The real learned tree grows from the root 'domestic?' down to 12 leaves.

## 5. Let's play

Let's play. I am thinking of the shark. Domestic? No. Lays eggs? Yes. Feathers? No. Swims? Yes. Four legs? No.

The tree arrives at: shark.

The order of the questions was not random. The model learned it from the examples.

*On screen:* A highlighted path travels through the tree, answer by answer, ending on 'Shark'.

## 6. Where trees are used

Decision trees work whenever a problem can be solved with a sequence of decisions: spam or not spam, the sentiment of a review, the language of a text, or the topic of a document.

And because you can read the questions, you can see why the model decided what it decided.

Next: what comes after this word?

*On screen:* Chips for spam, sentiment, language and topic, each with a tiny tree icon.
