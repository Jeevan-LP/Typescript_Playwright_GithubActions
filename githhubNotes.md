# 📘 Git & GitHub

> Open in VS Code and press **Ctrl + Shift + V** to preview.

## 🔹 Git
Git is a distributed version control system used to track changes in source code and manage different versions of a project.

## 🔹 GitHub
GitHub is a cloud-based platform where Git repositories can be hosted, shared, and collaborated on.

## 🔄 Git and GitHub

```text
Working Directory ---               Staging Area                   --- Git Repository
Untracked file    ---(Add command) Tracked file ---(commit command)--- Committed file ---(push command)--- Remote file
```

---

## 🟢 Round 1 : Steps

**1. Create a Local repository (one time)**
```bash
command: git init
ex: Initialized empty Git repository in C:/Users/jeeva/.git/
```

**2. Provide user info to git repository (one time)**
```bash
command: git config --global user.name "Jeevan L P"
command: git config --global user.email "jeevangowda016@gmail.com"
```

**3. Git status(It will show untracked file with red color)**

**4. Adding files/folders to staging/indexing**
```bash
git add -A: all all files/folders to staging/indexing
git add filename
git add *.java
git add foldername
```

**4. Git status(It will show tracked file with green color)**

**5. commit the code into local(git) repository**
```bash
git commit -m "commit message"
```

**6. connect local repository to remove repository (one time)**
```bash
git remote add origin "https://github.com/Jeevan-LP/In4Suite_Expenses.git" (repository url from github)
```

**7. Push code from git(local) to GitHub(remote) repository**
```bash
git push origin master-------- if not work
git branch
git push origin main
```

---

## 🔁 Round 2

**1. Git status(It will show untracked file with red color)**

**2. Adding files/folders to staging/indexing**
```bash
git add -A: all all files/folders to staging/indexing
git add filename
git add *.java
git add foldername
```

**3. commit the code into local(git) repository**
```bash
git commit -m "commit message"
```

**4. Push code from git(local) to GitHub(remote) repository**
```bash
git push origin master-------- if not work
git branch
git push origin main
git push origin main --force
```

---

## ⬇️ when file have a same repository but need pull

Pull the file from remote(GitHub) repository
```bash
git pull "https://github.com/Jeevan-LP/In4Suite_Expenses.git" ---repository url
```

## 📥 when don't have any repository in local as new one

clone new repository to local from remote
```bash
git clone "https://github.com/Jeevan-LP/In4Suite_Expenses.git" ---new repository url
```

---

## 📋 Command List

| No. | Command | Explanation |
|---|---|---|
| 1 | `git` | Initiate the git working directory |
| 2 | `git config --global user.name "Appu L P"` | Create git user name |
| 3 | `git config --global user.email "jeevanpgowda27@gmail.com"` | Create git user email |
| 4 | `git config --global --list` | To check global list configuration |
| 5 | `git add -A` | adding all untracked files from working directory to staging |
| 6 | `git commit -m "commit message"` | commiting all tracked file from staging to local directory |
| 7 | `git status` | It does show git status |
| 8 | `git remote add origin "repository url"` | to build or connection between local to remote directory |
| 9 | `git branch` | it will display git branch name |
| 10 | `git push -u origin main` | To push from local to remote directory |
| 11 | `git branch -m main/master` | to switch branch name ex- from main to master |
| 12 | `git clone "repo url"` | fetching existing repo to current project |
| 13 | `git branch <branchName>` | Create a new branch name |
| 14 | `git branch` | it will list all branches |
| 15 | `git switch <branchName>` | switching new branch |
| 16 | `git merge <branchName>` | local merging from one branch to another branch again need to push |
| 17 | `git remote -v` | repository name |
| 18 | `git switch -c <branchName>` | Creating new branch name and switch it |
| 19 | `git branch -d <branchName>` | Deleting the created branch name |
| 20 | `git diff --staged` | git diff shows you what has changed in your files. after added |
| 21 | `git log` | git log shows commit history. |
| 22 | `git fetch` | It will fetch the new changes to working directory from remote which are not present in local |
| 23 | `git pull` | It will get/download the new changes to working directory from remote which are not present in local |
| 24 | `git stash` | Temporarily save uncommitted changes, git stash pop : after switch back to feature branch need to execute it save as a untacked file which already tracked in git stash |
| 25 | `git restore` | Restore file changes or unstage changes(to make unstages once added), git restore "path of the file" : changes will gone delete changes |
| 25a | `git restore --staged filename` | it will restore or delete the uncommit  changes (which is staged) |
| 25b | `git restore filename` | it will delete the changes from the working directory or file (which is unstaged) |
| 26 | `git reset` | Used to move your branch back to an earlier commit. base on commit history will use head. for current commit is HEAD. it does not maintain commit history |
| 26a | `git reset --mixed <commit ID>` | Remove the changed from staging to working directory means untracked file |
| 26b | `git reset --soft <commit ID>` | Remove the changes from local directory to staging means tracked file |
| 26c | `git reset --hard <commit ID>` | Remove the changes from working directory and file |
| 27 | `git revert <commit ID>` | revert the changes and will save as a new commit history but changes will reverted |
| 28 | `git log --oneline --graph --all` | it will display graph and See branches + history |
| 29 | `git log --oneline` | See commit history |
| 29 | `git cherry-pick <commit ID>` | It will pick specific commit from one branch to another branch |
| 30 | `git rebase branchName` | It will work same as merge but will not create another merge commit |
| 31 | `git merge branchName` | It will work same as rebase but will create another merge commit |
| 32 | `git reflog` | Shows the history of where HEAD and branch references have moved, mainly used to find/recover lost commits. |
| 33 | `git tag` | is used to give a name/label to a specific commit, usually to identify an important version or release. |
| 33a | `git tag` | List all tags |
| 33b | `git tag <tag name>` | Create a tag on current commit |
| 33c | `git show <tag name>` | See tag and commit details |
| 33d | `git push origin --tags` | Push all local tags |
| 33e | `git tag -d <tag name>` | Delete local tag |
| 33f | `git push origin --delete <tag name>` | Delete remote tag |
| 34 | `git config user.name` | fetch user name |
| 35 | `git config user.email` | fetch user email |

