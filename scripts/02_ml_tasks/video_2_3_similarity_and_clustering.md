# Video 2.3 · Similarity and clustering

Narration script, one section per scene. The *On screen* lines describe the animation. The draft videos use a temporary synthetic voice; these words are what gets recorded.

## 1. Intro

When you finish a book you love, you want another one like it. But what does like it mean for a computer?

In this video, we compare books, find the most similar ones, and let the computer discover groups on its own.

*On screen:* A stack of book spines; one glows and others drift closer or further.

## 2. Features

We describe twenty four books with four numbers: the number of pages, the year it was published, the number of chapters, and whether it is part of a series.

Harry Potter and the Philosopher's Stone: three hundred fifty two pages, published in 1997, seventeen chapters, part of a series.

Again, no tokenization. Everything is already a number.

*On screen:* A book card turns into four numbers: 352 pages, 1997, 17 chapters, series = 1.

## 3. Distance

Now each book becomes a point. With two features we can draw it: pages along the bottom, publication year going up.

Books close together have similar numbers. The distance between two points tells us how different they are: small distance, similar books.

With all four features we cannot draw it anymore, but the computer measures distance in exactly the same way.

*On screen:* Scatter plot of 24 books (pages vs year); a ruler line measures the distance between two points.

## 4. Most similar

So which books are closest to Harry Potter and the Philosopher's Stone?

First, Harry Potter and the Chamber of Secrets. That makes sense. Then The Martian, and then Percy Jackson.

The Martian? It is science fiction about an astronaut stuck on Mars. But its numbers are close: a similar length, and also very recent. The computer only knows what we tell it. Close numbers do not always mean a similar story.

*On screen:* Lines from Harry Potter to its three nearest neighbours, ranked 1, 2, 3; a question mark over The Martian.

## 5. Clustering

Now a bigger question: can the computer find groups in the whole collection, without us telling it what the groups are?

This is called clustering. We use a model called K-Means and ask it for three groups. The groups have no names, only numbers: zero, one and two.

Here is what it found. The two longest books, Dune and the Goblet of Fire, form their own group. Longer books like Jane Eyre and Pride and Prejudice form another. Most of the shorter ones end up together.

Pages have the biggest numbers of our features, so they have the most influence on the distance.

*On screen:* Points recolour into three clusters; long books on the right separate out.

## 6. Change the features

What happens if we give K-Means only one feature: the number of chapters?

The groups change completely. The Da Vinci Code, with one hundred five chapters, now sits with Gone Girl and Pride and Prejudice.

Same algorithm, different information, different groups. Machine learning models depend on the information we give them.

*On screen:* The x-axis switches to chapters; points slide and regroup.

## 7. No labels

One last thing. Here, we never had correct answers to learn from. No labels, and no test set.

That is called unsupervised learning. Classification and regression, where we learn from known answers, are supervised learning.

Next: how can a computer guess what you are thinking with only a few questions?

*On screen:* Two columns: supervised (examples with answers) vs unsupervised (only data).
