# Video 3.2 · First ML pipeline, part 2: numbers, baseline, model

Narration script, one section per scene. The *On screen* lines describe the animation. The draft videos use a temporary synthetic voice; these words are what gets recorded.

## 1. Q5: Numbers

Our data are clean and split. But there is a problem: our features are categories, like convex, smooth or brown. Many models can only work with numbers.

Could we simply number them? Bell is zero, conical one, convex two, flat three, knobbed four, and sunken five.

To the model, these are real numbers. Sunken is now bigger than bell. And convex is twice as far from bell as conical is. We invented an order that does not exist.

*On screen:* Six cap shapes on a number line 0–5; arrows show fake 'bigger' and 'twice as far'.

## 2. One-hot encoding

A better way: give each category its own column. Is it bell-shaped? Yes or no. Is it convex? Yes or no.

A one means yes, a zero means no. This is called one-hot encoding, and it adds no fake order.

Our 21 features become 112 yes or no columns. The same mushrooms, in a new representation.

*On screen:* One cap-shape column expands into bell / convex / flat columns of 1s and 0s; a counter goes 21 → 112.

## 3. Data leakage

One important detail. The encoder learns which categories exist from the training data only. Then it applies the same columns to the test data, without learning anything from it.

If information from the test set sneaks into the building process, our results look better than they really are. This is called data leakage.

The rule: learn from the training data. Keep the test data for testing.

*On screen:* The encoder box reads from the training set; the locked test set only receives a transform arrow.

## 4. Q6: Baseline

Question six: what should our model have to beat? Imagine the laziest strategy possible: always predict the most common class.

In our training data, that is edible. So this baseline says edible for every single mushroom.

On the test set, it is right 51.88 percent of the time, without learning anything. Any real model should do clearly better than that.

*On screen:* A lazy robot stamps 'edible' on every mushroom; an accuracy bar fills to 51.88%.

## 5. Q7: Which model?

Question seven: which model should we use? There are many: linear models, nearest neighbours, decision trees, and more. You do not need to memorise them. Knowing where to look matters more.

We pick a simple one: logistic regression. Despite its name, it is used for classification.

It estimates a probability. If the probability of poisonous is 0.5 or more, it predicts poisonous. Otherwise, edible. We train it with fit, on the training set only.

Next part: the moment of truth. How good is our model, really?

*On screen:* A shelf of model cards; logistic regression is picked. A probability bar with a 0.5 threshold line.
