## AUDIT GUIDE

**The student must provide you with a file containing the solutions for each task. Furthermore, they should showcase their commit history on GitHub, facilitating your review of the evolution of their work and the strategies employed to complete each task. This commit history is crucial to the evaluation process. Please ensure that the submission includes both the solution file and the link to the GitHub repository containing the commit history. In the absence of the link, kindly request the student to provide it.**

### Setup and Installation

#### Did the student successfully install Git on their local machine?

**Answer:** Yes this can be verified using:
```bash
git version
```

#### Did the student configure Git with a valid username and email address?

**Answer** Yes this can be verified using:
```bash
git config --global user.name #view username
git config --global user.email #view email
git config --global --list #view all info
```

### Git commits to commit

#### Did the student navigate to the work directory and create a subdirectory named hello?
```bash
mkdir hello #create directory
cd hello #go in the file
```

#### Did the student generate a file named hello.sh with the content echo "Hello, World" inside the hello directory?
```bash
touch hello.sh #create file
nano hello.sh #open and edit file
#type "Hello World" in nano
```

#### Did the student initialize a Git repository in the hello directory?
```bash
git init #create git repository
```

#### Did the student use the git status command to check the status of the repository?
```bash
git status #check status of repository
```

#### Did the student modify the hello.sh file content with the provided echo "Hello, $1"?
```bash
nano hello.sh #open and edit file
#!/bin/bash
#name=${1:-"World"}
#echo "Hello, $name"

```

#### Did the student stage the modified hello.sh file, commit the changes to the repository, and ensure that the working tree is clean afterward?
```bash
git add hello.sh #adds file to the staging area
git commit -m "first change" #commits the changes
git push #pushes commits to the remote repository
```
#### Did the student further modify the hello.sh file to include comments, and then make two separate commits as instructed?

**Answer:** Yes this can be verified using:
```bash
#first commit
nano hello.sh
git add hello.sh
git commit -m "update"

#!/bin/bash
# Default is World
# name=${1:-"World"}
# echo "Hello, $name"


nano hello.sh
git add hello.sh
git commitn -m "second update"
git log #shows logs

#!/bin/bash
# Default is World
# Author: Daniel Tymoshenko (danieltymoshenko@gmail.com)
# name=${1:-"World"}
# echo "Hello, $name"


```

**You should be able to see:**
- Added comment in line 3
- Changes in line 4 & 5

#### Did the student make two separate commits, with the first commit for the comment in line 1 and the second commit for the changes made to lines 3 and 4, as instructed?

**Yes this can be vefiried with:**
```bash
git log --oneline #shows logs
```

### History

#### Did the student display the Git history of the working directory with the git log command?
```bash
git log #shows logs
```

#### Did the student successfully display a condensed view of the Git history, showing only commit hashes and messages using the "One-Line History" format?
```bash
git log --oneline #shows logs in one line
```

#### Was the student able to customize the log output to display the last 2 entries?
```bash
git log -2 #shows last 2 commits
```
#### Did the student successfully demonstrate viewing commits made within the last 5 minutes?
```bash
git log --since="5 minutes ago"
```

#### Did the student successfully customize the format of Git logs and display them according to this example * e4e3645 2023-06-10 | Added a comment (HEAD -> main) [John Doe]?
```bash
git log --pretty=format:"* %h %ad | %s (%d) [%an]" --date=short
```

### Check It Out

#### Did the student successfully restore the first snapshot of the working tree and print the content of hello.sh?
```bash
git checkout <first-commit-hash> hello.sh # only checks hello.sh
cat hello.sh

# Restores only hello.sh to the first commit state
```

#### Did the student successfully restore the second recent snapshot and print the content of hello.sh?
```bash
git checkout <second-commit-hash> hello.sh #only checks hello.sh
cat hello.sh
```

#### Did the student ensure that the working directory reflects the latest version of hello.sh from the main branch without using commit hashes?

```bash
git checkout main hello.sh
```

### TAG ME 

#### Did the student successfully tag the current version of the repository as v1?

```bash 
git tag v1 #tagged
git log --oneline #verify
```

#### Did the student successfully tag the version immediately prior to the current version as v1-beta, without relying on commit hashes?
```bash
git tag v1-beta HEAD~1 #command used
git log --oneline #verify
```

#### Did the student navigate back and forth between the two tagged versions, v1 and v1-beta?
```bash
git checkout v1 #navigate to v1
git checkout v1-beta #navigate to v1-beta
```

#### Did the student display a list of all tags present in the repository to verify successful tagging?
```bash
git tag #check all tags
```

### Changed your mind?

