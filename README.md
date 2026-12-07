# Git & GitHub Workflow Project

## Overview

This project demonstrates practical Git and GitHub skills used in
software development and DevOps workflows.

It covers repository setup, staging, commits, branching, merging,
conflict resolution, remote collaboration, repository hygiene,
and release management.

## Project Goals

- Understand the core Git workflow.
- Use feature branches to isolate development.
- Merge branches and resolve conflicts.
- Use GitHub Pull Requests for code review.
- Apply version control best practices.
- Manage Issues, tags, and Releases.

## Repository Structure

```text
git-github-workflow/
├── README.md
├── .gitignore
├── docs/
│   ├── branching-strategy.md
│   └── conflict-resolution.md
├── src/
│   └── app.txt
└── screenshots/
```

## Branching Strategy

This project uses a feature-branch workflow.

The `main` branch contains the stable project.
Each feature is developed on a separate branch and merged
through a Pull Request.

See [Branching Strategy](docs/branching-strategy.md).

## Merge Conflict Resolution

A conflict was deliberately created by modifying the same file
on two branches.

The conflict was resolved manually by reviewing both changes,
removing Git's conflict markers, and committing the corrected file.

See [Conflict Resolution](docs/conflict-resolution.md).

## Git Workflow

```bash
git status
git add <file>
git commit -m "Describe the change"
git push origin <branch>
git pull origin main
```

## Evidence

Screenshots demonstrating the project workflow are available
in the `screenshots/` directory.

The repository also contains a merged Pull Request,
a GitHub Issue, and a GitHub Release.

## Release

Current release: `v1.0.0`

## Learning Outcomes

This project demonstrates foundational version control,
branch management, collaboration, and release practices
relevant to software development and DevOps.

