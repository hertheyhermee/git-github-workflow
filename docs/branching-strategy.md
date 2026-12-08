# Branching Strategy

## Overview

This project uses a feature-branch workflow. The repository is kept in a
known-good state on `main`, while implementation and documentation work is
isolated on short-lived branches.

- `main` contains the stable, reviewed project state.
- Feature branches isolate one task from `main`.
- Commits on a feature branch can be reviewed independently.
- Work enters `main` through a Pull Request or merge after review.
- Completed branches can be deleted after merging.

## Branch Naming

| Prefix | Purpose | Example |
|---|---|---|
| `feature/` | New functionality or project improvement | `feature/add-workflow-guide` |
| `bugfix/` | Fix for broken behavior | `bugfix/restore-main-content` |
| `docs/` | Documentation-only work | `docs/branching-strategy` |

## Creating a Feature Branch

The branch was created from the latest `main`:

```bash
git switch main
git pull origin main
git switch -c feature/add-project-documentation
```

`git switch main` makes `main` the active branch. `git pull origin main`
downloads and integrates remote changes first. `git switch -c` creates a
feature branch and switches to it immediately.

## Working on a Feature

Work was made and staged selectively:

```bash
git status
git diff
git add src/app.txt
git diff --cached
git commit -m "Add project documentation feature"
```

`git status` reports modified and untracked files. `git diff` shows unstaged
changes, while `git diff --cached` shows staged changes before a commit.
Each commit is kept focused on one meaningful change.

## Publishing a Feature

```bash
git push -u origin feature/add-workflow-guide
```

The `-u` option sets the feature branch's upstream relationship. Future
updates can then be pushed with `git push`.

A Pull Request was then opened with:

- Base: `main`
- Compare: `feature/add-workflow-guide`

GitHub displayed the commits and file differences for review.

## Integration

After review and merge, the remote state was synchronized:

```bash
git switch main
git pull origin main
git branch --merged
git branch -d feature/add-workflow-guide
```

The merge result is recorded in commit
[`3ecc614`](https://github.com/hertheyhermee/git-github-workflow/commit/3ecc614)
and Pull Request
[#1](https://github.com/hertheyhermee/git-github-workflow/pull/1).

## Branch Isolation

Branch isolation means that editing or committing on a feature branch does not
change `main` until the work is merged. This allows experiments and fixes to
progress without destabilizing the stable branch.
