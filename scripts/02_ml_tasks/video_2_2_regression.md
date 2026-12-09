# Video 2.2 · Regression

Narration script, one section per scene. The *On screen* lines describe the animation. The draft videos use a temporary synthetic voice; these words are what gets recorded.

## 1. Intro

How long will this download take? Your computer guesses before it is done. So does your map app, when it says you will arrive in twenty minutes.

This time, the answer is not a category. It is a number. Predicting a number is called regression.

*On screen:* A progress bar with a changing time estimate; a map pin with an arrival time.

## 2. Examples

Again, we start with examples: eighteen downloads that already finished. For each one, we know the file size, the internet speed, and how long it took.

Lecture slides: one hundred megabytes, at twenty megabits per second, took forty one seconds. A documentary: nine hundred megabytes at the same speed, about six minutes.

Notice: no tokenization this time. Our inputs are already numbers, so the computer can use them directly. The file name is only there so we can read the table.

*On screen:* A table of downloads: file, size, speed, time. Size and speed glow as inputs, time as the output.

## 3. Patterns

Let's draw the data. File size goes along the bottom, download time goes up.

Bigger files take longer. And each speed makes its own line of points: the faster the internet, the flatter the line.

*On screen:* Scatter plot builds point by point, coloured by speed: 20, 40, 60, 80 megabits per second.

## 4. Training

This time, we do not build the model by hand. We use a real one from a library called scikit-learn: linear regression.

We give it the inputs, usually called X, and the answers, usually called y. Then we call fit. This is training: the model searches for the rule that best matches all eighteen downloads.

The rule it learns is simple: start at about one hundred ten seconds, add a fifth of a second for every megabyte, and subtract a little more than two seconds for every extra megabit of speed.

*On screen:* X and y slide into a model box labelled fit; the learned formula appears: time = 110 + 0.21 × size − 2.27 × speed.

## 5. Prediction

Now we give it six new downloads it has never seen, and ask for estimates.

A software update, nine hundred megabytes at sixty: about one hundred sixty four seconds. A linguistics corpus at eighty: about sixty five seconds.

Some estimates are close, others are not. A two hundred megabyte video at twenty gets one hundred seven seconds, but similar downloads in our data took around eighty.

That is because the real relationship is curved, and this model can only learn straight-line rules. The estimates are useful, but not perfect. Checking how good predictions are is something we will come back to.

*On screen:* New points appear with predicted times; for the 200 MB file the prediction marker sits above where the real points suggest.

## 6. Recap

So: regression predicts a number. We learned from examples, trained a model with fit, and asked it to predict new cases.

Classification picks a category. Regression gives a number. Next: what if there is no answer at all, and we just want to find what belongs together?

*On screen:* Side by side: classification → a category chip; regression → a number.
