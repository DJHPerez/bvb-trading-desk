# Git quickstart — from zero to pushed-on-GitHub

You've probably touched Git before, but in case this is your first real project under version control, here's the exact sequence. Copy-paste these commands in your terminal, one block at a time. Total time: about 15 minutes, most of which is waiting for GitHub's web UI.

## 0. One-time setup (skip if you've done this before on this machine)

```bash
git config --global user.name "Diego Hernandez Perez"
git config --global user.email "your_email@example.com"
git config --global init.defaultBranch main
```

Use the same email you'll use for your GitHub account — commits get tied to it.

## 1. Get the project files into a local folder

Unzip the `bvb-trading-desk` folder I've given you somewhere sensible. My suggestion: `~/projects/bvb-trading-desk` on Mac/Linux, or `C:\Users\Diego\projects\bvb-trading-desk` on Windows. Keep it out of iCloud / OneDrive / Dropbox synced folders — those fight with Git.

```bash
cd ~/projects/bvb-trading-desk
ls -la
```

You should see `README.md`, `.gitignore`, `LICENSE`, `requirements.txt`, and the `data/`, `docs/`, `notebooks/`, `site/` subdirectories.

## 2. Initialize the repo

```bash
git init
git status
```

`git status` will show everything as untracked — that's expected.

## 3. Set up your Python environment

Not strictly a Git step, but do it before your first commit so `.gitignore` has real folders to ignore:

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

The `venv/` folder is already in `.gitignore`, so it won't end up in the repo.

## 4. First commit

```bash
git add .
git status                       # sanity check — you should see README, LICENSE, etc., but NO venv/
git commit -m "Initial project scaffold"
```

If you see `venv/` in `git status` output, stop and double-check `.gitignore` is in the repo root.

## 5. Create the GitHub repo

Go to https://github.com/new in your browser. Fill in:
- **Repository name:** `bvb-trading-desk`
- **Description:** `Equity research on Borussia Dortmund's player-trading business model (FY2013/14–FY2024/25)`
- **Public** (you want this — it's a portfolio piece)
- **Do NOT** initialize with README, .gitignore, or license — you already have all three locally. Adding them on GitHub's side will cause a merge conflict on your first push.

Click "Create repository."

## 6. Connect local to remote and push

GitHub will show you a few commands on the next page. Use the "push an existing repository" block, which looks like this:

```bash
git remote add origin https://github.com/YOUR_USERNAME/bvb-trading-desk.git
git branch -M main
git push -u origin main
```

It'll prompt you for credentials. If you haven't set up a personal access token yet, GitHub will walk you through it — pick "classic token" with the `repo` scope, copy it, and paste it as your password. Save the token in a password manager, you'll need it again.

## 7. Verify

Refresh the GitHub page. You should see the README rendered, the file tree, and a green "1 commit" indicator.

---

## The handful of commands you'll actually use day-to-day

Every work session on this project is going to look roughly like this:

```bash
cd ~/projects/bvb-trading-desk
source venv/bin/activate
git status                       # what's changed since last commit?
# ...do your work...
git add .                        # stage changes
git commit -m "Fill 2017/18 and 2018/19 financials"
git push                         # send to GitHub
```

That's 90% of daily Git for a solo project. The other 10%:

- `git diff` — see what changed in a file before committing
- `git log --oneline` — see commit history
- `git checkout <filename>` — discard changes to a file (undo)
- `git restore --staged <filename>` — unstage a file you added by mistake

## Commit message conventions (optional but recommended)

Use the imperative mood ("Fill 2017/18 data" not "Filled 2017/18 data" or "Filling 2017/18 data"). It reads like an instruction the commit gives to the codebase. Keep the first line under ~70 characters. If you need more detail, leave a blank line and write a paragraph below.

Good examples:
- `Fill 2017/18 and 2018/19 financials`
- `Add exploratory revenue-mix chart`
- `Fix off-by-one in transfer-lag calculation`

Bad examples:
- `stuff`
- `update`
- `final version (really this time)`

Your future self, and anyone reading this repo on your portfolio, will thank you.

## A note on what to commit

Commit: source code, markdown docs, the data template spreadsheet, the final web page, config files.

Don't commit: virtual environments (`venv/`), downloaded PDFs, API keys, your personal notes you don't want recruiters to see, files larger than ~50 MB. The `.gitignore` already handles most of these, but stay mindful.

If you accidentally commit something you shouldn't have — especially a secret — tell me and we'll fix it. It's fixable but gets harder the longer you wait.
