# War Stories

This section features real-world stories from the internet about developers making Git mistakes and how they were solved.

## The Case of the Vanishing Commits

**The Story:**

A junior developer, let's call him Alex, was working on a new feature. After a long day of coding, he made a commit with all his changes. The next day, he couldn't find his commit anywhere. It was as if his work had vanished into thin air. Panic started to set in. He was sure he had committed his work, but it was nowhere to be found in the branch's history.

**The Investigation:**

The manager, Sarah, came to help. She knew that Git doesn't just lose commits. She sat down with Alex and started to investigate. She asked Alex to describe exactly what he did. Alex explained that he had been experimenting with some commands he found online to "clean up" his local history before pushing.

Sarah suspected that Alex might have committed his work on a "detached HEAD". This is a state where you are not on any branch, and any commits you make are not part of any branch history. If you then switch to a different branch, the commits can be "lost" in the sense that they are no longer easily accessible.

**The Solution:**

Sarah used the `git reflog` command. The reflog is a record of all the actions that have happened in the repository, including commits, checkouts, and resets. It's a safety net for situations like this.

By looking at the reflog, Sarah was able to find the "lost" commit. It was right there in the log, but it wasn't associated with any branch. She then used `git cherry-pick` to take that commit and apply it to the correct branch.

**The Lesson:**

This story, inspired by a Reddit thread [2], teaches us a few important lessons:

*   **`git reflog` is your friend:** It can help you recover from many common Git mistakes.
*   **Understand what a "detached HEAD" is:** It's a common source of confusion for new Git users.
*   **Don't blindly copy and paste commands:** Make sure you understand what a command does before you run it, especially if it modifies the history.

## The Unhelpful Commit Message

**The Story:**

A team was working on a complex project. One day, a critical bug was reported in the production environment. The team needed to find the cause of the bug as quickly as possible. They started by looking at the commit history to see what had changed recently.

**The Investigation:**

The commit history was a mess. It was full of messages like "fix", "stuff", "wip", and "more changes". It was impossible to tell what each commit was actually doing. The team had to manually go through each commit and look at the code changes to figure out what was going on. This wasted a lot of valuable time.

**The Solution:**

The manager, after the bug was finally fixed, instituted a new policy for commit messages. All commit messages had to follow a specific format, including a clear and concise summary of the changes, and a more detailed description if necessary.

**The Lesson:**

This story, inspired by a YouTube video [3] and a Medium article [4], highlights the importance of writing good commit messages. A well-written commit message can save your team a lot of time and frustration when debugging issues.

## The Never-Ending Commit Stream

**The Story:**

A new developer, Mark, was excited to contribute to his first big project. He was diligent and made sure to commit his changes frequently. A little too frequently, in fact. For every small change, every typo fix, every little tweak, Mark would create a new commit. His pull requests often contained a long stream of commits like: "fixed typo", "added comment", "renamed variable", "oops, another typo", "final changes".

**The Problem:**

While it's good to commit often, Mark's commit history was very noisy. It was hard for other developers to review his code and understand the overall change he was trying to make. The project's history was getting cluttered with trivial commits, making it difficult to track down when specific features were added or when bugs were introduced.

**The Solution:**

His manager, Jane, noticed this pattern. She explained to Mark the importance of a clean and readable commit history. She introduced him to the concept of **interactive rebase (`git rebase -i`)**.

She showed him how he could use interactive rebase to combine his multiple small commits into a single, well-crafted commit before creating a pull request. She walked him through the process:

1.  `git rebase -i HEAD~5` (to rebase the last 5 commits)
2.  In the interactive editor, she showed him how to change `pick` to `squash` or `fixup` for the commits he wanted to combine.
3.  She explained that `squash` would combine the commit with the one before it and give him a chance to write a new commit message, while `fixup` would do the same but discard the commit message of the squashed commit.

Mark was amazed. He could now make his frequent commits locally to save his work, and then, before pushing, he could clean up his history and present a single, coherent commit to his team for review.

**The Lesson:**

This story teaches us that while committing often is a good practice, it's also important to maintain a clean and understandable project history. Interactive rebase is a powerful tool that can help you clean up your local commit history before sharing it with others.

---
*Sources:*
[2] reddit.com
[3] youtube.com
[4] medium.com