#### Did the student successfully revert the modifications made to the latest version of the file, restoring it to its original state before staging using a Git command?
```bash
git restore hello.sh #Reverts uncommited changes
```

#### Did the student introduce unwanted changes to the file, stage them, and then successfully clean the staging area to discard the changes?
```bash
git add hello.sh #adds the file into staging area
git restore --staged hello.sh #removes the staged file
```

#### Did the student add unwanted changes again, stage the file, commit the changes, and then revert them back to their original state?
```bash
git add hello.sh
git commit -m "Add changes"
git revert HEAD

#Creates a new commit that undoes the previous commit
```

#### Did the student tag the latest commit with oops and remove commits made after the v1 version, ensuring that the HEAD points to v1?
```bash
git tag oops
git reset --hard v1
```

#### Did the student display the logs with the deleted commits, particularly focusing on the commit tagged oops?
```bash
git log --oneline --decorate
#Shows tags including oops
```

#### Did the student ensure that unreferenced commits were deleted from the history, with no logs remaining for these deleted commits?
```bash
git log --all --graph --oneline 
#verify log
```

#### Did the student add author information to the file and commit the changes?
```bash
git log --oneline 
git show fc0822a

```

#### Did the student update the file to include the author email without making a new commit, but included the change in the last commit?
```bash
git log -1 --pretty=full
#verify the information
```

### Move It

#### Did the student successfully move the hello.sh program into a lib/ directory using Git commands?

```bash
ls lib/
#should show hello.sh inside lib/
```

#### Did the student commit the move of hello.sh?
```bash 
git log --oneline
# 1b0876d Move hello.sh to new directory
```

#### Did the student create and commit a Makefile in the root directory of the repository with the provided content?
```bash
ls Makefile
#located in the root directory
```

### Blobs, Trees and Commits

#### Ask the student to navigate to the .git/ directory and explain the purpose of each subdirectory, including objects/, config, refs/, and HEAD.
```bash
cd .git
ls

# objects/ → stores all Git objects (commits, trees, blobs, tags)
# config → repository configuration (username, remotes, branch info)
# refs/ → pointers to branches (heads/) and tags (tags/)
# HEAD → points to the currently checked-out branch
```

#### Was the student able to explain the purpose of each subdirectory, including objects/, config, refs, and HEAD?

**Future me i hope you are able**

#### Did the student successfully find the latest object hash within the .git/objects/ directory using Git commands?
```bash
git log -1 --pretty=format:%H
#latest object hash from .git/objects/
```

#### Was the student able to print the type and content of this object using Git commands?
```bash
git cat-file -t 7aeb4fa #shows type: commit
git cat-file -p 7aeb4fa #prints commit content
```

#### Did the student use Git commands to dump the directory tree referenced by a specific commit?
```bash
git cat-file -p 7aeb4fa       # Copy the tree hash from output
git cat-file -p fcfab838e1da792d0ca03c3b38399a2baffa3d39   # Dump the directory tree
```

#### Were they able to dump the contents of the lib/ directory and the hello.sh file using Git commands?
```bash
git cat-file -p b47b7e216f8affd63afa6f50692ee5296e9fd6eb #dump the lib/ directory tree 
git show 7aeb4fa:lib/hello.sh #show contents of hello.sh
```

### Branching, Merging & Rebasing

#### Did the student successfully create and switch to a new branch named greet?
```bash
git branch #to view all branches
git checkout greet #switch branch
git checkout main #switch back
```

#### Did the student create and commit a new file named greeter.sh in the lib/ directory with the provided code?
```bash
git log --oneline -- lib/greeter.sh #check the commit
cat lib/greeter.sh #open the file
```

#### Did the student update the Makefile with the comment, stage, and commit the changes?
```bash
git log --oneline -- Makefile
cat Makefile
```

#### Was the student able to compare and show differences between main and greet for Makefile, hello.sh, and greeter.sh?
```bash
git diff master..greet -- Makefile lib/hello.sh lib/greeter.sh #checks differences
#terminal will not print because greet is fully merged into master basically the files are identical in both branches
```

#### Did the student generate a README.md file with the provided content and commit it?
```bash
git log --oneline -- README.md #check commits
cat README.md #open readme
```

#### Did the student draw a commit tree diagram illustrating the diverging changes between all branches to demonstrate the branch history?
```bash
git log --oneline --graph --all --decorate #ccan see that main and greet are deverging
```

### Conflicts, merging and rebasing

#### Did the student successfully merge the changes from the main branch into the greet branch?
```bash
git checkout greet #switch to greet branch
git merge master #to merge master into greet
git log --oneline --graph # you see a |\ pattern above it, meaning two branches came together.
```

