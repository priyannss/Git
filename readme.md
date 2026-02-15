# Git: Complete Beginner's Guide 🚀

---

## What is Git?

Git is a **version control system** — it's like a "save history" for your code. Imagine playing a video game where you can save at any point and go back to any previous save. That's exactly what Git does for your code.

---

## Setting Up Git

First, install Git from [git-scm.com](https://git-scm.com), then configure your identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Check your config anytime:
```bash
git config --list
```

---

## The 3 Stages of Git

Before commands, understand this mental model:

```
Working Directory  →  Staging Area  →  Repository (History)
  (your files)        (ready zone)      (saved forever)

   git add →→→→→→→→→→→→→→→→  git commit →→→→→→→→→→→→
```

Think of it like packing a box:
- **Working Directory** = your room (files you're editing)
- **Staging Area** = the box you're packing (files you *chose* to save)
- **Repository** = the storage unit (permanently saved snapshots)

---

## Core Commands

### 1. Initialize a Repository
```bash
git init
```
Turns any folder into a Git project. Run this once per project.

---

### 2. Check Status
```bash
git status
```
Your most-used command. Shows what's changed, what's staged, what's not tracked. **Run this constantly.**

---

### 3. Add Files to Staging
```bash
git add filename.txt        # add one file
git add .                   # add ALL changed files
git add folder/             # add entire folder
```

---

### 4. Commit (Save a Snapshot)
```bash
git commit -m "your message here"
```
This permanently saves your staged files with a message describing *what* you did.

Write good messages like:
- ✅ `"Add login page"`
- ✅ `"Fix bug in payment form"`
- ❌ `"stuff"` or `"fix"`

---

### 5. View History
```bash
git log                     # full history
git log --oneline           # compact, one line per commit
git log --oneline --graph   # visual tree (super useful with branches)
```

---

### 6. See What Changed
```bash
git diff                    # changes NOT yet staged
git diff --staged           # changes that ARE staged
```

---

### 7. Undo Things

```bash
# Unstage a file (take it out of staging, keep your changes)
git restore --staged filename.txt

# Discard changes in working directory (WARNING: permanent!)
git restore filename.txt

# Go back to a previous commit (safe, creates new commit)
git revert <commit-hash>

# Hard reset to a previous commit (DANGEROUS: deletes history)
git reset --hard <commit-hash>
```

---

### 8. Ignore Files
Create a `.gitignore` file and list files Git should never track:
```
node_modules/
.env
*.log
.DS_Store
```

---

## 🌿 Branching — The Most Important Concept

### The Simple Idea

Imagine you're writing a book. The **main** copy is your finished draft. Now you want to try a new chapter but aren't sure it'll be good. You **make a photocopy**, experiment on the copy, and if it's great — paste it into the original. If it's bad — throw the copy away. The original is always safe.

That's exactly what branches are.

```
main branch:     A --- B --- C
                              \
feature branch:                D --- E --- F
```

- `main` = your stable, working code (the original book)
- `feature` = your experimental copy where you work freely

---

### Branch Commands

```bash
# See all branches (* marks your current branch)
git branch

# Create a new branch
git branch feature-login

# Switch to a branch
git switch feature-login

# Create AND switch in one command (most common)
git switch -c feature-login

# Rename current branch
git branch -m new-name

# Delete a branch (after merging)
git branch -d feature-login
```

---

### Merging Branches

Once your feature is ready, you merge it back into `main`:

```bash
# Step 1: Switch back to main
git switch main

# Step 2: Merge your feature into main
git merge feature-login
```

```
Before merge:
main:     A --- B --- C
                       \
feature:                D --- E

After merge:
main:     A --- B --- C --- D --- E --- (merge commit)
```

---

### Merge Conflicts

Sometimes two branches edit the **same line** of the same file. Git gets confused and asks YOU to decide:

```
<<<<<<< HEAD (your current branch)
Hello World
=======
Hello Universe
>>>>>>> feature-login
```

Just edit the file to keep what you want, delete the `<<<<`, `====`, `>>>>` markers, then:
```bash
git add filename.txt
git commit -m "Resolve merge conflict"
```

---

## Working with GitHub (Remote)

GitHub is just a website that hosts your Git repositories online.

```bash
# Connect your local repo to GitHub
git remote add origin https://github.com/username/repo.git

# Push your code to GitHub (first time)
git push -u origin main

# Push after that
git push

# Download latest changes from GitHub
git pull

# Clone someone's repo to your computer
git clone https://github.com/username/repo.git
```

---

## The Full Everyday Workflow

Here's what a real day of coding looks like:

```bash
# 1. Pull latest changes
git pull

# 2. Create a branch for your task
git switch -c fix-navbar-bug

# 3. Do your work... edit files...

# 4. Check what changed
git status

# 5. Stage your changes
git add .

# 6. Commit with a good message
git commit -m "Fix navbar collapse on mobile"

# 7. Push your branch to GitHub
git push -u origin fix-navbar-bug

# 8. On GitHub, open a Pull Request to merge into main

# 9. After merge, come back to main and pull
git switch main
git pull

# 10. Delete the old branch
git branch -d fix-navbar-bug
```

---

## Quick Reference Cheatsheet

| Command | What it does |
|---|---|
| `git init` | Start a new repo |
| `git status` | See current state |
| `git add .` | Stage all changes |
| `git commit -m "msg"` | Save a snapshot |
| `git log --oneline` | View history |
| `git diff` | See unstaged changes |
| `git switch -c name` | Create + switch branch |
| `git merge branch` | Merge a branch |
| `git push` | Upload to GitHub |
| `git pull` | Download from GitHub |
| `git clone url` | Copy a remote repo |
| `git restore file` | Undo file changes |

---

## Key Takeaways

1. **Commit often** — small, frequent commits are better than one giant one
2. **Branch always** — never work directly on `main` for new features
3. **Write clear messages** — your future self will thank you
4. **`git status` is your best friend** — run it constantly
5. **Git is forgiving** — almost everything can be undone