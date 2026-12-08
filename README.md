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
| Fork-and-cross-repository PR | Complete | [Fork repository](https://github.com/hertheyhermee/sftw-pkg) and [open PR #1](https://github.com/fykio/sftw-pkg/pull/1) |

## Repository Setup and Initial Commit

The repository was created locally, configured, and connected to its GitHub
remote. These steps show what each command does:

1. **Set commit identity.** Git records the configured name and email as the
   author of new commits. Use your own identity when repeating these commands.
2. **Initialize the repository.** `git init` creates the local `.git`
   database, and `git branch -M main` sets the primary branch name.
3. **Create and ignore files.** Add a README, source file, docs, and
   `.gitignore`. Ignore rules keep generated, local, and secret files out of
   version control; they do not remove files already tracked.
4. **Review and commit.** `git status` shows untracked or changed files.
   `git add` stages them, and `git diff --cached` lets you inspect the exact
   snapshot that will be committed.
5. **Connect and publish.** Add the GitHub repository as `origin`, then push
   `main`. The `-u` option sets its upstream tracking branch.

```bash
# 1. Identify yourself on commits (replace with your own name and email)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 2. Initialize the local repository and use main as the default branch
git init
git branch -M main

# 3–4. Add project files, review, stage, and make the initial commit
git status
git add README.md .gitignore docs/ src/
git diff --cached
git commit -m "Initial repository structure setup"

# 5. Link GitHub and publish the main branch
git remote add origin git@github.com:hertheyhermee/git-github-workflow.git
git remote -v
git push -u origin main
```

The initial commit created the project structure, README, `.gitignore`,
documentation, and source file. See
[initial commit c9d516f](https://github.com/hertheyhermee/git-github-workflow/commit/c9d516f)
and the [full commit history](https://github.com/hertheyhermee/git-github-workflow/commits/main).

The screenshots show the Git identity/default-branch configuration and the
successful initial commit:

![Git identity and main branch configuration](screenshots/Screenshot%202026-12-07%20at%2022.27.53.png)

![Initial project commit](screenshots/Screenshot%202026-12-07%20at%2022.28.05.png)

## Staging and Atomic Commits

The index, or staging area, is the intermediate state between working files
and the next commit. Selective staging was performed with `git add`, followed
by `git diff --cached` to review the exact staged changes before committing.

```bash
git status
git diff
git add <specific-file>
git diff --cached
git commit -m "A descriptive atomic change"
```

An atomic commit contains one focused change that can be understood and
reverted independently. Major commits in this project include:

| Commit | Purpose |
|---|---|
| [`9705986`](https://github.com/hertheyhermee/git-github-workflow/commit/9705986) | Add project overview and ignore files |
| [`a9e4f31`](https://github.com/hertheyhermee/git-github-workflow/commit/a9e4f31) | Add project documentation feature |
| [`ef7ed83`](https://github.com/hertheyhermee/git-github-workflow/commit/ef7ed83) | Resolve the feature-versus-main conflict |
| [`ea542eb`](https://github.com/hertheyhermee/git-github-workflow/commit/ea542eb) | Document feature branch workflow |
| [`bee7230`](https://github.com/hertheyhermee/git-github-workflow/commit/bee7230) | Document conflict resolution |

## Remote Synchronization

`origin` is the nickname for this repository's GitHub remote. A push sends
local commits to GitHub; a pull fetches remote commits and integrates them
into the current local branch. After a successful push or pull, `git status`
is used to confirm whether local and remote branches are in sync.

```bash
# Confirm the remote address
git remote -v

# Publish local commits to GitHub and track origin/main
git push -u origin main

# Later, download and integrate new commits from GitHub
git pull origin main

# Confirm the result
git status
```

For a fresh copy of the project, use `git clone <repository-url>` instead of
`git init` and adding `origin`; cloning downloads the repository and configures
the source remote automatically.

Remote sync was performed in both directions: the initial local `main` branch
was pushed to GitHub, and `git pull origin main` later fetched the merged PR
commit back into the local checkout. The command output is embedded in the
[remote-sync evidence](#remote-sync-and-push-evidence) below.

The feature branch was also published separately so GitHub could compare it
with `main`:

```bash
git push -u origin feature/add-workflow-guide
```

After the Pull Request was merged on GitHub, the local branch was updated:

```bash
git switch main
git pull origin main
git status
```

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

Pull Request [#1](https://github.com/hertheyhermee/git-github-workflow/pull/1)
demonstrates the complete same-repository review and merge workflow:

1. **Create isolated work:** create `feature/add-workflow-guide` from `main`,
   make focused changes, and commit them on the feature branch.
2. **Publish the branch:** run
   `git push -u origin feature/add-workflow-guide`. This makes the work
   available to GitHub without changing `main`.
3. **Open a Pull Request:** select `main` as the base branch and
   `feature/add-workflow-guide` as the compare branch. The base is where the
   change will go; compare is where the change comes from.
4. **Review:** inspect the PR description, changed files, commits, checks,
   and merge status. Review comments and requested changes before integration.
5. **Merge:** once ready, merge the PR. GitHub records the integration in
   `main` and closes the PR.
6. **Synchronize locally:** run `git switch main`, then
   `git pull origin main`. Check `git status` and `git log` to confirm that the
   local branch contains the GitHub merge commit.

PR #1 was merged. It contained five commits and three changed files; GitHub
reported no conflicts before merge. The merge commit is
[`3ecc614`](https://github.com/hertheyhermee/git-github-workflow/commit/3ecc614).
The local sync was captured in the terminal evidence below. The step-by-step
branch workflow is also documented in
[docs/branching-strategy.md](docs/branching-strategy.md).

Issue [#2](https://github.com/hertheyhermee/git-github-workflow/issues/2)
tracks repository documentation work and its acceptance criteria.

Release [v1.0.0](https://github.com/hertheyhermee/git-github-workflow/releases/tag/v1.0.0)
publishes the first project release. It was created after the annotated tag
was pushed to GitHub.

## Fork-and-Pull-Request Collaboration

The fork-and-Pull-Request model was also demonstrated with the
[software package repository](https://github.com/fykio/sftw-pkg):

- [My fork](https://github.com/hertheyhermee/sftw-pkg)
- Forked repository: `hertheyhermee/sftw-pkg`
- Contribution: added a README
- Contribution commit:
  [`ad66091`](https://github.com/hertheyhermee/sftw-pkg/commit/ad66091)
- Pull Request:
  [fykio/sftw-pkg#1](https://github.com/fykio/sftw-pkg/pull/1)
- Pull Request status: open
- Source: `hertheyhermee:main`
- Target: `fykio:sftw-pkg/main`

The contribution was performed by forking the upstream repository, adding the
fork as a remote, committing the README change in the fork, pushing `main` to
the fork, and opening a Pull Request from `hertheyhermee:main` to `fykio:main`.

## Branch Protection

Branch protection is documented as a remaining repository setting. In
**Settings > Branches**, add a rule for `main` and require Pull Requests,
appropriate approvals, and passing status checks before merging. This prevents
unauthorized or unreviewed direct merges from bypassing the review workflow.

## Evidence

The [screenshots directory](screenshots/) contains terminal and GitHub evidence
for repository setup, identity configuration, commits, branching, conflict
resolution, remote synchronization, Pull Requests, the Issue, and the Release.
The key terminal evidence is embedded here so the push, pull, and merge results
are visible directly in this README.

### Remote sync and push evidence

The terminal shows the configured GitHub remote and the successful first push
of `main` (`[new branch] main -> main`):

![Successful push of main to GitHub](screenshots/Screenshot%202026-12-07%20at%2022.52.26.png)

After PR #1 was merged on GitHub, `git pull origin main` fetched the remote
merge commit, and the local log showed `main` and `origin/main` at the merge:

![Pulling and synchronizing the merged main branch](screenshots/Screenshot%202026-12-07%20at%2023.34.43.png)

### Pull Request and collaboration evidence

The feature branch push output includes GitHub's Pull Request creation URL:

![Push feature branch and GitHub PR URL](screenshots/Screenshot%202026-12-07%20at%2023.29.59.png)

This screenshot shows the Pull Request successfully merged and closed:

![Merged and closed Pull Request](screenshots/Screenshot%202026-12-07%20at%2023.31.46.png)

The separate fork contribution's PR is still open for upstream review:
[fykio/sftw-pkg#1](https://github.com/fykio/sftw-pkg/pull/1). Its screenshot
evidence is linked in the fork contribution section below.

Key evidence:

- [Repository creation](screenshots/Screenshot%202026-12-07%20at%2022.04.59.png)
- [Repository initialization](screenshots/Screenshot%202026-12-07%20at%2022.13.48.png)
- [Global Git identity configuration](screenshots/Screenshot%202026-12-07%20at%2022.27.53.png)
- [Main branch setup](screenshots/Screenshot%202026-12-07%20at%2022.27.53.png)
- [Remote origin and first push](screenshots/Screenshot%202026-12-07%20at%2022.52.26.png)
- [Staging and `.gitignore`](screenshots/Screenshot%202026-12-07%20at%2022.59.00.png)
- [Committed project overview](screenshots/Screenshot%202026-12-07%20at%2023.00.31.png)
- [Feature branch workflow](screenshots/Screenshot%202026-12-07%20at%2023.03.45.png)
- [Merge conflict](screenshots/Screenshot%202026-12-07%20at%2023.10.45.png)
- [Conflict resolved and committed](screenshots/Screenshot%202026-12-07%20at%2023.14.32.png)
- [Feature branch pushed and PR created](screenshots/Screenshot%202026-12-07%20at%2023.29.59.png)
- [Remote `main` synchronized](screenshots/Screenshot%202026-12-07%20at%2023.34.43.png)
- [Pull Request creation](screenshots/Screenshot%202026-12-07%20at%2023.30.59.png)
- [Merged Pull Request](screenshots/Screenshot%202026-12-07%20at%2023.31.46.png)
- [Annotated tag and merge release flow](screenshots/Screenshot%202026-12-07%20at%2023.53.19.png)
- [GitHub Issue](screenshots/Screenshot%202026-12-07%20at%2023.43.07.png)
- [Release v1.0.0](screenshots/Screenshot%202026-12-07%20at%2023.49.01.png)

### Fork Contribution Evidence

- [Create a fork](screenshots/Screenshot%202026-12-08%20at%2000.09.25.png)
- [Forked repository](screenshots/Screenshot%202026-12-08%20at%2000.10.00.png)
- [Contribution commit in the fork](screenshots/Screenshot%202026-12-08%20at%2000.20.59.png)
- [Pull Request comparison](screenshots/Screenshot%202026-12-08%20at%2000.21.59.png)
- [Open Pull Request](screenshots/Screenshot%202026-12-08%20at%2000.22.30.png)
