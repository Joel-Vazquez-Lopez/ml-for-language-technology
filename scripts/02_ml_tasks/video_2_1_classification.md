# Video 2.1 · Classification

Narration script, one section per scene. The *On screen* lines describe the animation. The draft videos use a temporary synthetic voice; these words are what gets recorded.

## 1. Intro

Your phone gets notifications all day. Your train is leaving. A payment went through. A friend wants coffee.

Without thinking, you know what kind of message each one is. Can a computer learn to do the same?

This is called classification. The input is a message. The output is one category: travel, health, finance, school, shopping or personal.

*On screen:* Notifications pop up on a phone; each flies into one of six category bins.

## 2. Labeled examples

To learn, the computer needs examples. So we write fifty notifications, and give each one the right category.

Your train leaves from platform 3: that is travel. Your card payment was approved: finance. Can we meet for coffee after class: personal.

A message together with its correct category is called a labeled example. The label is the answer we want the system to learn.

*On screen:* A table builds row by row: message | label, with coloured label chips.

## 3. Tokens

But a computer cannot read a sentence the way we do. So first, we split each message into small pieces called tokens.

We also make everything lowercase, so that Your with a capital Y and your count as the same word.

Your train leaves from platform 3 at 18:40 becomes: your, train, leaves, from, platform, 3, at, 18:40, and the full stop.

*On screen:* A sentence breaks apart into token chips; the capital Y drops to lowercase.

## 4. Words to numbers

Now we need numbers. Our idea is very simple: for each category, count how many times each word appears.

Train, flight, gate and boarding only appear in travel messages. Payment appears four times in finance, and nowhere else. And small words like your appear almost everywhere.

This table of counts is our whole model. It is a numerical picture of what each category usually sounds like.

*On screen:* A word-by-category count table fills in; distinctive words light up in one column, 'your' spreads across all.

## 5. Prediction

Now a new message arrives, one the system has never seen: Your card payment was declined.

For each category, we add up the counts of its words. Finance gets the highest score: twenty three. So the prediction is finance.

We try six new messages, and five out of six come out right.

*On screen:* Score bars grow per category for the new message; finance wins. Then six test messages get predictions with ticks and one cross.

## 6. A mistake

Look at the mistake. Your assignment is due on Friday was predicted as finance, not school.

The word assignment does point to school. But your appears seven times in finance messages and only four times in school ones, and due only appears in finance, in rent payment is due tomorrow. The small words outvote the important one.

That is normal. Simple models make simple mistakes, and later we will see smarter ways to represent text.

*On screen:* The score race for the assignment message: school pulls ahead on 'assignment', then finance overtakes on 'your' and 'due'.

## 7. Recap

So, we built our first classifier. It learned from labeled examples, turned text into numbers, compared a new message with what it learned, and picked the most likely category.

It is tiny, but modern systems follow the same steps. In the notebook, you can change the messages and see what happens.

Next: what if the answer is not a category, but a number?

*On screen:* Four-step loop: learn from examples, represent as numbers, compare, predict.
