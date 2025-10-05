# Git Best Practices

This section covers best practices for various Git commands and workflows.

## Managing Merge Conflicts

A merge conflict arises when Git is unable to automatically combine changes from different branches. This typically happens when two branches have edits to the same line in a file, a file has been deleted in one branch but edited in another, or a file is renamed in one branch and edited in another.

### Best Practices to Avoid Merge Conflicts

*   **Pull Changes Frequently:** Regularly pull from the shared branch (e.g., `main` or `master`) to keep your feature branches up-to-date.
*   **Communicate with Your Team:** Coordinate with team members to avoid working on the same files or features simultaneously.
*   **Make Small, Focused Commits:** Smaller, more frequent commits are easier to understand and merge, reducing the complexity of potential conflicts.
*   **Use Feature Branches:** Isolate your work on feature branches instead of committing directly to the main branch.

### How to Resolve Merge Conflicts

1.  **Identify the Conflict:** Git will notify you of a merge conflict and mark the conflicted files. You can use `git status` to see a list of these files.
2.  **Open the Conflicted File:** In your code editor, you will see conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) that delineate the conflicting changes from the different branches.
3.  **Resolve the Conflict:** Manually edit the file to decide which changes to keep. You can choose to keep the changes from your current branch, keep the changes from the other branch, or combine the changes from both branches. Remember to remove the conflict markers.
4.  **Stage the Resolved File:** After you have resolved the conflict and saved the file, use `git add <file-name>` to stage the resolved file.
5.  **Commit the Merge:** Once all conflicts are resolved and the files are staged, complete the merge by committing the changes.

## Cherry-picking

`git cherry-pick` is a command that applies a specific commit from one branch to another. It creates a new commit on the target branch with the same changes as the original commit.

### When to Use `git cherry-pick`

*   **Hotfixes and Bug Fixes:** When a critical bug is found in production, you can create a fix in a separate branch and then cherry-pick that commit into your `main` or `release` branch to deploy it quickly.
*   **Backporting:** If you've fixed a bug in your main development branch, you can cherry-pick the fix to older, stable release branches.
*   **Selective Feature Integration:** Sometimes, you may want to incorporate a single feature from a feature branch into your main development branch without merging all the commits from the feature branch.

### Best Practices

*   **Use Sparingly:** `git cherry-pick` should be used with caution. Overusing it can lead to a messy and confusing commit history.
*   **Atomic Commits:** Cherry-picking works best with "atomic" commits—small, self-contained changes.
*   **Communicate with Your Team:** When working in a collaborative environment, make sure your team knows when and why you are cherry-picking commits.
*   **Use the `-x` option:** When you cherry-pick a commit, use the `-x` option (`git cherry-pick -x <commit-hash>`). This adds the original commit's hash to the new commit message, making it easier to trace where the change came from.
*   **Avoid Duplicate Commits:** Cherry-picking can create duplicate commits if you're not careful. Before cherry-picking, check the target branch's history to ensure the commit hasn't already been applied.

## Bisect

`git bisect` is a powerful Git command that uses a binary search algorithm to efficiently find the specific commit that introduced a bug.

### When to Use `git bisect`

Use `git bisect` when you can identify a "good" commit where the bug doesn't exist and a "bad" commit where the bug is present.

### The `git bisect` Workflow

1.  **Start the bisect process:**
    ```bash
    git bisect start
    ```
2.  **Mark the known "bad" and "good" commits:**
    ```bash
    git bisect bad <commit-hash>  # Often 'git bisect bad HEAD'
    git bisect good <commit-hash>
    ```
3.  **Test and mark commits:** Git will automatically check out a commit halfway between the good and bad commits. You then need to test your code to see if the bug is present.
    *   If the bug **is present**, tell Git this commit is "bad":
        ```bash
        git bisect bad
        ```
    *   If the bug **is not present**, tell Git this commit is "good":
        ```bash
        git bisect good
        ```
4.  **Repeat:** Git will continue to check out commits, narrowing down the range of possibilities with each step.
5.  **Identify the culprit:** After a few steps, `git bisect` will identify the first bad commit.
6.  **End the bisect session:**
    ```bash
    git bisect reset
    ```

### Best Practices

*   **Automate the Process with `git bisect run`:** If you can write a script that can programmatically determine if a commit is "good" or "bad", you can use `git bisect run`.
    ```bash
    git bisect run your-test-script.sh
    ```
*   **Use `git bisect skip` for Untestable Commits:** If you encounter a commit that you can't test, you can use `git bisect skip` to ignore it and move to a nearby commit.

## Tagging

Git tagging is a crucial practice for marking specific points in your project's history, most notably for version releases.

