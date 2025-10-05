# Detailed Explanations

This section provides detailed explanations of some common Git commands and concepts.

## `git commit --amend`

### Is there a limit on amended commits?

There is no technical limit to how many times you can amend a commit. However, there is a very important rule to follow: **You should only amend commits that have not been pushed to a remote repository.**

When you amend a commit, you are not just changing the commit message or adding a file. You are creating a *new* commit that replaces the old one. This means that the commit hash of the amended commit will be different from the original commit.

If you amend a commit that has already been pushed to a remote repository, you will have to force push your changes. This can cause problems for other developers who have already pulled the original commit. It can lead to a messy and confusing history for everyone on the team.

**In summary:**

*   **Safe to amend:** Commits that only exist on your local machine.
*   **Dangerous to amend:** Commits that you have already pushed and shared with others.

### How does `git commit --amend` work with multiple commits?

`git commit --amend` only works on the most recent commit. It doesn't matter how many commits you have in your history, `git commit --amend` will only affect the last one.

If you want to change an older commit, you need to use interactive rebase (`git rebase -i`).

## `git stash`

`git stash` is used to temporarily save changes that are not ready to be committed. This is useful when you need to switch to a different branch to work on something else, but you don't want to commit your current work.

### How does `git stash` work with multiple commits?

`git stash` does not directly interact with your commit history. It works with the changes in your working directory and staging area. It takes your uncommitted changes (both staged and unstaged), saves them away in a "stash", and then cleans your working directory.

You can have multiple stashes. `git stash list` will show you all of your stashes.

## `git reset`

`git reset` is a powerful command that is used to undo changes. It has three main modes: `--soft`, `--mixed` (the default), and `--hard`.

### How does `git reset` work with multiple commits?

`git reset` can be used to undo one or more commits. You can specify the commit you want to reset to, and it will move the HEAD of the branch to that commit.

*   `git reset HEAD~<n>` will reset the last `n` commits.

Here's how the different modes work in the context of multiple commits:

*   `--soft`: The commits are undone, but the changes from those commits are moved to the staging area.
*   `--mixed`: The commits are undone, and the changes are moved to the working directory.
*   `--hard`: The commits are undone, and the changes are completely discarded. **This is a destructive operation.**

## `git clean`

`git clean` is used to remove untracked files from your working directory. Untracked files are files that are not tracked by Git (i.e., they have not been added to the staging area).

### How does `git clean` work with multiple commits?

`git clean` does not interact with your commit history at all. It only works with the files in your working directory. It's a way to clean up your local workspace and remove any files that are not part of your project.

It's a good practice to use the `-n` or `--dry-run` flag first to see what files will be deleted before you actually delete them.

```bash
git clean -n -d
```
This command will show you what will be removed without actually removing it. The `-d` flag tells it to also look at directories.
