# Contribute features to your forked repository

To **contribute features to your forked repository** while keeping it **synced with the original (upstream) repository**, follow this best-practice workflow:

## **1. Set Up the Upstream Remote**

First, add the original repository as an **upstream remote** to your local clone:

```bash
git remote add upstream https://github.com/original-owner/original-repo.git
```

- Verify the remotes:

```bash
git remote -v
```

You should see:

```shell
origin    https://github.com/your-username/your-fork.git (fetch)
origin    https://github.com/your-username/your-fork.git (push)
upstream  https://github.com/original-owner/original-repo.git (fetch)
upstream  https://github.com/original-owner/original-repo.git (push)
```

## **2. Sync Your Fork with the Upstream**

To **pull the latest changes** from the upstream repository and update your fork:

```bash
# Fetch the latest changes from upstream
git fetch upstream

# Checkout your local main branch (or master, depending on the repo)
git checkout main

# Merge the upstream changes into your local main branch
git merge upstream/main

# Push the updated main branch to your fork on GitHub
git push origin main
```

## **3. Create a Feature Branch**

Always **create a new branch** for your features or fixes:

```bash
git checkout -b feature/my-new-feature
```

- Use a descriptive branch name (e.g., `feature/add-login`, `bugfix/fix-typo`).

## **4. Work on Your Feature**

- Make your changes, commit them, and push to your fork:

```bash
git add .
git commit -m "Add my new feature"
git push origin feature/my-new-feature
```

## **5. Keep Your Feature Branch Updated**

While working on your feature, periodically **rebase or merge** the latest upstream changes into your feature branch to avoid conflicts:

```bash
# Fetch the latest upstream changes
git fetch upstream

# Rebase your feature branch onto the updated main branch
git checkout feature/my-new-feature
git rebase upstream/main
```

- If you prefer merging instead of rebasing:

```bash
git merge upstream/main
```

## **6. Submit a Pull Request (PR)**

Once your feature is ready:

1. Go to your fork on GitHub.
2. Click **Pull Request** > **New Pull Request**.
3. Select the original repository’s `main` branch as the **base** and your feature branch as the **compare**.
4. Add a description and submit the PR.

## **7. Sync Your Fork Regularly**

To keep your fork up to date with the upstream repository, repeat **Step 2** whenever the original repository is updated.

### **Summary of Commands**

| Command                                      | Purpose                                                                                     |
|----------------------------------------------|---------------------------------------------------------------------------------------------|
| `git remote add upstream <upstream-url>`    | Add the original repository as a remote.                                                  |
| `git fetch upstream`                         | Fetch the latest changes from the upstream repository.                                     |
| `git checkout main`                          | Switch to your local main branch.                                                          |
| `git merge upstream/main`                   | Merge upstream changes into your local main branch.                                        |
| `git push origin main`                       | Push the updated main branch to your fork.                                                 |
| `git checkout -b feature/my-new-feature`    | Create a new branch for your feature.                                                     |
| `git rebase upstream/main`                   | Rebase your feature branch onto the latest upstream main branch.                          |
| `git push origin feature/my-new-feature`     | Push your feature branch to your fork.                                                    |
