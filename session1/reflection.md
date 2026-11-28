Session 1 Reflection



Q1. Why is a commit history useful when maintaining software?



Commit history is useful because it allows developers to track changes made to a software project over time. If a bug occurs, developers can inspect previous commits to identify when the problem was introduced. For example, in my repository, the "Add .gitignore" commit can be inspected separately from the "Add student name to README" commit. This makes it easier to identify, understand and manage specific changes during software maintenance.



Q2. Explain the difference between Git and GitHub using your two repositories as examples.



Git is a version control tool that allows me to manage files, branches and commit history on my local computer. GitHub is an online platform that hosts Git repositories and provides collaboration features such as pull requests. In the skills-introduction-to-github repository, I used GitHub to create a branch, commit a file and merge a pull request. In the scm-lab-evidence repository, I used Git commands locally before pushing my changes to GitHub.



Q3. What risk does using a branch and pull request instead of changing main directly reduce?



Using a separate branch reduces the risk of introducing incomplete or incorrect changes directly into the main branch. A pull request allows changes to be inspected and discussed before they are merged. During the GitHub Skills exercise, I created my-first-branch and merged it into main through pull request #2. This approach helps maintain the stability and reliability of the main branch.



Q4. Which commands changed only your computer and which changed GitHub?



Commands such as git init, git add, git commit, git switch, git merge and git restore performed changes locally without modifying GitHub. The git clone and git pull commands retrieved repository data from GitHub and updated my local computer. The git remote add command configured the connection to GitHub locally. The git push command uploaded my local commits to GitHub and updated the remote repository.



Git Concept Table:

|Repository|A collection of project files and their complete version history.|
|-|-|
|Working tree|A local directory containing files that can viewed and edited.|
|Staging area|An intermediate area containing changes selected for the next commit.|
|Commit |A recorded snapshot of staged changes with a message, author and date.|
|Branch |A movable pointer to a line of commits that supports independent development.|
|Merge|The process of combining changes from different branches.|
|Remote|A reference to another repository, like on GitHub.|
|Push|Uploading local commits to a remote repository.|
|Pull|Retrieving and integrating changes from a remote repository.|
|Clone|Creating a local copy of an existing repository.|



