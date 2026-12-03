Follow these commands one by one in \*\*Git Bash\*\* to add your DevOps theory notes to your GitHub repository.



\### \*\*Step 1: Open your project folder\*\*



```

cd your-repository-name

```



If you are already inside your Git repository, skip this step.



\### \*\*Step 2: Create the folder\*\*



```

mkdir -p 01-devops-theory

```



\### \*\*Step 3: Create the Markdown file\*\*



```

touch 01-devops-theory/devops-basics.md

```



\### \*\*Step 4: Open the file in Notepad\*\*



```

notepad 01-devops-theory/devops-basics.md

```



\- Copy the DevOps theory notes I provided.

\- Paste them into Notepad.

\- Press `Ctrl + S` to save.

\- Close Notepad.



\### \*\*Step 5: Check the file content\*\*



```

cat 01-devops-theory/devops-basics.md

```



\### \*\*Step 6: Check Git status\*\*



```

git status

```



\### \*\*Step 7: Add the file to Git\*\*



```

git add 01-devops-theory/devops-basics.md

```



\### \*\*Step 8: Commit the changes\*\*



```

git commit -m "Add DevOps basics theory notes"

```



\### \*\*Step 9: Push to GitHub\*\*



```

git push origin main

```







Completed



\&#x20;Your DevOps theory notes should now be uploaded to GitHub.







\### \*\*All commands together\*\*



You can copy these commands one by one:



```

mkdir -p 01-devops-theory



touch 01-devops-theory/devops-basics.md



notepad 01-devops-theory/devops-basics.md



git status



git add 01-devops-theory/devops-basics.md



git commit -m "Add DevOps basics theory notes"



git push origin main

```



\*\*Important:\*\* Paste and save your notes in Notepad before running the Git commands.



To verify your upload, open your GitHub repository in Chrome and check:



```

01-devops-theory/

&#x20;   └── devops-basics.md

```



If your branch is not called `main`, check it using:



```

git branch

```ssssssssss

