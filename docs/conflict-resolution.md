
# Merge Conflict Resolution

## What caused the conflict?

A merge conflict was deliberately created by editing the same section of
`src/app.txt` on the `main` branch and the feature branch.

When the feature branch was merged into `main`, Git could not automatically
determine which version of the conflicting section should be retained.

## How it was resolved

1. Ran `git merge feature/add-project-documentation`.
2. Used `git status` to identify the conflicted file.
3. Opened `src/app.txt` in a text editor.
4. Reviewed both versions of the conflicting content.
5. Removed the conflict markers.
6. Combined the useful changes from both branches.
7. Staged the corrected file with `git add`.
8. Committed the resolution.

## Conflict markers

Git uses the following markers:

- `<<<<<<< HEAD` marks the current branch's version.
- `=======` separates the conflicting versions.
- `>>>>>>> branch-name` marks the incoming branch's version.

These markers must be removed before committing the resolution.

## Outcome

Both changes were preserved, the conflict was resolved, and the feature
was integrated into the main branch.