### Use Annotated Tags

It is highly recommended to use annotated tags for public releases or significant milestones. Unlike lightweight tags, which are merely pointers to a commit, annotated tags store valuable metadata such as the tagger's name, email, date, and a tagging message.

To create an annotated tag, use the `-a` flag:
```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

### Adopt a Consistent Naming Convention

A consistent naming convention is essential for keeping your repository organized and easy to understand. The most widely accepted convention is **Semantic Versioning (SemVer)**.

#### Semantic Versioning (SemVer)

SemVer uses a `MAJOR.MINOR.PATCH` format to convey the nature of the changes in each release:

*   **MAJOR** (e.g., `1.0.0` to `2.0.0`): Incremented for incompatible API changes or major reworks.
*   **MINOR** (e.g., `1.0.0` to `1.1.0`): Incremented for new, backward-compatible features.
*   **PATCH** (e.g., `1.0.0` to `1.0.1`): Incremented for backward-compatible bug fixes.

### Pushing Tags to a Remote Repository

By default, `git push` does not push tags to the remote repository. You need to explicitly push tags using one of the following commands:

*   To push a specific tag:
    ```bash
    git push origin <tagname>
    ```
*   To push all of your local tags:
    ```bash
    git push origin --tags
    ```

### Do Not Change a Tag

Once a tag is created and pushed, it should be considered permanent. If you need to make changes to a release that has already been tagged, create a new release with an updated version number.

## Switching

`git switch` is a modern command, introduced in Git version 2.23, designed to handle branch-switching operations. It provides a clearer and less ambiguous alternative to the overloaded `git checkout` command.

### Core Best Practices

*   **Prefer `git switch` for Branch Operations**: Use `git switch` exclusively for changing or creating branches.
*   **Keep the Working Directory Clean**: Before switching branches, ensure your working directory is clean (no uncommitted changes).
*   **Use `git restore` for Discarding Changes**: For discarding changes in files, use the `git restore` command.

### Common `git switch` Commands

*   **Switching to an Existing Branch**:
    ```bash
    git switch <branch-name>
    ```
*   **Creating and Switching to a New Branch**:
    ```bash
    git switch -c <new-branch-name>
    ```
*   **Switching to the Previous Branch**:
    ```bash
    git switch -
    ```

## Patching

When creating patches, the primary goal is to make them easy for others (and your future self) to understand and apply.

### Creating Patches

*   **Use `git format-patch` for Commits**: For changes that are already committed, `git format-patch` is generally preferred over `git diff`. It creates a patch file for each commit, including the commit message and author information.
*   **Use `git diff` for Uncommitted Changes**: If you have changes in your working directory that you haven't committed yet, you can create a patch using `git diff`.
*   **Write Clear Commit Messages**: Since `git format-patch` uses commit messages in the patch file, it's important to write clear and descriptive commit messages.

### Applying Patches

*   **Review Patches Before Applying**: Always inspect the contents of a patch before applying it to your repository.
*   **Use a Clean Working Directory**: Before applying a patch, make sure your working directory is clean.
*   **Create a New Branch**: It is a best practice to create a new branch before applying patches.
*   **Choose the Right Tool to Apply**:
    *   For patches created with `git diff`, use `git apply`.
    *   For patches created with `git format-patch`, use `git am`.
*   **Test After Applying**: After successfully applying a patch, thoroughly test the code.

## Bundle

`git bundle` is a command for sharing Git repositories offline. It packages repository objects and references into a single file, which can then be transferred to another machine and unbundled.

### Key Use Cases

*   **Offline Collaboration:** The primary use case for `git bundle` is to transfer Git repositories between machines without a network connection.
*   **Backups:** `git bundle` can be used to create full or incremental backups of a repository.

### Best Practices

*   **Verification:** Always verify a bundle before using it to ensure its integrity with `git bundle verify`.
*   **Descriptive Naming:** Use descriptive filenames for your bundles, including the date and branch information.
*   **Incremental Bundles:** For large repositories, use incremental bundles to reduce file size.
*   **Tagging:** When creating bundles, especially for incremental updates, it's a good practice to tag the last commit included in the bundle.

### How it Works

1.  **Creating a Bundle:**
    *   To create a bundle of the entire repository:
        ```bash
        git bundle create repo.bundle --all
        ```
    *   To create a bundle of a specific branch:
        ```bash
        git bundle create repo.bundle master
        ```
2.  **Using a Bundle:**
    *   To create a new repository from a bundle:
        ```bash
        git clone repo.bundle new-repo
        ```
    *   To update an existing repository with changes from a bundle:
        ```bash
        git pull /path/to/repo.bundle
        ```