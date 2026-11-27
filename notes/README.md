# 📘 Git Commands Cheat Sheet

A quick reference guide for the most commonly used Git commands — from setup to advanced workflows.

---

## 📑 Table of Contents

1. [Setup & Config](#1-setup--config)
2. [Start a Project](#2-start-a-project)
3. [Daily Workflow](#3-daily-workflow)
4. [Branching & Merging](#4-branching--merging)
5. [Remotes](#5-remotes)
6. [Stash](#6-stash)
7. [Undo & Revert](#7-undo--revert)
8. [Tagging](#8-tagging)
9. [Submodules](#9-submodules)
10. [Other Useful Commands](#10-other-useful-commands)
11. [Common Workflow](#11-common-workflow)

---

## 1. Setup & Config

| Command | Description |
|---|---|
| `git config --global user.name "Your Name"` | Set global username |
| `git config --global user.email "you@example.com"` | Set global email |
| `git config --global core.editor code` | Set default editor |
| `git config --list` | List all config |
| `git config --global --list` | List global config |
| `git config --local --list` | List local config |

---

## 2. Start a Project

| Command | Description |
|---|---|
| `git init` | Initialize a new Git repository |
| `git clone <repo-url>` | Clone (download) a repository |
| `git clone <repo-url> <dir>` | Clone into a specific directory |

---

## 3. Daily Workflow

| Command | Description |
|---|---|
| `git status` | Show working tree status |
| `git add <file>` | Stage a specific file |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Commit staged changes |
| `git commit -am "message"` | Stage all & commit |
| `git log` | Show commit history |
| `git log --oneline --graph --all` | Compact commit history graph |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git show <commit>` | Show details of a commit |

---

## 4. Branching & Merging

| Command | Description |
|---|---|
| `git branch` | List branches |
| `git branch -r` | List remote branches |
| `git branch -a` | List all branches |
| `git branch <branch-name>` | Create a new branch |
| `git checkout <branch-name>` | Switch to a branch |
| `git checkout -b <branch-name>` | Create & switch to a branch |
| `git merge <branch-name>` | Merge branch into current |
| `git branch -d <branch>` | Delete a branch (safe) |
| `git branch -D <branch>` | Force delete a branch |

---

## 5. Remotes

| Command | Description |
|---|---|
| `git remote -v` | List remotes |
| `git remote add origin <url>` | Add a new remote |
| `git remote remove <name>` | Remove a remote |
| `git fetch <remote>` | Fetch changes (no merge) |
| `git pull` | Fetch + merge |
| `git pull --rebase` | Fetch + rebase |
| `git push <remote> <branch>` | Push branch to remote |
| `git push -u origin <branch>` | Push & set upstream |
| `git push --tags` | Push all tags |
| `git push --force` | Force push (use with caution) |

---

## 6. Stash

| Command | Description |
|---|---|
| `git stash` | Stash local changes |
| `git stash push -m "message"` | Stash with a message |
| `git stash list` | List stashes |
| `git stash show` | Show stash changes |
| `git stash pop` | Apply & remove latest stash |
| `git stash apply` | Apply latest stash (keep it) |
| `git stash drop` | Remove latest stash |
| `git stash clear` | Remove all stashes |

---

## 7. Undo & Revert

| Command | Description |
|---|---|
| `git checkout -- <file>` | Discard changes in file |
| `git reset <file>` | Unstage a file |
| `git reset --soft <commit>` | Move HEAD (keep changes) |
| `git reset --mixed <commit>` | Move HEAD (unstage changes) |
| `git reset --hard <commit>` | Move HEAD (discard changes) |
| `git revert <commit>` | Revert a commit (safe) |
| `git revert HEAD` | Revert the last commit |
| `git commit --amend` | Amend last commit |
| `git rebase <branch>` | Rebase current branch |
| `git rebase -i HEAD~n` | Interactive rebase (last n commits) |

---

## 8. Tagging

| Command | Description |
|---|---|
| `git tag` | List tags |
| `git tag <tagname>` | Create a lightweight tag |
| `git tag -a <tagname> -m "msg"` | Create an annotated tag |
| `git show <tagname>` | Show tag details |
| `git push origin <tagname>` | Push a tag |
| `git push origin --tags` | Push all tags |

---

## 9. Submodules

| Command | Description |
|---|---|
| `git submodule add <url> <path>` | Add a submodule |
| `git submodule init` | Initialize submodules |
| `git submodule update` | Update submodules |
| `git submodule update --init --recursive` | Init & update recursively |
| `git submodule foreach git pull origin main` | Pull in all submodules |

---

## 10. Other Useful Commands

| Command | Description |
|---|---|
| `git help <command>` | Get help for a command |
| `git version` | Show Git version |
| `git config --list` | Show all configuration |
| `git remote -v` | List remotes |
| `git log --graph --oneline --all` | View compact history |

---

## 11. Common Workflow
