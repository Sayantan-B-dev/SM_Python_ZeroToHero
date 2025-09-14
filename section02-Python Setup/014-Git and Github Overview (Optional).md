# 014-Git and Github Overview (Optional)


### 1. **Why Use Git and GitHub**

* **Version Control:** Track changes in your code over time.
* **Collaboration:** Work with others on the same project.
* **Backup:** Store your code safely online.
* **Portfolio:** Showcase your projects publicly.

---

### 2. **Install Git**

* Download and install Git: [git-scm.com/downloads](https://git-scm.com/downloads)
* Verify installation in terminal/command prompt:

  ```
  git --version
  ```

---

### 3. **Create a GitHub Account**

* Go to [github.com](https://github.com/) → Sign up for free.
* Optional: Set up SSH keys for easier authentication.

---

### 4. **Basic Git Workflow**

**Step 1: Initialize a Repository**

* In your project folder (where your Jupyter notebooks are):

  ```
  git init
  ```
* Creates a local Git repository.

**Step 2: Add Files to Repository**

* Stage files to commit:

  ```
  git add filename.ipynb
  ```
* Or add all files:

  ```
  git add .
  ```

**Step 3: Commit Changes**

* Save a snapshot of your code:

  ```
  git commit -m "Initial commit"
  ```

**Step 4: Connect to GitHub Repository**

* Create a new repository on GitHub.
* Link local repo to GitHub:

  ```
  git remote add origin https://github.com/username/repository.git
  ```

**Step 5: Push to GitHub**

* Upload your code:

  ```
  git push -u origin main
  ```
* After the first push, future pushes can be done with:

  ```
  git push
  ```

---

### 5. **Updating and Tracking Changes**

* Check status of files:

  ```
  git status
  ```
* See commit history:

  ```
  git log
  ```
* Pull changes from GitHub:

  ```
  git pull
  ```

---

### 6. **Ignoring Unnecessary Files**

* Create a `.gitignore` file in your project folder.
* Example for Jupyter projects:

  ```
  __pycache__/
  *.pyc
  .ipynb_checkpoints/
  ```

---

### 7. **Best Practices for Jupyter Notebooks**

* Keep one main notebook per project or modularize using multiple notebooks.
* Use Markdown cells for documentation and explanations.
* Commit frequently after meaningful changes.
* Use clear commit messages.
