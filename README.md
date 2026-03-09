# Personal-GitnGitHub-Cheat-Sheet

# 📝 Git & GitHub Cheat Sheet

![Git Badge](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Badge](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![VS Code Badge](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)

A **complete reference** for Git and GitHub commands and workflows.  
Perfect for beginners and as a refresher for anyone using **VS Code** or the terminal.

Inspired by the [Scrimba Learn Git & GitHub course](https://scrimba.com/learn-git-and-github-c0eh4kd7df).

---

## 📖 Table of Contents

1. [What is Git?](#what-is-git)
2. [What is GitHub?](#what-is-github)
3. [Initial Setup](#initial-setup)
4. [Starting a Project](#starting-a-project)
5. [Everyday Workflow](#everyday-workflow)
6. [Working with Remotes](#working-with-remotes)
7. [Branches](#branches)
8. [Collaboration Workflow](#collaboration-workflow)
9. [VS Code + Git](#vs-code--git)
10. [Helpful Commands](#helpful-commands)
11. [Tips & Best Practices](#tips--best-practices)
12. [Quick Starter Commands](#quick-starter-commands)

---

## 💻 What is Git?

- Git is a **version control system** for tracking changes in your code.  
- Key benefits:
  - ⏪ Revert to previous versions  
  - 📜 Track development history  
  - 🤝 Collaborate safely  
- Every repo exists **locally** and **remotely** (GitHub).

---

## 🌐 What is GitHub?

- GitHub is a **cloud platform** for hosting Git repositories.  
- Makes it easy to:
  - 📂 Share code  
  - 👥 Collaborate with others  
  - ✅ Review and merge changes via Pull Requests  

---

## ⚙️ Initial Setup

### Configure Git (once per machine)

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

This sets your identity for all Git commits.

📁 Starting a Project
Create a new local repository
cd your-project-folder
git init
Clone an existing repository
git clone <repo-url>
🗂 Everyday Workflow
1. Check the current state
git status
2. Stage changes
git add .

Add a single file:

git add filename.txt
3. Commit changes
git commit -m "Describe your changes"
🌍 Working with Remotes
Add a remote repository
git remote add origin <repo-url>
Push changes to GitHub
git push -u origin main
Pull changes from GitHub
git pull origin main
🌿 Branches
git branch new-feature      # create a branch
git checkout new-feature    # switch branch
git checkout -b new-feature # create + switch
git merge new-feature       # merge branch
git branch -d new-feature   # delete branch
🤝 Collaboration Workflow

Work on a feature branch

Stage & commit locally: git add → git commit

Push branch to GitHub:

git push origin feature-branch

Open a Pull Request on GitHub

Review & merge into main

🖥 VS Code + Git

Stage changes: click ➕ in the Source Control panel

Commit: write a message → click ✔

Sync changes: click 🔄 to pull + push in one click

You can do most workflows without the terminal.

🛠 Helpful Commands
Task	Command
Check status	git status
Stage changes	git add .
Commit	git commit -m "msg"
Push	git push
Pull	git pull
Clone	git clone <url>
Create branch	git branch name
Switch branch	git checkout name
Create + switch	git checkout -b name
Show history	git log
💡 Tips & Best Practices

📝 Commit often with small, clear changes

🔄 Pull before you push to avoid conflicts

🌿 Use branches for new features

🖋 Write descriptive commit messages

⚡ Quick Starter Commands
git init
git status
git add .
git commit -m "initial commit"
git remote add origin <your-url>
git push -u origin main

Later:

git pull
git add .
git commit -m "update"
git push
