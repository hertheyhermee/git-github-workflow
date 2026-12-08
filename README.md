# Git & GitHub Workflow Project

**Repository:** https://github.com/hertheyhermee/git-github-workflow

This project demonstrates core Git and GitHub workflows: repository setup,
staging, atomic commits, branching, merge-conflict resolution, Pull Requests,
Issues, tags, Releases, and repository hygiene.

## Project Status

| Requirement | Status | Evidence |
|---|---|---|
| Public repository | Complete | [GitHub repository](https://github.com/hertheyhermee/git-github-workflow) |
| Git identity and repository initialization | Complete | [Initial commit](https://github.com/hertheyhermee/git-github-workflow/commit/c9d516f) |
| Staging and descriptive commits | Complete | [Commit history](https://github.com/hertheyhermee/git-github-workflow/commits/main) |
| Feature branch workflow | Complete | [Feature branch](https://github.com/hertheyhermee/git-github-workflow/tree/feature/add-workflow-guide) |
| Merge conflict resolved | Complete | [Conflict resolution commit](https://github.com/hertheyhermee/git-github-workflow/commit/ef7ed83) |
| Pull Request merged into `main` | Complete | [Merged Pull Request #1](https://github.com/hertheyhermee/git-github-workflow/pull/1) |
| `.gitignore` configured | Complete | [.gitignore](.gitignore) |
| GitHub Issue | Complete | [Issue #2](https://github.com/hertheyhermee/git-github-workflow/issues/2) |
| Tag and Release | Complete | [Tag v1.0.0](https://github.com/hertheyhermee/git-github-workflow/releases/tag/v1.0.0) |
| Branch protection | Remaining setup | Configure protection in **Settings > Branches** for `main` |
| Fork-and-cross-repository PR | Remaining setup | Fork the repository and open a PR from the fork |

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

The project uses a feature-branch workflow:

- `main` is the stable, integration branch.
- `feature/` branches are used for new functionality.
- `bugfix/` branches are used for fixes.
- `docs/` branches are used for documentation changes.
- Work is committed in small, atomic commits.
- A Pull Request is opened for review before changes enter `main`.

See [branching strategy](docs/branching-strategy.md) for the full workflow.

## Merge Conflict Resolution

A merge conflict was deliberately created by changing `src/app.txt` in both
`main` and a feature branch. The conflict was resolved by:

1. Running `git merge feature/add-project-documentation`.
2. Using `git status` to locate the conflicted file.
3. Reviewing both branch versions.
4. Removing all `<<<<<<<`, `=======`, and `>>>>>>>` markers.
5. Preserving the intended content from both branches.
6. Running `git add src/app.txt`.
7. Creating a merge-resolution commit.

See [conflict resolution](docs/conflict-resolution.md) for details.

## Version Control Workflow

```bash
# Configure identity
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Create or update a repository
git init
git add .
git commit -m "Describe the change"
git remote add origin <repository-url>
git push -u origin main

# Isolate and publish a feature
git switch -c feature/my-feature
git add <file>
git commit -m "Add a focused feature change"
git push -u origin feature/my-feature

# Update and merge
git pull origin main
git switch main
git merge feature/my-feature
git push origin main

# Tag a release
git tag -a v1.0.0 -m "Initial Git and GitHub workflow project release"
git push origin v1.0.0
```

## Repository Hygiene

The [.gitignore](.gitignore) excludes secrets, environment files, dependencies,
build output, Python caches, editor files, operating-system files, logs, and
temporary files. Sensitive values should be stored outside the repository.

Use short, descriptive commit subjects that state one change, such as:

- `docs: document merge conflict resolution`
- `fix: preserve main branch content during merge`
- `feat: add project documentation`

## GitHub Collaboration

- Pull Request [#1](https://github.com/hertheyhermee/git-github-workflow/pull/1)
  is the verified merged PR and contains `3 file changes`.
- Issue [#2](https://github.com/hertheyhermee/git-github-workflow/issues/2)
  documents repository improvements.
- Release [v1.0.0](https://github.com/hertheyhermee/git-github-workflow/releases/tag/v1.0.0)
  publishes the first project release.

To complete the fork requirement:

1. Click **Fork** on the repository page.
2. Clone the fork, add the original repository as `upstream`, and create a
   feature branch in the fork.
3. Push the branch to the fork.
4. Open a Pull Request from `fork-owner:feature-branch` to
   `hertheyhermee:main`.
5. Merge and update the fork:

```bash
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

## Branch Protection

In **Settings > Branches**, add a branch protection rule for `main`. Require
Pull Requests, approvals where appropriate, and passing status checks before
merging. Do not merge directly around the rule.

## Evidence

The [screenshots directory](screenshots/) contains terminal and GitHub evidence
for repository setup, identity configuration, commits, branching, conflict
resolution, Pull Requests, the Issue, and the Release.

Key evidence:

- [Repository creation](screenshots/Screenshot%202026-12-07%20at%2022.04.59.png)
- [Repository initialization](screenshots/Screenshot%202026-12-07%20at%2022.13.48.png)
- [Main branch setup](screenshots/Screenshot%202026-12-07%20at%2022.27.53.png)
- [Staging and `.gitignore`](screenshots/Screenshot%202026-12-07%20at%2022.59.00.png)
- [Committed project overview](screenshots/Screenshot%202026-12-07%20at%2023.00.31.png)
- [Feature branch workflow](screenshots/Screenshot%202026-12-07%20at%2023.03.45.png)
- [Merge conflict](screenshots/Screenshot%202026-12-07%20at%2023.10.45.png)
- [Pull Request creation](screenshots/Screenshot%202026-12-07%20at%2023.30.59.png)
- [Merged Pull Request](screenshots/Screenshot%202026-12-07%20at%2023.31.46.png)
- [GitHub Issue](screenshots/Screenshot%202026-12-07%20at%2023.43.07.png)
- [Release v1.0.0](screenshots/Screenshot%202026-12-07%20at%2023.49.01.png)
