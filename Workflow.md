# How to git

The following section briefly explains the workflow used throughout the _Trip it!_ project.

## General guidelines

The following steps should be followed for each ticket you work on.
1. Create a **new branch** for each **feature** (if you are working on the same feature, but a different ticket, use the already existing feature branch).Please `checkout development` and create a branch from there.
2. _commit_ and _push_ your work only to the feature branch in question. Create commits for each major step, do not commit all your work in one single commit, try to divide it (divide and conquer ;) ).
3. Once finished with the work create a **pull request**. This will be used to merge the changes into the `develop` branch. Create the pull request using the github webinterface and describe the content of the commits included in the pull request.

## git commands (command line)

### Checkout
To checkout a branch and synchronize the local repository with the branch
```
git checkout <branchName>
```

### Create a new branch
Create a new branch, branching off the one currently checked out:
```
git checkout -b [name_of_your_new_branch]
```

### Status
To see the current status of your local branch, changes taken into account will be **green**, changes not yet taken into account will be **red**
```
git status
```

### Add files
To add files to be taken into account:
```
git add <filename>
```
Check that they have been added successfully by checking the _status_.
To add **all** files (not recommended)
```
git add --all
```

### Commit
To commit your changes to the local repository and add a commit _message_ describing the content of the commit:
```
git commit -m "Your commit message"
```

### Undo recent changes
If you committed something you did not want to use the following command to get the commit back into you staging area, which means you can work on them again and then commit again the real changes you wanted to have. (refer to `add` and `commit` to do so).
```
git reset HEAD~  
```

### Push
To push your local commits to the remote repository

If its your first push, the branch has to be configured to push to the same named branch on github
```
git push origin [name_of_your_new_branch]
```

If it's not your first push, it's easier:
```
git push
```

### Fetch
To fetch changes from the remote repository
```
git fetch
```

### Get changes
To synchronize the changes on the remote repository with your local repository
```
git pull
```

### Merge
To merge a branch into the one you are currently working on:
```
git merge <branchYouWantToMerge>
```

## Example setup
To start working on a new feature, you can either create a new branch in the github webinterface or use the following commands as a base to do so from the terminal, you can use the _AndroidStudio_ terminal. The example feature is called **Example** and the associated ticket is labeled **TI-99-Example**
```
git checkout develop
git checkout -b feature/TI-99-Example
```
