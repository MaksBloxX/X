# Git & GitHub Complete Command Cheat Sheet (VS Code Terminal)

A clean, practical reference guide for initializing repositories, pushing updates, checking status, and fixing common Git errors from the VS Code Terminal.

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

## 4. Inspection & Remote Management (চেক করা এবং রিমোট লিংক ঠিক করা)
Helpful diagnostic commands to verify what is happening before or after pushing code.

| Command | Purpose & Use Case |
| :--- | :--- |
| `git status` | Checks which files are modified, staged, or untracked before committing/pushing. |
| `git remote -v` | Displays the exact GitHub repository URL currently linked to your folder. |
| `git remote set-url origin <NEW-URL>` | Updates the linked GitHub URL if you renamed the repository or added the wrong link. |

---

## 5. Emergency & Reset Commands (জরুরি সমাধান ও রিসেট)
Use these commands carefully when resolving stubborn push conflicts or starting fresh locally.

```bash
# Force overwrite remote repository with local files (Use with caution!)
git push -u origin main --force

# Completely delete local Git tracking and history (Windows PowerShell)
Remove-Item -Recurse -Force .git

# Re-initialize cleanly after wiping .git
git init
git add -A
git status
```

* **`--force`**: Overwrites remote history on GitHub with your local branch. Avoid using this on shared repositories.
* **`Remove-Item -Recurse -Force .git`**: Removes the hidden `.git` folder in Windows PowerShell so you can re-initialize Git from scratch.

---

## Quick Pre-Push Safety Checklist
* Ensure sensitive files (such as `config.py`, `.env`, API tokens, or `*.db` files) are listed inside `.gitignore`.
* Run `git status` before `git add .` to confirm no private files are about to be uploaded.
