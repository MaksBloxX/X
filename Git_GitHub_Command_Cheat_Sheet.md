# Git & GitHub Master Command Cheat Sheet (VS Code Terminal)

A complete, practical reference guide for initializing repositories, pushing updates, managing branches, undoing mistakes, syncing changes, untracking files, and using GitHub CLI from the VS Code Terminal.

---

## 1. Daily Code Update (প্রতিদিনের কোড আপডেট)
Use these commands whenever you modify files in an already connected project and want to upload the changes to GitHub.

```bash
git add .
git commit -m "Updated"
git push
```

* **`git add .`**: Stages all new and modified files in the folder for the next commit.
* **`git commit -m "Updated"`**: Saves a permanent snapshot of staged changes with a descriptive message.
* **`git push`**: Uploads your committed changes to the connected GitHub repository.

---

## 2. First-Time Setup: Empty GitHub Repository (নতুন ও খালি রিপোজিটরির জন্য)
Use this sequence when you create a **brand-new empty repository** on GitHub (without `README.md` or `LICENSE`).

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO-NAME.git
git push -u origin main
```

* **`git init`**: Initializes a new local Git repository inside your project folder.
* **`git branch -M main`**: Renames the default branch to `main`.
* **`git remote add origin <URL>`**: Connects your local project folder to your GitHub repository URL.
* **`git push -u origin main`**: Pushes your code to `main` and remembers the upstream connection for future `git push` commands.

---

## 3. First-Time Setup: Repository Already Has Files (রিপোজিটরিতে আগে থেকেই ফাইল থাকলে)
Use this sequence if your GitHub repository was created with a `README.md`, `LICENSE`, or `.gitignore` file already inside it.

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO-NAME.git
git pull origin main --allow-unrelated-histories
git push -u origin main
```

* **`git pull origin main --allow-unrelated-histories`**: Downloads existing files from GitHub and merges them with your local files before pushing so Git does not reject the push.

---

## 4. Clone & Sync Existing Projects (পুরনো বা অন্য পিসির প্রজেক্ট নামানো ও আপডেট রাখা)
Essential when working across multiple computers or downloading an existing GitHub repository.

```bash
# Download an existing repository to your PC
git clone https://github.com/USERNAME/REPO-NAME.git

# Download the latest changes from GitHub before starting work
git pull origin main
```

* **`git clone <URL>`**: Downloads the entire repository (files + Git history + remote link already configured).
* **`git pull origin main`**: Fetches and merges the latest updates from GitHub into your local folder.

---

## 5. Branching & Safe Feature Testing (মূল কোড ঠিক রেখে নতুন ফিচার টেস্ট করা)
Test experimental changes safely without breaking your working `main` branch.

```bash
# Create and switch to a new branch
git checkout -b test-feature

# Push the new branch to GitHub
git push -u origin test-feature

# Switch back to main and merge your tested changes
git checkout main
git merge test-feature
```

* **`git checkout -b <branch>`**: Creates a separate workspace copy of your code.
* **`git merge <branch>`**: Combines your tested branch changes back into `main`.

---

## 6. Undo Mistakes & Temporary Save (ভুল ঠিক করা ও সাময়িক সেভ)
Rescue commands when you make a typo in a commit message, accidentally stage sensitive files, or need to switch tasks quickly.

```bash
# Unstage files after running 'git add .' (keeps your file edits intact)
git reset

# Fix the last commit message (before pushing)
git commit --amend -m "Corrected commit message"

# Discard unsaved changes in a specific file and restore last commit version
git checkout -- filename.py

# Temporarily save unfinished work without committing
git stash
git stash pop
```

* **`git reset`**: Removes files from the staging area if you accidentally ran `git add .` before updating `.gitignore`.
* **`git stash` / `git stash pop`**: Hides messy work-in-progress changes temporarily so you can pull or switch branches cleanly, then brings them back.

---

## 7. Remove Files from Git Tracking (লোকাল ফাইল না মুছে Git থেকে সরানো)
Adding a file to `.gitignore` only stops Git from tracking *new* files. If a file was already tracked or committed earlier, use `--cached` to stop tracking it while keeping it safe on your PC.

```bash
# Remove a single file from Git tracking (e.g., config.py or .env)
git rm --cached config.py
git commit -m "Stop tracking config.py"
git push

# Remove an entire folder from Git tracking (e.g., __pycache__/)
git rm -r --cached __pycache__/
git commit -m "Stop tracking __pycache__"
git push

# Re-apply .gitignore rules to all already-tracked files at once
git rm -r --cached .
git add .
git commit -m "Apply .gitignore rules to existing files"
git push
```

* **`--cached`**: Keeps your local file intact on your hard drive and only removes it from Git's tracking index and GitHub.
* **Security Note**: If you accidentally pushed an API token or password earlier, revoke and regenerate the secret immediately, as old commits remain in Git history.

---

## 8. Ready-to-Use `.gitignore` Template (Python & Web Projects)
Create a file named `.gitignore` in your project root and paste these rules to block private credentials, databases, and cache folders from uploading.

```gitignore
# Secrets & Configuration
config.py
.env
.env.*
*.pem
*.key

# Databases & Logs
*.db
*.db-shm
*.db-wal
*.sqlite
*.sqlite3
*.log
*.lock

# Python Cache & Virtual Environments
__pycache__/
*.py[cod]
venv/
.venv/
env/

# IDE, OS & Build Folders
.vscode/
.idea/
.DS_Store
Thumbs.db
node_modules/
dist/
build/
```

---

## 9. GitHub CLI (`gh`) Shortcuts (ব্রাউজার ছাড়াই টার্মিনাল থেকে রিপোজিটরি তৈরি)
If you install **GitHub CLI (`gh`)**, you can create repositories and push directly without opening GitHub in your browser.

```bash
# One-time login
gh auth login

# Create a new public repo from current folder and push immediately
gh repo create REPO-NAME --public --source=. --remote=origin --push

# Create a private repo instead
gh repo create REPO-NAME --private --source=. --remote=origin --push
```

---

## 10. Inspection, Remote Management & Emergency Reset (চেক ও রিসেট)

| Command | Purpose & Use Case |
| :--- | :--- |
| `git status` | Checks which files are modified, staged, or untracked before committing/pushing. |
| `git log --oneline -n 5` | Shows a clean, compact list of your last 5 commits. |
| `git remote -v` | Displays the exact GitHub repository URL currently linked to your folder. |
| `git remote set-url origin <NEW-URL>` | Updates the linked GitHub URL if you renamed the repo or added the wrong link. |
| `git push -u origin main --force` | Overwrites remote GitHub history with your local branch (Use with caution!). |
| `Remove-Item -Recurse -Force .git` | Completely deletes local `.git` history in Windows PowerShell to start fresh. |

---

## Quick Pre-Push Safety Checklist
* **Protect Secrets in `.gitignore`**: Always exclude `config.py`, `.env`, API tokens, `*.db`, `*.log`, and `__pycache__/`.
* **Verify Before Pushing**: Run `git status` before `git add .` to ensure no private credentials or database files are staged.