---

## ⚖️ Comparisons

### git pull vs git fetch

| git pull | git fetch |
|---|---|
| Downloads remote changes | Downloads remote changes |
| **Also integrates** them into current branch | **Does not integrate** them |
| `fetch + merge` (typically) | Fetch only |
| Changes your current branch | Doesn't change your current branch |
| Use when you want latest code directly | Use when you want to inspect changes first |

### git stash vs git commit

| git stash | git commit |
|---|---|
| Temporarily saves changes | Permanently records changes in Git history |
| Used for **unfinished work** | Used for **completed/ready work** |
| Doesn't create a normal commit | Creates a commit |
| Usually not pushed to GitHub | Can be pushed to GitHub |
| Can restore later using `git stash pop` | Part of project history |

### git restore vs git reset

| git restore | git reset |
|---|---|
| Mainly works with files/staging | Mainly moves `HEAD` to another commit |
| Restores/discards file changes | Can undo/move commits |
| Can unstage files using `--staged` | Can modify staging and commit history |
| Does **not** move `HEAD` | **Can move `HEAD`** |
| Safer for simple file restoration | More powerful; use carefully |

### git log vs git reflog

| git log | git reflog |
|---|---|
| Shows **commit history** | Shows **HEAD/reference movement history** |
| Shows commits that are part of your branch history | Shows where `HEAD` and branches **previously pointed** |
| Used to understand project history | Used mainly for **recovery** |
| Normally shows committed changes | Can show commits after `reset`, `rebase`, branch switching, etc. |
| Example: `git log --oneline` | Example: `git reflog` |

---

## ➕ Added: Missing Commands

| Command | Explanation |
|---|---|
| `git init` | Creates a new local repository |
| `git diff` | Shows changes not yet staged |
| `git remote set-url origin "url"` | Changes the repository URL |
| `git stash list` | Shows saved stashes |
| `git stash -u` | Stashes untracked files also |
| `git commit --amend` | Changes the last commit (use before pushing) |
| `git push origin <branchName>` | Pushes a branch |
| `git push --force-with-lease` | Safer than `--force` |

**`.gitignore` file:** lists files Git should not track.
```text
node_modules/
.env
test-results/
playwright-report/
```

**Merge conflict:** open the file, keep the correct code, remove the conflict markers, then run `git add <file>` and `git commit`.

---

## ⚠️ Added: Points to Correct Before an Interview

| In the notes above | Correct answer |
|---|---|
| `git` initiates the working directory (1) | `git init` does that |
| Fetch changes the working directory (22) | Fetch does not change your working files |
| `restore --staged` deletes changes (25a) | It only unstages; your changes stay |
| `reset --mixed` makes files untracked (26a) | Changes stay in the working directory, unstaged |
| `reset --soft` (26b) | Commit is undone; changes stay staged |
| `reset --hard` (26c) | Also moves the commit back and deletes tracked changes |
| Rebase and merge "work the same" (30, 31) | Both combine work; rebase rewrites commits, merge may add a merge commit |
| `git push --force` | Can delete others' commits |