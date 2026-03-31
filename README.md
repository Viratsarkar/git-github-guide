# 🧠 The Complete Git & GitHub Command Guide

<div align="center">

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)
![Beginner Friendly](https://img.shields.io/badge/Beginner-Friendly-blue?style=for-the-badge)

**A professional, beginner-to-intermediate reference guide for mastering Git & GitHub.**  
*From your first `git init` to advanced `rebase` workflows — everything in one place.*

</div>

---

> 💡 **Why this guide?**  
> Every great developer has been confused by Git at some point. This guide is your no-nonsense companion — covering every essential command with real-world examples, tips, and warnings so you can stop Googling and start building.

---

## 📚 Table of Contents

1. [Introduction to Git & GitHub](#1-introduction-to-git--github)
2. [Installation](#2-installation)
3. [Initial Setup](#3-initial-setup)
4. [Repository Setup](#4-repository-setup)
5. [Staging & Snapshot](#5-staging--snapshot)
6. [Branching & Merging](#6-branching--merging)
7. [Remote Repositories](#7-remote-repositories)
8. [Inspecting & Comparing](#8-inspecting--comparing)
9. [Undo Changes](#9-undo-changes)
10. [Stashing](#10-stashing)
11. [Ignoring Files](#11-ignoring-files)
12. [Tracking Path Changes](#12-tracking-path-changes)
13. [Advanced: Rebase & Cherry-Pick](#13-advanced-rebase--cherry-pick)
14. [Best Practices](#14-best-practices)
15. [Quick Reference Cheatsheet](#15-quick-reference-cheatsheet)
16. [Contributing](#16-contributing)
17. [License](#17-license)

---

## 1. Introduction to Git & GitHub

### What is Git?

**Git** is a free, open-source **distributed version control system** (DVCS). It tracks changes to files over time, allowing you to recall specific versions later, collaborate with others, and manage your codebase with confidence.

> Think of Git as a **time machine for your code** — you can always go back to any saved state.

### What is GitHub?

**GitHub** is a cloud-based platform that hosts Git repositories. It adds collaboration features on top of Git: pull requests, issues, project boards, CI/CD, and more.

| Feature | Git | GitHub |
|---|---|---|
| Type | Tool (CLI) | Platform (Web) |
| Works Offline? | ✅ Yes | ❌ No |
| Purpose | Version Control | Hosting + Collaboration |
| Free? | ✅ Yes | ✅ Yes (with paid tiers) |

---

## 2. Installation

### 🪟 Windows

Download and install from the official Git website:

```
https://git-scm.com/download/win
```

Or use winget:

```bash
winget install --id Git.Git -e --source winget
```

> 💡 **Tip:** Install **GitHub Desktop** for a GUI: https://desktop.github.com

### 🍎 macOS

Using Homebrew (recommended):

```bash
brew install git
```

Or download from:

```
https://git-scm.com/download/mac
```

### 🐧 Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install git
```

For Fedora/RHEL:

```bash
sudo dnf install git
```

### ✅ Verify Installation

After installing, confirm Git is available:

```bash
git --version
# Output: git version 2.x.x
```

---

## 3. Initial Setup

Before you start using Git, configure your identity. This information is attached to every commit you make.

### Set Your Name

```bash
git config --global user.name "Your Name"
```

**Example:**
```bash
git config --global user.name "Virat Sharma"
```

### Set Your Email

```bash
git config --global user.email "your@email.com"
```

**Example:**
```bash
git config --global user.email "virat@example.com"
```

### Enable Colorized Output

```bash
git config --global color.ui auto
```

Makes terminal output easier to read with color coding.

### Set Default Branch Name

```bash
git config --global init.defaultBranch main
```

> 💡 **Best Practice:** Use `main` instead of `master` to align with modern GitHub conventions.

### View Your Configuration

```bash
git config --list
```

### View a Specific Config Value

```bash
git config user.name
```

---

## 4. Repository Setup

### Initialize a New Repository

```bash
git init
```

Converts the current directory into a Git repository by creating a hidden `.git` folder.

**Example:**
```bash
mkdir my-project
cd my-project
git init
# Initialized empty Git repository in /my-project/.git/
```

### Clone an Existing Repository

```bash
git clone [url]
```

Downloads a full copy of a remote repository to your local machine.

**Example:**
```bash
git clone https://github.com/torvalds/linux.git
```

Clone into a specific folder name:

```bash
git clone https://github.com/user/repo.git my-folder-name
```

> 💡 **Tip:** `git clone` automatically sets up the `origin` remote for you.

---

## 5. Staging & Snapshot

This is the core Git workflow: **modify → stage → commit**.

### Check Repository Status

```bash
git status
```

Shows which files are modified, staged, or untracked.

**Example output:**
```
On branch main
Changes not staged for commit:
  modified:   README.md

Untracked files:
  app.py
```

### Stage a File

```bash
git add [file]
```

Adds a file to the staging area (prepares it for committing).

**Examples:**
```bash
git add README.md          # Stage one file
git add src/               # Stage an entire folder
git add .                  # Stage ALL changes in current directory
git add *.py               # Stage all Python files
```

> ⚠️ **Warning:** `git add .` stages everything including unintended files. Use `.gitignore` to exclude files you don't want tracked.

### Unstage a File (Keep Changes)

```bash
git reset [file]
```

Removes a file from the staging area without losing your changes.

**Example:**
```bash
git reset README.md
```

### View Unstaged Changes

```bash
git diff
```

Shows what has changed in your working directory that hasn't been staged yet.

### View Staged Changes

```bash
git diff --staged
```

Shows what is staged and will go into the next commit.

### Commit Staged Changes

```bash
git commit -m "[descriptive message]"
```

Saves a snapshot of staged changes with a message describing what was done.

**Example:**
```bash
git commit -m "Add user authentication feature"
```

Commit all tracked, modified files without staging:

```bash
git commit -am "Fix typo in README"
```

> 💡 **Best Practice:** Write commit messages in the **imperative mood**: "Add feature" not "Added feature". Keep them under 72 characters.

---

## 6. Branching & Merging

Branches let you work on features or fixes in isolation without affecting the main codebase.

### List All Branches

```bash
git branch
```

The `*` marks your current branch.

### Create a New Branch

```bash
git branch [branch-name]
```

**Example:**
```bash
git branch feature/user-login
```

### Switch to a Branch

```bash
git checkout [branch-name]
```

**Example:**
```bash
git checkout feature/user-login
```

### Create and Switch in One Step

```bash
git checkout -b [branch-name]
```

**Example:**
```bash
git checkout -b fix/navbar-bug
```

> 💡 **Modern alternative:** In Git 2.23+, you can use `git switch`:
> ```bash
> git switch -c feature/new-ui
> ```

### Merge a Branch

```bash
git merge [branch]
```

Integrates changes from the specified branch into your current branch.

**Example:**
```bash
git checkout main
git merge feature/user-login
```

### Delete a Branch (After Merging)

```bash
git branch -d [branch-name]
```

Force delete (even if not merged):

```bash
git branch -D [branch-name]
```

> ⚠️ **Warning:** Always make sure a branch is fully merged before deleting it with `-d`. Use `-D` only when you're absolutely sure you don't need those changes.

### View All Branches (Including Remote)

```bash
git branch -a
```

---

## 7. Remote Repositories

Remote repositories allow collaboration — pushing your code to the cloud and pulling others' changes.

### Add a Remote

```bash
git remote add [alias] [url]
```

Links your local repo to a remote one with a short alias (usually `origin`).

**Example:**
```bash
git remote add origin https://github.com/virat/my-project.git
```

### View Remote Connections

```bash
git remote -v
```

### Fetch from Remote

```bash
git fetch [alias]
```

Downloads all branches and commits from the remote without merging into your working files.

**Example:**
```bash
git fetch origin
```

> 💡 **Tip:** `fetch` is safe — it won't change your local branches. Use it to inspect what's changed remotely before merging.

### Pull from Remote

```bash
git pull
```

Fetches **and** merges changes from the remote tracking branch into your current branch.

**Example:**
```bash
git pull origin main
```

### Push to Remote

```bash
git push [alias] [branch]
```

Uploads your local branch commits to the remote repository.

**Example:**
```bash
git push origin main
```

Push a new branch for the first time:

```bash
git push -u origin feature/user-login
```

The `-u` flag sets the upstream so future `git push` commands work without arguments.

### Merge a Remote Branch

```bash
git merge [alias]/[branch]
```

**Example:**
```bash
git merge origin/main
```

> ⚠️ **Warning:** Always `git pull` (or `fetch` + `merge`) before pushing to avoid conflicts with teammates' changes.

---

## 8. Inspecting & Comparing

### View Commit History

```bash
git log
```

Shows the commit history for the current branch with full details.

Compact one-line view:

```bash
git log --oneline
```

Graph view (great for visualizing branches):

```bash
git log --oneline --graph --all
```

### Compare Branches

```bash
git log branchB..branchA
```

Shows commits in `branchA` that are NOT in `branchB`.

**Example:**
```bash
git log main..feature/login
```

### Show File History Across Renames

```bash
git log --follow [file]
```

**Example:**
```bash
git log --follow src/auth.py
```

### Diff Between Branches

```bash
git diff branchB...branchA
```

Shows what is in `branchA` that is not in `branchB`.

### Show a Specific Commit

```bash
git show [SHA]
```

Displays the content and metadata of any Git object (commit, tag, tree).

**Example:**
```bash
git show a3f8c12
```

### Show Stats in Log

```bash
git log --stat -M
```

Shows commit logs along with which files were changed and how many lines were modified.

---

## 9. Undo Changes

### Discard Changes in Working Directory

```bash
git checkout -- [file]
```

Reverts a file to its last committed state. **Irreversible — unsaved changes are lost.**

**Example:**
```bash
git checkout -- index.html
```

### Unstage a File

```bash
git reset HEAD [file]
```

Moves a file out of the staging area back to modified state.

### Undo Last Commit (Keep Changes Staged)

```bash
git reset --soft HEAD~1
```

### Undo Last Commit (Keep Changes Unstaged)

```bash
git reset --mixed HEAD~1
```

### Hard Reset to a Specific Commit

```bash
git reset --hard [commit]
```

⚠️ **Danger Zone:** This clears the staging area AND rewrites the working tree to match the specified commit. **All uncommitted changes are permanently lost.**

**Example:**
```bash
git reset --hard a3f8c12
```

### Safely Undo a Commit (Revert)

```bash
git revert [commit]
```

Creates a **new** commit that undoes the changes from a previous commit. Safe to use on shared/public branches.

**Example:**
```bash
git revert HEAD
```

> 💡 **Tip:** Use `git revert` on public branches (like `main`), and `git reset` only on local/private branches.

---

## 10. Stashing

Stashing temporarily shelves changes so you can switch context without committing unfinished work.

### Save Changes to Stash

```bash
git stash
```

Saves all modified and staged changes and reverts to the last commit.

With a description:

```bash
git stash save "WIP: login form validation"
```

### List All Stashes

```bash
git stash list
```

**Example output:**
```
stash@{0}: WIP on feature/login: 3a9f2c1 Add login UI
stash@{1}: WIP on main: 7d8a1b4 Update README
```

### Apply the Most Recent Stash

```bash
git stash pop
```

Applies the top stash and removes it from the stash list.

Apply without removing from stash:

```bash
git stash apply
```

### Apply a Specific Stash

```bash
git stash apply stash@{2}
```

### Discard the Most Recent Stash

```bash
git stash drop
```

### Clear All Stashes

```bash
git stash clear
```

> 💡 **Tip:** Use `git stash pop` when you want to re-apply work in progress. Use `git stash apply` when you want to apply stash to multiple branches.

---

## 11. Ignoring Files

Some files should never be tracked by Git: secrets, build artifacts, logs, OS files.

### Create a `.gitignore` File

```bash
touch .gitignore
```

Add patterns to ignore:

```gitignore
# Logs
logs/
*.log

# Build output
dist/
build/

# Environment variables (NEVER commit these!)
.env
.env.local

# OS files
.DS_Store
Thumbs.db

# Python
__pycache__/
*.pyc
*.egg-info/

# Node.js
node_modules/

# IDE
.vscode/
.idea/
```

### Set a Global Gitignore

```bash
git config --global core.excludesfile [file]
```

**Example:**
```bash
git config --global core.excludesfile ~/.gitignore_global
```

> ⚠️ **Critical:** Never commit API keys, passwords, or `.env` files to a public repository. Use tools like [git-secrets](https://github.com/awslabs/git-secrets) to prevent accidental exposure.

### Already Tracking a File by Mistake?

If you've already committed a file that should be ignored:

```bash
git rm --cached [file]
```

Then add it to `.gitignore` and commit.

---

## 12. Tracking Path Changes

### Delete a File and Stage the Removal

```bash
git rm [file]
```

**Example:**
```bash
git rm old-script.py
```

### Move or Rename a File

```bash
git mv [existing-path] [new-path]
```

**Example:**
```bash
git mv src/old-name.py src/new-name.py
```

Equivalent to: `mv`, `git rm`, `git add` — but in one command.

### View Move History in Logs

```bash
git log --stat -M
```

Shows all commit logs with indication of any paths that moved.

---

## 13. Advanced: Rebase & Cherry-Pick

### Rebase

```bash
git rebase [branch]
```

Re-applies commits from your current branch on top of another branch. Creates a **linear, cleaner history** compared to merging.

**Example:**
```bash
git checkout feature/login
git rebase main
```

This moves all commits from `feature/login` to the tip of `main`.

> ⚠️ **Warning:** Never rebase commits that have been pushed to a shared branch. Rebase rewrites history — it will cause problems for collaborators.

**Interactive Rebase** (edit, squash, reorder commits):

```bash
git rebase -i HEAD~3
```

Opens an editor to interactively modify the last 3 commits. Useful for cleaning up messy commit history before a pull request.

### Cherry-Pick

```bash
git cherry-pick [commit-SHA]
```

Applies a specific commit from one branch onto your current branch without merging the entire branch.

**Example:**
```bash
git cherry-pick 7f3a9b2
```

> 💡 **Use case:** A hotfix was committed to a `dev` branch and you need it urgently in `main` without merging all of `dev`.

Cherry-pick a range of commits:

```bash
git cherry-pick A..B
```

---

## 14. Best Practices

### ✅ Commit Often, Commit Well

- Make small, focused commits — one logical change per commit.
- Use clear, descriptive messages.
- Bad: `git commit -m "stuff"` ❌  
- Good: `git commit -m "Fix: correct null pointer in user auth middleware"` ✅

### ✅ Branch Strategy

Use a consistent branching convention:

```
main          → stable, production-ready code
develop       → integration branch
feature/xxx   → new features
fix/xxx       → bug fixes
hotfix/xxx    → emergency production fixes
release/xxx   → release preparation
```

### ✅ Pull Before You Push

```bash
git pull origin main
```

Always sync with the remote before pushing to avoid conflicts.

### ✅ Write Meaningful `.gitignore` Early

Set up `.gitignore` before your first commit.

### ✅ Use SSH for Authentication

Set up SSH keys for GitHub to avoid entering passwords:

```bash
ssh-keygen -t ed25519 -C "your@email.com"
```

Add the public key to: **GitHub → Settings → SSH and GPG Keys**

### ✅ Never Force Push to Main

```bash
# ❌ Avoid this on shared branches
git push --force origin main

# ✅ Safer alternative
git push --force-with-lease origin feature/branch
```

---

## 15. Quick Reference Cheatsheet

```bash
# ─────────────── SETUP ───────────────
git config --global user.name "Name"
git config --global user.email "email"
git config --global color.ui auto

# ─────────────── INIT ───────────────
git init
git clone [url]

# ─────────────── STAGE & COMMIT ───────────────
git status
git add [file]
git add .
git reset [file]
git diff
git diff --staged
git commit -m "message"

# ─────────────── BRANCH ───────────────
git branch
git branch [name]
git checkout [branch]
git checkout -b [branch]
git merge [branch]
git branch -d [branch]

# ─────────────── REMOTE ───────────────
git remote add origin [url]
git fetch origin
git pull
git push origin [branch]

# ─────────────── INSPECT ───────────────
git log
git log --oneline --graph
git log branchB..branchA
git diff branchB...branchA
git show [SHA]

# ─────────────── UNDO ───────────────
git reset HEAD [file]
git reset --soft HEAD~1
git reset --hard [commit]
git revert [commit]

# ─────────────── STASH ───────────────
git stash
git stash list
git stash pop
git stash drop

# ─────────────── ADVANCED ───────────────
git rebase [branch]
git rebase -i HEAD~N
git cherry-pick [SHA]
```

---

## 16. Contributing

Contributions, issues, and feature requests are welcome! 🎉

### How to Contribute

1. **Fork** this repository
2. **Clone** your fork:
   ```bash
   git clone https://github.com/your-username/git-guide.git
   ```
3. **Create a branch** for your feature:
   ```bash
   git checkout -b feature/add-new-section
   ```
4. **Make your changes** and commit:
   ```bash
   git commit -m "Add: new section on Git hooks"
   ```
5. **Push** to your fork:
   ```bash
   git push origin feature/add-new-section
   ```
6. Open a **Pull Request** on GitHub.

### Contribution Guidelines

- Keep language beginner-friendly and clear.
- Add practical examples for every command.
- Verify all commands work as described.
- Follow the existing format and structure.

---

## 17. License

```
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

<div align="center">

**Made with ❤️ for developers who are learning to master Git.**

⭐ If this guide helped you, consider starring the repository!

[Back to Top](#-the-complete-git--github-command-guide)

</div>
