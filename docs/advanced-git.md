# Advanced Git

This section will dive into advanced Git topics that can help you become a more proficient Git user.

### Working with Commits

*   **Amending the last commit:** If you forgot to include a change in your last commit or want to edit the commit message, you can use `git commit --amend`.
    ```bash
    git commit --amend
    ```

*   **Cherry-picking:** This allows you to apply a specific commit from one branch to another without merging the entire branch.
    ```bash
    git cherry-pick <commit-hash>
    ```

*   **Reverting a commit:** The `git revert` command undoes a previous commit by creating a new commit that reverses the changes. This is a safe way to undo changes that have already been pushed to a remote repository.
    ```bash
    git revert <commit-hash>
    ```

*   **Squashing commits:** You can combine multiple commits into a single one using an interactive rebase.
    ```bash
    git rebase -i HEAD~<number-of-commits>
    ```
    In the interactive editor that opens, you can change `pick` to `squash` or `fixup` for the commits you want to combine.

### Branching and Merging

*   **Rebasing:** `git rebase` is an alternative to `git merge`. It moves the entire feature branch to begin on the tip of the `main` branch, creating a linear history.
    ```bash
    git rebase <base-branch>
    ```
*   **Pull with rebase:** To avoid merge commits when pulling changes from a remote repository, you can use `git pull --rebase`.
    ```bash
    git pull --rebase
    ```

### Debugging

*   **Bisecting:** `git bisect` is a powerful tool for finding the specific commit that introduced a bug. It performs a binary search through your commit history.
    ```bash
    git bisect start
    git bisect bad <bad-commit>
    git bisect good <good-commit>
    ```
*   **Blaming:** The `git blame` command shows who last modified each line of a file and in which commit.
    ```bash
    git blame <file-name>
    ```

### Working with the Staging Area and Working Directory

*   **Stashing:** `git stash` temporarily saves your uncommitted changes (both staged and unstaged) so you can switch branches or work on something else. You can later re-apply these changes with `git stash pop`.
    ```bash
    git stash
    git stash pop
    ```
*   **Interactive Staging:** The `git add -p` or `git add --patch` command allows you to interactively stage parts of a file, rather than the entire file.
    ```bash
    git add -p
    ```
*   **Cleaning:** `git clean` removes untracked files from your working directory.
    ```bash
    git clean -n -d
    ```