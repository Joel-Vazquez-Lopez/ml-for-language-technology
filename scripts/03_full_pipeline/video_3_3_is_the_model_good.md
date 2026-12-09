# Video 3.3 · First ML pipeline, part 3: is the model good?

Narration script, one section per scene. The *On screen* lines describe the animation. The draft videos use a temporary synthetic voice; these words are what gets recorded.

## 1. Q8: Predict

Our model is trained. Now we use the test set: the 1,625 mushrooms we kept aside.

We ask for a prediction for each one, and compare with the true answers. Edible, edible. Poisonous, poisonous.

*On screen:* The test set unlocks; rows of actual vs predicted with matching ticks.

## 2. Q9: Accuracy

Accuracy asks: what share of the predictions were correct? The baseline got 51.88 percent. Our logistic regression got 100 percent.

Perfect? When a result looks this good, stop and ask questions. Did test information leak into training? Does one feature make it too easy? Would it work on mushrooms from another forest?

*On screen:* Two bars: 51.88% and 100%; question marks orbit the 100%.

## 3. Confusion matrix

Also, accuracy treats every mistake the same. But calling an edible mushroom poisonous only wastes a mushroom. Calling a poisonous one edible could kill someone.

A confusion matrix shows both: what the true class was, and what the model predicted. Four boxes.

We call poisonous the positive class. Then we get true positives, true negatives, false positives, and the dangerous one: false negatives, poisonous mushrooms predicted as edible.

*On screen:* A 2×2 grid labelled actual vs predicted; the false-negative box glows red.

## 4. A simpler model

Our logistic regression makes no mistakes on this test set. So to see these tools at work, we try a deliberately simple decision tree, only two levels deep.

Its accuracy is 92 percent. Sounds good. But its confusion matrix shows 128 poisonous mushrooms predicted as edible.

*On screen:* Accuracy bars for baseline, tree and logistic regression; the tree's confusion matrix fills: 843, 0, 128, 654.

## 5. Precision and recall

Precision asks: of the mushrooms we called poisonous, how many really were? For the tree: 100 percent.

Recall asks: of all the poisonous mushrooms, how many did we catch? Only about 84 percent.

The tree never raises a false alarm, but it lets dangerous mushrooms slip through. Different metrics answer different questions, and the right one depends on the problem.

*On screen:* Precision and recall shown as two highlighted slices of the confusion matrix with their percentages.

## 6. Q10: Are we done?

So, are we done? Not necessarily. A great score on one test set is not proof of a reliable system. A different split, or mushrooms from another region, could change the picture.

And one rule outside the notebook: never decide whether to eat a wild mushroom based on a model, or a video. Ask an expert.

Here is the pipeline we built: define the problem, understand and prepare the data, split it, transform the features, build a baseline, choose and train a model, predict, evaluate, and question the result.

Every project looks a bit different, but these questions stay the same. See you in the next one.

*On screen:* The full pipeline drawn as a vertical flow, each step lighting up; a red safety card for the mushroom rule.
