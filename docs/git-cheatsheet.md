# Git commands: the useful ones

Grouped by what you want to do. Commands marked **careful** or **danger** can lose work, so read the note before running them.
You can try the ones marked *playground* without any risk in the [git playground](https://joel-vazquez-lopez.github.io/ml-for-language-technology/playgrounds/git/).

In the commands, `FILE`, `NAME`, `COMMIT` and `URL` are placeholders: a file name, a branch name, a commit hash (from `git log --oneline`) and a repository address.

## Set up once on a new computer

| Command | What it does | |
|---|---|---|
| `git --version` | Checks that git is installed. | playground |
| `git config --global user.name "Your Name"` | Sets the name written on your commits. | playground |
| `git config --global user.email "you@example.com"` | Sets the email written on your commits (use the one on your GitHub account). | playground |
| `git config --global init.defaultBranch main` | Makes new repositories start on a branch called main. |  |

## Get a project

| Command | What it does | |
|---|---|---|
| `git clone URL` | Downloads a repository from GitHub, with its whole history. |  |
| `git init` | Turns the current folder into a new, empty repository. |  |
| `git remote -v` | Shows which GitHub repository this folder is connected to. | playground |
| `git remote add origin URL` | Connects a local repository to one on GitHub. |  |

## Look around (these never change anything)

| Command | What it does | |
|---|---|---|
| `git status` | What changed, what is staged, which branch you are on. | playground |
| `git log --oneline` | The history, one commit per line. | playground |
| `git log --oneline --graph --all` | The history of every branch, drawn as a tree. |  |
| `git diff` | Changed lines you have not staged yet. | playground |
| `git diff --staged` | Changed lines that will go into the next commit. | playground |
| `git show COMMIT` | What one commit changed. | playground |
| `git blame FILE` | Who last changed each line of a file, and in which commit. |  |
| `git branch -a` | Every branch, including the ones on GitHub. |  |

## Save your work

| Command | What it does | |
|---|---|---|
| `git add FILE` | Stages a file for the next commit. | playground |
| `git add .` | Stages every change in this folder and below. | playground |
| `git add -p` | Goes through your changes piece by piece and asks which to stage. |  |
| `git commit -m "message"` | Saves the staged changes as a commit. | playground |
| `git commit --amend` | Changes the last commit. Fine before pushing; rewrites history after. **careful** |  |
| `git rm FILE` | Deletes a file and stages the deletion. | playground |
| `git rm --cached FILE` | Stops tracking a file but keeps it on your disk (for a file you committed by mistake). | playground |
| `git mv OLD NEW` | Renames or moves a tracked file. | playground |

## Branches

| Command | What it does | |
|---|---|---|
| `git branch` | Lists your branches; * marks the one you are on. | playground |
| `git switch NAME` | Moves to another branch. | playground |
| `git switch -c NAME` | Creates a branch and moves to it. | playground |
| `git merge NAME` | Brings the commits of another branch into this one. | playground |
| `git merge --abort` | Cancels a merge that ran into conflicts. | playground |
| `git branch -d NAME` | Deletes a branch that is already merged. | playground |
| `git branch -D NAME` | Deletes a branch even if its work was never merged. **careful** | playground |
| `git rebase main` | Replays your branch on top of main. Rewrites history: avoid on shared branches. **careful** |  |
| `git cherry-pick COMMIT` | Copies one commit from another branch onto this one. |  |

## Work with GitHub

| Command | What it does | |
|---|---|---|
| `git fetch` | Downloads new commits from GitHub without changing your files. | playground |
| `git pull` | Downloads new commits and merges them into your branch. | playground |
| `git push` | Uploads your commits to GitHub. | playground |
| `git push -u origin NAME` | Pushes a new branch for the first time and remembers where it goes. |  |
| `git push --force-with-lease` | Overwrites GitHub, but refuses if someone else pushed in the meantime. **careful** |  |
| `git push --force` | Overwrites the history on GitHub, including other people's work. **danger** | playground |

## Put work aside

| Command | What it does | |
|---|---|---|
| `git stash` | Parks your uncommitted changes and gives you a clean folder. | playground |
| `git stash list` | Shows what is parked. | playground |
| `git stash pop` | Brings the last parked changes back. | playground |
| `git stash drop` | Throws away the last parked changes. **careful** |  |

## Undo things

Start from the top of this list: the higher the command, the less it can destroy.

| Command | What it does | |
|---|---|---|
| `git restore --staged FILE` | Unstages a file. Your edits stay in the file. | playground |
| `git revert COMMIT` | Undoes a commit by adding a new commit. Safe even after pushing. | playground |
| `git reflog` | Lists everywhere HEAD has been. The way to find "lost" commits after a reset. |  |
| `git restore FILE` | Throws away uncommitted edits in a file. Git cannot bring them back. **careful** | playground |
| `git reset --soft HEAD~1` | Undoes the last commit but keeps its changes staged. **careful** |  |
| `git reset --hard COMMIT` | Moves the branch back and deletes every later change and commit. **danger** | playground |
| `git clean -fd` | Deletes every untracked file and folder. Run git clean -n first to see what would go. **danger** |  |

## Ignore files

| Command | What it does | |
|---|---|---|
| `echo "data/" >> .gitignore` | Tells git to ignore a folder (here: data/). One pattern per line. | playground |
| `git check-ignore -v FILE` | Says which .gitignore line is ignoring a file. |  |

## Get help

| Command | What it does | |
|---|---|---|
| `git COMMAND -h` | Short summary of a command's options. |  |
| `git help COMMAND` | The full manual page for a command. |  |

## Three habits that prevent most accidents

1. Run `git status` before and after anything you are unsure about. It never changes anything.
2. Commit small and often. Work that is committed can almost always be recovered; uncommitted work often cannot.
3. Undo with `git revert`, not `git reset --hard`, once something is pushed. Never `git push --force` to `main`.

The videos that go with this page: [Episode 0, Git and GitHub](../scripts/00_getting_started/episode_0_git_and_github.md) and [Episode 0.5, Everyday git commands](../scripts/00_getting_started/episode_0_5_everyday_git_commands.md).
