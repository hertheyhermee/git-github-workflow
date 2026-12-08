
# Merge Conflict Resolution

## What is a merge conflict?

A merge conflict occurs when Git cannot automatically combine changes because
both branches modify the same area of a file in incompatible ways. Git pauses
the merge and marks the conflicting file. The file must be reviewed and edited
before the merge can be committed.

## What caused the conflict?

A merge conflict was deliberately created by editing the same section of
`src/app.txt` on the `main` branch and the feature branch.

When the feature branch was merged into `main`, Git could not automatically
determine which version of the conflicting section should be retained.

## How the conflict was created

The following sequence was used:

1. `main` was updated with project information.
2. `feature/add-project-documentation` was created.
3. Both branches changed different sections of `src/app.txt`.
4. The feature branch was merged into `main`.
5. Git reported an automatic merge failure because both sides had changed
   the same file content.

## How it was resolved

1. Ran `git merge feature/add-project-documentation`.
2. Used `git status` to identify `src/app.txt` as the conflicted file.
3. Opened `src/app.txt` and inspected the conflict sections.
4. Kept the intended main-branch update.
5. Added the intended feature-branch documentation.
6. Removed every conflict marker.
7. Staged the resolved file with `git add src/app.txt`.
8. Committed the merge resolution.
9. Pushed `main` to synchronize the remote repository.

```bash
git merge feature/add-project-documentation
git status
# Edit src/app.txt to resolve the conflict
git add src/app.txt
git diff --cached
git commit -m "Resolve conflict between main and feature branch"
git push origin main
```

## Conflict markers

Git uses the following markers:

- `<<<<<<< HEAD` marks the current branch's version.
- `=======` separates the conflicting versions.
- `>>>>>>> branch-name` marks the incoming branch's version.

These markers must be removed before committing the resolution. Leaving them
in a source file would not represent a valid resolved project state.

## Actual resolved content

The final file preserved both ideas:

- The main branch update identifying the project as maintained on `main`.
- The feature update documenting Git workflow functionality.

This means neither branch's useful change was discarded; the final file
contained a combination of both contributions.

## Outcome

Both changes were preserved, the conflict was resolved, and the feature was
integrated into `main`. The resolution was recorded as commit
[`ef7ed83`](https://github.com/hertheyhermee/git-github-workflow/commit/ef7ed83),
then included in merged Pull Request
[#1](https://github.com/hertheyhermee/git-github-workflow/pull/1).
