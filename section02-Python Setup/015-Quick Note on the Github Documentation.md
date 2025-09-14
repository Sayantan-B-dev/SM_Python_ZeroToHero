# 015-Quick Note on the Github Documentation


### 1. **Install Git Bash**

* Download Git Bash: [git-scm.com/downloads](https://git-scm.com/downloads)
* Git Bash provides a Unix-like terminal on Windows to run Git commands.
* Verify installation:

  ```
  git --version
  ```

---

### 2. **Setting Up a Jupyter Project with Git**

1. Navigate to your Jupyter project folder:

   ```
   cd path/to/your/project
   ```
2. Initialize Git repository:

   ```
   git init
   ```
3. Check status of files:

   ```
   git status
   ```

---

### 3. **Tracking Changes**

* Stage files for commit:

  ```
  git add filename.ipynb
  ```
* Or stage all files:

  ```
  git add .
  ```
* Commit changes with a message:

  ```
  git commit -m "Added initial notebook"
  ```

---

### 4. **Connecting to GitHub**

1. Create a repository on GitHub.
2. Link your local repo to GitHub:

   ```
   git remote add origin https://github.com/username/repository.git
   ```
3. Push your code to GitHub:

   ```
   git push -u origin main
   ```
4. For future updates:

   ```
   git add .
   git commit -m "Your message"
   git push
   ```

---

### 5. **Updating Your Local Repository**

* To get changes from GitHub:

  ```
  git pull
  ```
* Useful if working with collaborators.

---

### 6. **Branching for Safe Experimentation**

* Create a new branch:

  ```
  git checkout -b new-feature
  ```
* Switch back to main branch:

  ```
  git checkout main
  ```
* Merge changes from branch to main:

  ```
  git merge new-feature
  ```

---

### 7. **Managing Jupyter Notebooks**

* Add `.gitignore` to ignore checkpoints and temporary files:

  ```
  __pycache__/
  *.pyc
  .ipynb_checkpoints/
  ```
* Commit frequently to save progress.
* Use Markdown cells in notebooks to keep documentation clear.

---

### 8. **Useful Git Bash Tips**

* `git log` → See commit history.
* `git status` → Check staged/unstaged files.
* `git diff` → See changes before committing.
* `git reset HEAD filename` → Unstage a file.
* `git rm filename` → Remove a file from repo.

