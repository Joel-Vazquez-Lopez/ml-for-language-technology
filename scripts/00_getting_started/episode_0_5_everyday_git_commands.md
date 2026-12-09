# Episode 0.5 · Everyday git commands (and the ones that can hurt)

Narration script, one section per scene. The *On screen* lines describe the animation. The draft videos use a temporary synthetic voice; these words are what gets recorded.

## 1. More than commit and push

Welcome back. In the last video, we learned the core of git: repositories, commits, push, pull and branches.

In this one, we look at the commands you will use every day. And just as important: the few commands that can really hurt your work.

Most git commands are completely safe. But some of them delete or rewrite history. By the end of this video, you will know exactly which ones.

*On screen:* A grid of command chips fades in. Most glow teal (safe); four turn red with a warning badge: git restore, git reset --hard, git push --force, and a key icon for secrets.

## 2. git status, where am I?

The command you will type most often is git status. It answers one question: where am I?

Git thinks about your files in three places. Your working folder, where you edit. The staging area, where you prepare the next commit. And the history, where commits are saved.

git status tells you which files changed, which ones are staged, and which branch you are on.

If you are ever confused, type git status. It never changes anything. It only looks.

*On screen:* Three columns: Working folder, Staging area, History. A file turns orange (modified), slides to staging (git add), then becomes a commit dot (git commit). A terminal shows git status output; a SAFE badge appears.

## 3. git log and git diff, reading the past

Two more commands only look and never change anything.

git log shows the history: every commit, with its message, its author and its date. Add --oneline to see one commit per line.

git diff shows exactly what changed. Removed lines are shown in red, added lines in green.

Before you commit, it is a good habit to run git diff and check that you are saving what you think you are saving.

*On screen:* A terminal prints git log --oneline with short hashes and messages, linked to a timeline. Then a diff view: one red line (removed) and one green line (added).

## 4. git restore, throwing changes away

Now, what if you made changes you do not want?

git restore, followed by a file name, throws away your uncommitted changes and brings the file back to the last commit.

This is our first command with a warning. Those changes were never committed, so git never saved them. Once you restore, they are gone. There is no undo.

There is also a safer version: git restore --staged. That only takes a file out of the staging area. Your changes stay in the file.

*On screen:* A file with edited lines; git restore wipes them back to the committed version. A red CAREFUL badge and the line “uncommitted changes: gone”. Then git restore --staged moves a file from staging back to the working folder with a SAFE badge.

## 5. git branch, git switch and git merge

In the last video, we saw what branches are. Here is how you use them.

git branch lists your branches. The one with a star is where you are.

git switch -c, followed by a name, creates a new branch and moves you onto it.

git switch main takes you back. Your files change to match the branch you are on.

Then, from main, git merge followed by the branch name brings its commits in.

*On screen:* Terminal lists branches with a star on main. A HEAD marker (“you are here”) jumps between main and a new branch as git switch runs, then the branch merges into main.

## 6. Merge conflicts

Sometimes a merge cannot finish by itself. This is called a merge conflict.

It happens when two branches changed the same line in different ways. Git does not know which version you want, so it asks you.

Git marks the conflict inside the file. Your version is above the line of equals signs, and the other version is below it.

To fix it, you edit the file and keep the right version, or combine both. You delete the markers, then add and commit as usual.

Conflicts look scary the first time, but they are normal. Nothing is lost. Git is just asking for your decision.

*On screen:* Two branches edit the same line of a file. On merge, the file shows conflict markers (<<<<<<< HEAD, =======, >>>>>>> branch), colour-coded. The markers are deleted, one version is kept, and a merge commit appears.

## 7. git stash, a temporary shelf

Here is a common situation. You are in the middle of some changes, and suddenly you need to switch to another branch.

git stash puts your unfinished changes on a shelf and gives you a clean folder.

Later, git stash pop takes them off the shelf and puts them back.

Just do not forget them there. A stash is a temporary shelf, not a place to keep work.

*On screen:* Half-finished files lift up onto a shelf (git stash); the working folder is clean. Later they drop back down (git stash pop).

## 8. git revert vs git reset --hard

Now the important part: undoing commits. There are two very different ways.

git revert is the safe way. It creates a new commit that does the opposite of an old one. The mistake is undone, but the history stays complete.

git reset --hard is the dangerous way. It moves your branch back to an older commit. The commits after it disappear from your branch, and any uncommitted changes in your folder are lost for good.

So the rule is simple. If you want to undo something, use revert. Only use reset --hard if you are completely sure, and never on commits you have already pushed.

*On screen:* Split screen. Left, revert: a new “undo” commit is added at the end, the bad commit stays visible (SAFE). Right, reset --hard: the branch pointer jumps back and the last commits crumble away (DANGER).

## 9. git push --force

Normally, git push only adds new commits on GitHub. If GitHub has commits you do not have, the push is refused. That is git protecting your team.

git push --force pushes anyway. It replaces the history on GitHub with yours.

Any commits your teammates pushed in the meantime are simply gone from GitHub. And the next time they pull, things get very confusing.

So: never force push to main, or to any branch other people use.

*On screen:* Laptop and cloud. A normal push bounces off with “rejected”. Then --force: a teammate’s commit in the cloud is knocked out and replaced. DANGER badge.

## 10. Secrets and big files

The last risk is not a command. It is what you commit.

Never commit passwords, API keys or access tokens. Once a secret is pushed, it stays in the history, even if you delete the file later. Automated bots scan public repositories and can find leaked keys within minutes.

If it happens, deleting the file is not enough. You have to cancel the key and make a new one.

Big files are a problem too. Large datasets and trained models make the repository slow and heavy for everyone. Git is made for code and text.

A file called .gitignore tells git which files to never track, like secrets, datasets, or temporary files.

*On screen:* A file named .env with API_KEY=… gets committed; a red key icon stays in every later commit even after the file is deleted. Then a huge dataset file makes the repo bar overflow. Finally a .gitignore file lists .env, data/ and *.pt, and those files grey out.

## 11. Safety rules and the playground

So, here are the safety rules.

Run git status often. Commit small and often, with clear messages. Pull before you start working.

To undo a commit, prefer revert. Be careful with restore and reset --hard. And never force push a shared branch.

Keep secrets and big files out of git, with a .gitignore.

The best way to learn all this is to try it. Below this video, you will find a git playground, where you can type real commands, break things, and see what happens, without any risk.

Next time: notebooks. See you there.

*On screen:* A checklist builds line by line, safe rules with teal ticks and risky commands with red badges. End card: the playground link and “Next: notebooks”.
