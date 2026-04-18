# How to work with Git
## 1. Installation and setup
* Download **git** on [https://git-scm.com/](https://git-scm.com/)
* Open **git cmd, git bash, powershell** or just **cmd**
* **Generate** a token on GitHub on [ https://github.com/settings/tokens/new]( https://github.com/settings/tokens/new) (select repo and save it somewhere, because it wont show again)
* **Input** these commands in:
1. *git config --global user.name "anything, best if name and surname is used"*
2. *git config --global user.email "email you used on github"*

## 2. Basic changes
* **git init** initializes project on git
* **git add** adds specific files to staging area *(selects which things to be saved)*
* **git add .** adds **all** the files in the reporitory to staging area *(select all the stuff to be saved)*
* **git commit -m "*message*"** commits all changes and adds a custom message *(**actually** saves the files)*
* **git log** shows all the commits that were made *(show all the saves with the custom messages)*
* **git status** shows details about the **current** git repository
* **git checkout *"commit hashcode"*** returns back to selected commit *(loads back a save, **commit hashcode refers to the yellow series of numbers in the picture below**)*

![Markdown Logo](https://d8it4huxumps7.cloudfront.net/uploads/images/65125c15834d2_git_log_1.jpg)

## 3. Connecting with GitHub
* **git remote add origin *"Github repository URL .git"***  adds an **origin** repository to a GitHub project *("connects" git to your GitHub project)*
* **git push -u origin master** sets so-called ***upstream*** witch sets to what branch and to what repository should commits be uploaded *(this sets it to the origin repository and the master branch)*
* **git push** uploads the current commit to GitHub
* **git pull** uploads commit on Github back to your local computer
* **When pulling/pushing, this will pop up:**
  * Username for 'https://github.com': your-github-username
  * Password for 'https://your-github-username@github.com': input the **token** here
* **git clone *"GitHub repository URL .git"*** downloads all the files from the repository to your computer and sets a connection with the original remote repository

## 4. Branching
* **every** commit is saved on a **master/main** branch
  * **master**====>*commit1*====>*commit2*====>*commit3*
* **git checkout -b *"branch name"*** creates a new branch 
  * **my-branch** &#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;====>*new-commit*====>
  * &#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&nbsp;&nbsp;//
  * **master** ====>*commit1*====>*commit2*==============>
* **git branch** lists **all** branches
* **git push ***"branch name"*** pushes the specific branch up to GitHub
* **git switch *"branch name"*** switches to specific branch
* **git branch -d *"branch name"*** deletes a branch
### Fast-forward merge
#### Branch merge if no commits on the ancestor branch were made
* **git merge *"branch name"*** merges the specific branch with the branch you are **currently** sitting in
  * **my-branch** &#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;====>*new-commit*====>
  * &#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&nbsp;&nbsp;//&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;\\\
  * **master** ====>*commit1*====>*commit2*========================>
### Recursive merge
#### Branch merge if commits on the ancestor branch were made
* **git merge -s recursive *"branch 1"* *"branch 2"*** merges two **specific** branches into a **new** commit
  * **my-branch** &#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;====>*new-commit*====>
  * &#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&nbsp;&nbsp;//&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;\\\
  * **master** ====>*commit1*====>*commit2*=======>*commit4*====>*commit5*====>
  * &#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&#12288;&nbsp;**combined**
