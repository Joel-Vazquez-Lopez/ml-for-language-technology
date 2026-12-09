# Video 2.5 · Generation

Narration script, one section per scene. The *On screen* lines describe the animation. The draft videos use a temporary synthetic voice; these words are what gets recorded.

## 1. Intro

You type: see you tomorrow at. And your phone suggests: noon. How does it know what comes next?

This is sequence prediction. The input is a sequence of words, and the output is a likely next word. Do it again and again, and you are generating text.

*On screen:* A phone keyboard with suggestion chips; 'noon' gets picked.

## 2. Training data

Our training data is tiny: twelve short sentences, like I drink coffee in the morning, or the train leaves from the station.

As before, we tokenize: lowercase everything, and split at the spaces.

*On screen:* Twelve sentences listed; one splits into lowercase tokens.

## 3. Bigrams

Now the key idea: a bigram, a pair of words that appear next to each other.

The train leaves from the station gives us: the train, train leaves, leaves from, from the, and the station.

The word on the left is the context. The word on the right is what came next.

*On screen:* A sliding window of two words moves along the sentence, dropping out pairs.

## 4. Counting

We count every pair in all twelve sentences.

After leaves, we always saw from. After before, always midnight. After the, many things: morning three times, station three times, library twice, and more.

To predict, we pick the word we saw most often. Before? Midnight.

*On screen:* Count bars for what follows 'leaves', 'before' and 'the'.

## 5. Limits

But if we type a word it never saw, like one, the model has no idea. It can only repeat patterns it has seen.

And one word of context is often not enough. After the: is it morning, or station?

So we improve it: first look at the last two words. From the leads to station. In the leads to morning. If two words do not work, we fall back to one.

*On screen:* 'one' gets a question mark; then two-word contexts resolve the 'the' tie.

## 6. Generating

Now we can generate text, one word at a time. We start with: the metro.

Leaves. From. The. Station. And then the model stops, because it never saw anything after station.

The metro leaves from the station: a full sentence, built word by word.

*On screen:* Words append one by one with the context window highlighted; a stop sign after 'station'.

## 7. Toward language models

This tiny model only counts exact word patterns. It does not understand language.

Modern language models ask the same question, what comes next, but instead of counting, neural networks learn richer patterns: that different words can play similar roles, and that longer context changes meaning.

That completes the five things machine learning can do: categories, numbers, groups, decisions and continuations. Next: putting it all together in a full machine learning pipeline.

*On screen:* Our model (count → most common) next to a neural model (context → representations → probabilities); then five task icons.
