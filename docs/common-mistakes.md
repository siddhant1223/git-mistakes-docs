# Common Git Mistakes

This section will cover common mistakes that developers make while using Git, and how to solve them.

### 1. Typos in the Last Commit Message

It's easy to make a typo in a commit message. If you haven't pushed the commit to a remote repository, you can easily fix it.

**Fix:**
Use the `--amend` flag to change the most recent commit message.

```bash
git commit --amend -m "Your new commit message"
```

If you want to edit the commit message in your default text editor, you can run:

```bash
git commit --amend
```

### 2. Forgetting to Add a File to the Last Commit

You've made a commit, but you realize you forgot to include a file.

**Fix:**
You can add the forgotten file and then amend the previous commit.

```bash
git add <forgotten-file>
git commit --amend --no-edit
```

The `--no-edit` flag amends the commit without changing the commit message.

### 3. Committing to the Wrong Branch

You've made one or more commits to the wrong branch (e.g., `master`). You can move them to the correct branch.

**Fix:**

**Option A: Using `git reset` and `git stash`**

1.  Reset the last commit on the wrong branch, but keep the changes in your working directory.
    ```bash
    git reset HEAD~ --soft
    ```
2.  Stash the changes.
    ```bash
    git stash
    ```
3.  Switch to the correct branch.
    ```bash
    git checkout <correct-branch-name>
    ```
4.  Apply the stashed changes.
    ```bash
    git stash pop
    ```
5.  Add and commit the changes to the correct branch.
    ```bash
    git add .
    git commit -m "Your commit message"
    ```

**Option B: Using `git cherry-pick`**

1.  Find the hash of the commit you want to move using `git log`.
2.  Switch to the correct branch.
    ```bash
    git checkout <correct-branch-name>
    ```
3.  Cherry-pick the commit from the wrong branch.
    ```bash
    git cherry-pick <commit-hash>
    ```
4.  Go back to the wrong branch and remove the accidental commit.
    ```bash
    git checkout <wrong-branch-name>
    git reset HEAD~ --hard
    ```

### 4. Undoing the Last Commit

If you need to completely undo your last commit.

**Fix:**

*   **To undo the commit but keep the changes staged:**
    ```bash
    git reset --soft HEAD~1
    ```
*   **To undo the commit and unstage the changes:**
    ```bash
    git reset HEAD~1
    ```
*   **To completely discard the last commit and all changes (Warning: This is a destructive operation):**
    ```bash
    git reset --hard HEAD~1
    ```

### 5. Reverting a Commit That Has Been Pushed

If you've pushed a commit that introduced a bug, you should not use `git reset` as it rewrites commit history. Instead, you should use `git revert`.

**Fix:**
`git revert` creates a new commit that undoes the changes from a previous commit.

1.  Find the hash of the commit you want to revert using `git log`.
2.  Revert the commit.
    ```bash
    git revert <commit-hash>
    ```
3.  Git will create a new commit that reverses the changes. You'll be prompted to enter a commit message for this new commit.
4.  Push the new revert commit to the remote repository.