#### Did the student make the specified changes to the hello.sh file in the main branch and commit them?
```bash
git checkout master #switch branches
git log -1 -- lib/hello.sh #check last commit message on hello.sh
``` 

#### Did the student attempt to merge the main branch into the greet branch creating a conflict during the merge?
```bash
git checkout greet
git merge master
```

#### Did the student successfully resolve the conflict, accepting changes from the main branch?
```bash
cat lib/hello.sh
```
#### Did the student commit the conflict resolution changes?
```bash
git log --oneline -- lib/hello.sh
git show b416978 #commit hash
```

#### Did the student return to the point before the initial merge between main and greet?
```bash
git switch greet
git reset --hard <commit-before-merge>
```
#### Did the student rebase the greet branch on top of the latest changes in the main branch?

```bash
git switch greet
git rebase main
git log --oneline --graph --decorate #shows linear history without merge commits
```

#### Did the student successfully merge the changes from the greet branch into the main branch?
```bash
git switch main #switches to main
git merge greet #merge greet
git log --oneline --graph --decorate
```
#### Ask the student to explain the difference between merging and rebasing, and if they understand fast-forwarding.

```bash
#Merging combines histories of two branches together
#Rebasing moves commits from one branch to another
#Fast-forward occurs when the branch being merged has no divergent commits
```

#### Did the student demonstrate an understanding of fast-forwarding?
```bash
git merge --ff-only greet #fast-farward
```
#### Was the student able to explain the difference between merging and rebasing?

```bash
#Merging combines two branches creating a new merge commit
#Rebasing moves the commits of your branch on top of another branch
```

### Local & Remote Repositories

#### Did the student complete the cloning process of the hello repository to cloned_hello?

```bash
cd work/
ls
cd cloned_hello
```

#### Did the student fetch and merge changes from the remote repository into the main branch?

```bash
git fetch origin
git merge origin/main
git log --oneline --graph --decorate
```

#### Did the student list both remote and local branches, make changes to the original repository, and synchronize the cloned repository with remote changes? 
```bash
git branch
git branch -r
git fetch origin
git log --oneline --graph --decorate
```

#### Did the student successfully clone the hello repository into the work/ directory as cloned_hello, without using the copy command?
```bash
cd work/
git clone <repourl> cloned_hello
ls
```

#### Did the student show the logs for the cloned_hello repository?
```bash
git log --oneline --graph --decorate
```

#### Did the student display the name of the remote repository (origin) and provide more information about it?
```bash
git remote -v #shows remote repos
git remote show origin #more info
```

#### Did the student list all remote and local branches in the cloned_hello repository?
```bash
git branch         # local
git branch -r      # remote
git branch -a      # all
```

#### Did the student make changes to the original repository, update the README.md file with the provided content, and commit the changes?
```bash
cat README.md
git log --oneline -1
```

#### Inside the cloned repository (cloned_hello), did the student fetch the changes from the remote repository and display the logs, ensuring commits from the hello repository are included?

```bash
git show c43c21e

# It’s relevant because:

# It is a new commit made in the original repo.

# It appears in the cloned repo log.

# That proves git fetch worked.
```

#### Did the student merge the changes from the remote main branch into the local main branch?
```bash
git log --oneline --graph --decorate

# Since the merge was a fast-forward, no new merge commit was created. Local master now points to the same commit as origin/master. This proves that changes from the remote main branch were merged into the local branch.
```

#### Did the student add a local branch named greet tracking the remote origin/greet branch?
```bash
git branch -vv #show local branches and their upstream
```

#### Did the student add a remote reference to their Git repository?
```bash
git remote -v #shows remotes urls
```

#### Did the student push the main and greet branches to the remote repository?

```bash
git branch -vv

#This command confirms that the local branches exist
```

#### What is the single git command equivalent to what you did before to bring changes from remote to local main branch?

```bash
git pull
```

### Bare Repositories

#### What is a bare repository and why is it needed?

A bare repository is a git repository without a working directory. It only contains the .git folder.

Its needed so multiple people can push and pull safely from it safely so things like conflics or accidental overwrites dont happen


#### Did the student successfully create a bare repository named hello.git from the existing hello repository?

```bash
ls hello.git #navigate to the work directory
```

#### Did the student add the bare hello.git repository as a remote to the original repository hello?

```bash
cd hello 
git remote -v

#output: shared  ../hello.git (fetch)
# shared  ../hello.git (push)
```
#### Did the student change the README.md file in the original repository, commit the change, and push it to the shared repository?
```bash
#inside work/hello
cd work/hello
git log --oneline -- README.md
git show c43c21e 
```

#### Did the student switch to the cloned repository cloned_hello and successfully pull down the changes just pushed to the shared repository?

```bash
git show c43c21e
```






























































