> To ensure a clean and consistent Git history, and to make collaboration easier, please follow the guidelines below when opening a pull request (PR).

## Branching Strategy

* Always **create your development branch from `origin/master`**:

  ```bash
  git checkout master
  git pull origin master
  git checkout -b dt-develop
  ```

* Replace `dt` with your **own initials**.
  Example: If your name is *Daniel Tanase*, your branch should be named:

  ```
  dt-develop
  ```

## Commit Rules

* Every pull request must contain **only one commit**.

* If you need to make changes after review, amend your existing commit rather than adding a new one:

  ```bash
  git add .
  git commit --amend --no-edit
  ```

  Then force-push the updated commit:

  ```bash
  git push --force origin/dt-develop
  ```

Replace `dt-develop` with your own branch.

## Commit Message Format

Your commit message should follow this structure:

* **Subject line (max 50 characters)**
  Start with the name of the subsystem, followed by a short, descriptive summary.

  ```
  feat: implemented authentication system
  ```

* **Second line must be blank.**

* **Body (wrapped at 72 characters)**
  Provide a more detailed description of the change, explaining *what* was done and *why*. Keep it concise and informative.

  ```
  feat: implemented authentication system

  This change implements the entire authentication system, with
  signing in, signing out, lock screen and before dispatch for
  unauthorized users.
  ```

## Submitting the Pull Request

* Make sure your code passes all tests and lint checks.

* Double-check that your PR only includes **your one commit**.

## Additional Git Best Practices

* **Rebase instead of merge**:
  keep your history clean by rebasing rather than merging upstream changes:

  ```bash
  git fetch origin
  git rebase origin/master
  ```

* **Use `.gitignore` properly**:
  avoid committing temporary files, personal configs, or editor junk.

* **Review your diff**:
  before pushing, review your changes using:

  ```bash
  git diff --cached
  ```

* **Squash responsibly**
  If you forgot to commit something earlier, use `--amend` to preserve the one-commit rule.

---

Following these practices ensures a clean, easy-to-navigate history and makes code reviews faster and more effective.


