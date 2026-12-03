\# GITHUB BASICS – THEORY NOTES



\## 1. What is GitHub?



GitHub is a cloud-based platform used to store, manage, and share source code using Git.



It helps developers collaborate on projects and track code changes.



\## 2. What is Git?



Git is a distributed version control system used to track changes in files and source code.



It allows developers to manage different versions of their projects.



\## 3. Difference Between Git and GitHub



| Git | GitHub |

|---|---|

| Version control tool | Cloud-based hosting platform |

| Works locally | Works online |

| Tracks code changes | Hosts Git repositories |

| Command-line tool | Web-based platform |



\## 4. What is a Repository?



A repository (repo) is a storage location where project files, folders, and their version history are maintained.



Types:

\- Local Repository – Stored on your computer.

\- Remote Repository – Stored on platforms such as GitHub.



\## 5. What is a Branch?



A branch is a separate line of development in a Git repository.



It allows developers to work on new features without directly changing the main branch.



Common branches:

\- main

\- develop

\- feature



\## 6. What is the Main Branch?



The main branch is the primary branch of a Git repository. It usually contains the stable version of the project.



\## 7. What is a Commit?



A commit is a saved snapshot of changes made to files in a Git repository.



Example:



```bash

git commit -m "Initial commit"

```



\## 8. What is Push?



Push is used to upload local commits to a remote repository such as GitHub.



```bash

git push origin main

```



\## 9. What is Pull?



Pull is used to download changes from a remote repository and integrate them into the current local branch.



```bash

git pull origin main

```



\## 10. What is Clone?



Clone is used to download an existing remote repository to your local computer.



```bash

git clone repository-url

```



\## 11. What is Fork?



Fork is a copy of another user's GitHub repository under your own GitHub account.



It allows you to make changes independently without modifying the original repository.



\## 12. What is Merge?



Merge is used to combine changes from one branch into another branch.



```bash

git merge branch-name

```



\## 13. What is a Pull Request (PR)?



A Pull Request is a request to merge changes from one branch or fork into another branch.



It allows team members to review code before merging.



\## 14. What is README.md?



README.md is a documentation file that explains the project.



It usually contains:

\- Project title.

\- Project description.

\- Installation steps.

\- Usage instructions.

\- Technologies used.

\- Screenshots.



\## 15. What is .gitignore?



.gitignore is a file that tells Git which untracked files and folders should be ignored.



Example:



```text

node\_modules/

.env

\*.log

```



\## 16. What is GitHub Issues?



GitHub Issues is used to track bugs, errors, tasks, and feature requests in a project.



\## 17. What is GitHub Actions?



GitHub Actions is an automation platform used to build, test, and deploy applications.



It supports CI/CD workflows.



\## 18. What is a Remote?



A remote is a reference to a repository hosted on another server, such as GitHub.



Example:



```bash

git remote add origin repository-url

git remote -v

```



\## 19. What is a Merge Conflict?



A merge conflict occurs when Git cannot automatically combine changes because different branches have modified the same part of a file.



It must be resolved manually.



\## 20. What is Git Status?



Git status shows the current state of the working directory and staging area.



```bash

git status

```



\## 21. Important Git and GitHub Commands



| Command | Purpose |

|---|---|

| git init | Initialize a Git repository |

| git status | Check repository status |

| git add . | Stage all changes |

| git add filename | Stage a specific file |

| git commit -m "message" | Save changes |

| git log | View commit history |

| git branch | List branches |

| git switch branch-name | Switch branches |

| git checkout -b branch-name | Create and switch branches |

| git merge branch-name | Merge branches |

| git remote -v | View remote repositories |

| git push origin main | Upload commits |

| git pull origin main | Download and integrate changes |

| git clone URL | Clone a repository |

| git diff | View file differences |

| git restore filename | Discard unstaged file changes |



\## 22. Difference Between Push and Pull



\- Push: Sends local commits to the remote repository.

\- Pull: Downloads and integrates remote changes into the local repository.



\## 23. Difference Between Clone and Fork



\- Clone: Downloads a repository to your computer.

\- Fork: Creates a copy of a repository in your GitHub account.



\## 24. Benefits of GitHub



1\. Stores projects online.

2\. Supports team collaboration.

3\. Tracks code changes.

4\. Maintains project history.

5\. Supports code reviews.

6\. Provides issue tracking.

7\. Supports automation using GitHub Actions.

8\. Helps developers showcase their projects.



\## 25. Important Interview Questions



\*\*1. What is GitHub?\*\*



GitHub is a cloud-based platform used to host Git repositories and collaborate on software projects.



\*\*2. What is Git?\*\*



Git is a distributed version control system used to track changes in source code.



\*\*3. What is a repository?\*\*



A repository is a location where project files and their version history are stored.



\*\*4. What is a commit?\*\*



A commit is a saved snapshot of changes in a Git repository.



\*\*5. What is a branch?\*\*



A branch is a separate line of development in a repository.



\*\*6. What is a Pull Request?\*\*



A Pull Request is a request to review and merge code changes into another branch.



\*\*7. What is a merge conflict?\*\*



A merge conflict occurs when Git cannot automatically combine changes from different branches.



\*\*8. What is .gitignore?\*\*



It is a file used to specify which untracked files Git should ignore.



\*\*9. What is GitHub Actions?\*\*



GitHub Actions is an automation tool used to run workflows for building, testing, and deploying applications.



\*\*10. What is the difference between Git and GitHub?\*\*



Git tracks changes in code, whereas GitHub hosts Git repositories online and supports collaboration.



\---



\## Conclusion



Git and GitHub are important tools in DevOps. Git manages code versions, while GitHub helps developers store, share, review, and collaborate on projects.s

