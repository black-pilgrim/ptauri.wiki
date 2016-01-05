Git Workflow
############

1. Update your master branch to the latest version (git pull)
2. Create a local branch on your machine (git checkout -b \<branchname\>)
3. After finishing what you wanted to do check the status of your branch (git status)
  - Here you should see the files you've added or modified appear in red
4. Add you local changes to your commit list (git add -A)
  - After doing that all the files previously shown in red should now appear in green
5. Commit the changes to your local copy of the remote branch (git commit)
  - When using "git commit" without the optional "-m" a vim-like editor opens.
    The first line (appearing in yellow) is going to be the title of your commit message.
    The third line (appearing in white) is the start of the actual commit message.
    The second line (appearing in red) is not to be filled.
  - When using the optional "-m" you must add the commit right behind it (seperated by a space)
    ex. git commit -m "This is a nice commit" 
5. Push the changes to GitHub (git push origin \<branchname\>)
  - If it is the first time you push this branch, you should see it appear in the "Code" section of GitHub.
6. From here you have two options:
  - The first is adding more changes and restarting from 3
  - Create a Pull Request to merge your changes back to the master branch

Here is a list of the common git commands we use:

| Command | Description |
|------|-------|
| git checkout -b \<branchname\> | Adds a new local branch with the given name |
| git status | Checking status of current branch |
| git add -A | Adding all modified, newly created and deleted files to the commit |
| git commit [-m] | Committing the changes to your local branch |
| git push origin \<branchname\> | Pushing your changes to GitHub |
| git checkout master | Returning to your copy of the master branch |
| git reset --hard | Reset to latest pull you've made |
| git pull | Updating to latest version of the current branch |
| git remote update origin --prune | Update your list of remote branches on GitHub |
| git branch [-d|-D] \<branchname\> | Delete your local branch of name \<branchname\> |

