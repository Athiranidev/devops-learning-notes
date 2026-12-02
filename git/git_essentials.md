## 1. What is Git?

Git is a distributed version control system used to track changes in source code and collaborate with other developers.

It helps developers maintain code history and work on different features independently.

## 2. Important Git Commands

| Command | Purpose |
|---|---|
| `git status` | Shows modified, staged and untracked files |
| `git diff` | Shows actual unstaged changes |
| `git diff --check` | Checks for whitespace errors |
| `git diff --staged` | Shows staged changes |
| `git add app.py` | Stages a specific file |
| `git add .` | Stages changes in the current directory |
| `git commit -m "message"` | Saves staged changes locally |
| `git push origin main` | Pushes commits to remote main |
| `git pull origin main` | Fetches and integrates remote main into the current branch |
| `git clone URL` | Clones a remote repository |
| `git log` | Displays commit history |
| `git log --oneline` | Displays compact commit history |
| `git branch` | Lists local branches |
| `git branch feature/login` | Creates a new branch |
| `git switch feature/login` | Switches to an existing branch |
| `git switch -c feature/login` | Creates and switches to a new branch |
| `git checkout -b feature/login` | Older alternative to create and switch branches |
| `git merge feature/login` | Merges a branch into the current branch |
| `git restore --staged app.py` | Unstages a file without deleting it |
| `git rm app.py` | Removes a file and stages its deletion |
| `git remote -v` | Shows configured remote URLs |

## 3. Basic Git Workflow

```bash
git status
git add app.py
git commit -m "Update application"
git push origin main
```

**Explanation:**

1. `git status` checks the working tree.
2. `git add` stages changes.
3. `git commit` saves changes locally.
4. `git push` uploads committed changes to GitHub.

## 4. Git Add vs Git Remote Add

- `git add` stages files for a commit.
- `git remote add origin URL` configures a remote repository.

## 5. Git Commit vs Git Push

- `git commit` saves changes in the local repository.
- `git push` uploads committed changes to the remote repository.

## 6. Git Branching

Branches allow developers to work independently on different features or bug fixes.

**Example:**
- `main` – Main project branch.
- `feature/login` – Login feature development.
- `bugfix/header` – Header bug fix.

**Create a branch:**

```bash
git branch feature/login
```

**Switch to an existing branch:**

```bash
git switch feature/login
```

**Create and switch in one command:**

```bash
git switch -c feature/login
```

Older alternative:

```bash
git checkout -b feature/login
```

## 7. Pull Request (PR)

A Pull Request is a request to review and merge changes from one branch into another.

**Typical workflow:**

1. Create a branch.
2. Make code changes.
3. Commit the changes.
4. Push the branch to GitHub.
5. Create a Pull Request.
6. Review and approve the changes.
7. Merge into the target branch.

## 8. Git Pull vs Git Push vs Git Merge

**Git Pull:**

```bash
git pull origin main
```

Fetches remote changes and integrates them into the currently checked-out local branch.

For example, if you are on `feature/login`, this command integrates remote `main` changes into your local `feature/login` branch.

**Git Push:**

```bash
git push origin main
```

Uploads local commits to the remote `main` branch.

**Git Merge:**

```bash
git merge feature/login
```

Integrates changes from `feature/login` into the current branch.

**To integrate remote main changes into a local feature branch:**

```bash
git switch feature/login
git pull origin main
```

## 9. Merge Conflict

A merge conflict occurs when Git cannot automatically combine changes from different branches.

It commonly happens when different developers modify the same lines in a file.

**How to resolve it:**

1. Run `git status` to identify conflicted files.
2. Open and inspect the files.
3. Decide which changes to keep or combine.
4. Remove conflict markers.
5. Stage the resolved files using `git add`.
6. Complete the merge with a commit if required.

## 10. Git Restore vs Git RM

**Unstage a file:**

```bash
git restore --staged app.py
```

- Removes the file from staging.
- Keeps the file in the working directory.
- Preserves its modifications.

**Remove a file:**

```bash
git rm app.py
```

- Removes the file from the working directory.
- Stages its deletion.
- The deletion is recorded in repository history after committing.

## 11. Git Commit History

**Full commit history:**

```bash
git log
```

Displays commit IDs, authors, dates and commit messages.

**Compact commit history:**

```bash
git log --oneline
```

Displays shortened commit IDs and commit messages.

## 12. Clone a Repository

```bash
git clone https://github.com/username/repository.git
```

Clones a remote repository to the local machine, including its files and commit history. It also configures the remote as `origin`.

## 13. Common Git Interview Questions

**Q1. How do you check modified and untracked files?**

Use `git status`.

**Q2. How do you see the exact changes made to a file?**

Use `git diff`.

**Q3. How do you stage a specific file?**

Use `git add filename`.

**Q4. How do you upload committed changes to GitHub?**

Use `git push origin main`.

**Q5. Why do developers use branches?**

Branches allow developers to work independently without directly affecting the main branch.

**Q6. What is a merge conflict?**

A merge conflict occurs when Git cannot automatically combine changes from different branches.

**Q7. How do you view commit history?**

Use `git log` or `git log --oneline`.

**Q8. How do you download a repository from GitHub?**

Use `git clone` followed by the repository URL.

---
