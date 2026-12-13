# Episode 0 · Git and GitHub, explained visually

Narration script, one section per scene. The *On screen* lines describe the animation. The draft videos use a temporary synthetic voice; these words are what gets recorded.

## 1. Intro: the final_FINAL problem

Hi everyone. Before we start with machine learning, we need one tool that you will use in every project from now on: git.

But let me start with something you have probably done yourself.

You write an essay. You save it as essay.docx. Then you make changes and save essay_v2. Then essay_final. Then essay_final_REAL. And then, of course, essay_final_REAL_v3.

After a week, you have a folder full of copies, and you are not sure which one is the right one, or what changed between them.

Git solves exactly this problem.

## 2. Why version control?

Git is a version control system. That sounds technical, but the idea is simple.

Instead of making a new copy every time, you keep one project. Git remembers every version of it in the background.

So you can always see what changed, when it changed, and go back if something breaks.

And this matters even more when you work with other people. If three students edit the same code, someone has to keep track of whose changes go where. Git does that for you.

In Language Technology and machine learning, almost every project lives in git. Course material, research code, datasets, even the libraries you will use, like scikit-learn or NLTK.

## 3. The repository

The first word to know is repository, often shortened to repo.

A repository is just a project folder, plus a hidden memory of its history.

The folder looks normal. You have your files: scripts, notebooks, a README. But inside there is also a hidden folder called .git. That is where git stores every saved version.

Our course material is a repository too. It is called ml-for-language-technology, and it has folders for videos, notebooks and scripts.

## 4. Commits

The most important idea in git is the commit.

A commit is a snapshot of your project at one moment, together with a short message that explains what you changed.

For example: "Add classification notebook". Or: "Fix typo in README".

Every commit is linked to the one before it. So over time, your project becomes a chain of snapshots: a history you can read from start to finish.

Making a commit happens in two small steps.

First, you choose which changes to include. This is called staging, and the command is git add.

Then you save the snapshot with a message, using git commit.

Think of it like packing a box. git add puts things in the box. git commit closes the box and writes a label on it.

A good commit message tells your future self what happened. "Stuff" is not a good message. "Add tokenization step to notebook 1" is.

## 5. Git vs GitHub

People often mix up git and GitHub, so let us separate them.

Git is the tool. It runs on your computer and keeps the history of your project.

GitHub is a website. It stores a copy of your repository online, so you can share it, back it up, and work on it with others.

So you have two copies of the same project. One on your computer, called the local repository. And one on GitHub, called the remote repository.

Git is like the camera that takes the snapshots. GitHub is like the shared photo album where everyone can see them.

## 6. Clone

So how do you get our course material onto your computer?

You clone it. Cloning means downloading the whole repository from GitHub, including its full history.

On the repository page, you copy its address. Then, in your terminal, you write git clone, followed by that address.

And that is it. You now have the full ml-for-language-technology folder on your computer, with every notebook and every commit since the start.

You only clone once. After that, you keep your copy up to date in a different way, which we will see in a moment.

## 7. Push and pull

Now you have two copies: yours, and the one on GitHub. Git gives you two commands to keep them in sync.

When you make commits on your computer, they only exist there. To send them to GitHub, you push them. git push.

When someone else adds new commits to GitHub, for example when new notebooks are added to the course, your copy does not change by itself. To bring those changes down, you pull. git pull.

So: push sends your work up. Pull brings other people's work down.

A good habit is to pull before you start working. That way you always begin from the newest version, and you avoid surprises later.

So the everyday rhythm of git looks like this: pull, make your changes, add, commit, push.

## 8. Branches

One more idea, and it is one of the most useful ones: branches.

So far, our history has been one straight line. But sometimes you want to try something without risking the version that already works.

Maybe you want to test a new way of tokenizing text. If it goes well, great. If not, you want to throw it away.

A branch is a separate line of commits that splits off from the main line. The main line is usually called main.

You create a branch, make your experiments there, and the main version stays untouched.

If the experiment works, you merge the branch back into main. Your new commits become part of the main history.

If it does not work, you simply leave the branch, and nothing in main was ever broken.

This is also how teams work together. Everyone works on their own branch, and the changes are merged when they are ready.

## 9. Recap

Let us put it all together.

A repository is your project, plus its history.

A commit is a snapshot with a message. You make one with git add and git commit.

GitHub keeps a shared copy online. You get it with git clone, and stay in sync with git push and git pull.

And branches let you try things safely, then merge them back when they work.

That is all the git you need to follow this course. You do not need to memorise every command today. You will learn them by using them.

## 10. Next: notebooks

Next, we look at a few more everyday git commands, including the ones that can hurt. Then we open the repository you just cloned and look at notebooks: what they are, how to run them, and the one mistake almost every beginner makes with them.

After that, we finally start with the main question of this series: what is machine learning?

See you in the next one.
