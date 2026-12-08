Reflection



Q1. Why is a commit history useful when maintaining software?



Commit history is useful because it allows developers to track changes made to a project over time. For example, if a bug appears after updating a file, developers can check the commit history to identify which change may have caused the problem. In my repository, commits such as "Add README for SCM evidence repository" and "Add student name to README" help me identify what was changed at each stage. This makes it easier to understand, maintain and troubleshoot the project.



Q2. Explain the difference between Git and GitHub, using your two repositories as examples.



Git is a version control system that runs on my computer and helps me track changes in project files. GitHub is an online platform that hosts Git repositories and supports collaboration between developers. For example, I used Git to manage my local `scm-lab-evidence` repository before pushing it to GitHub. I also completed the GitHub Skills exercise using the `skills-introduction-to-github` repository, where I practised creating branches, commits and pull requests.



Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce?



Working on a separate branch reduces the risk of introducing incomplete or incorrect changes directly into the main branch. It allows developers to work on new features or modifications without affecting the stable version of the project. A pull request also allows changes to be reviewed before they are merged into the main branch. This helps prevent errors and makes collaboration safer.



Q4. State which of your commands changed only your computer and which changed GitHub.



Commands such as `git init`, `git add`, `git commit`, `git branch`, `git switch` and `git merge` changed my local repository on my computer. The `git remote add origin` command configured the connection to my GitHub repository but did not upload any files. The `git push -u origin main` command uploaded my local commits to GitHub. Therefore, pushing is the command that transferred my local changes to the online repository.





## Concept Table

| Concept | Definition |
|---|---|
| Repository | A project folder plus its full history. |
| Working tree | The files you see and edit. |
| Staging area | A list of changes chosen for the next commit. |
| Commit | A saved snapshot with a message, author and date. |
| Branch | A movable pointer to a line of commits, used for parallel work. |
| Merge | Combines the work of two branches. |
| Remote | A copy of the repository on another server, for example origin on GitHub. |
| Push / Pull / Clone | Push uploads commits; Pull downloads and integrates commits; Clone copies a remote repository for the first time. |
