## Git Fundamentals

### Introduction
This project is designed to introduce core git fundamentals like version control, commit history, branching, tagging, rebasing, merging and working with local, remote and bare repositories. All the tasks were completed in stages which can be refleted in the commit history.

### Project Structure
```
work/
└── hello/
    └── hello.sh
myjourney.md
README.md
```

<<<<<<< HEAD
### Commit Tree Diagram
*   (main) Add README
|
*   Add Makefile
|
*   Move hello.sh to lib/
|
| * (greet) Update Makefile comment
| |
| * Update hello.sh to use greeter
| |
| * Add greeter function
|/
*   Various previous commits

=======
>>>>>>> 392f91713a066ae268d9fd937c930febaf151383

### Git Commits to Commit 

#### Initial Setup
* Created hello/ directory
* Added hello.sh with:

``` bash 
echo "Hello, World"

```

* Initialized Git repository


### History & logs

#### Full History
``` bash
git log
```
#### One-line History
``` bash
git log --oneline
```
#### Controlled Entries
* Last 2 commits:
``` bash
git log -2
```
* Commits from last 5 minutes:
``` bash
git log --since="5 minutes ago"
```
#### Custom Log Format
``` bash
git log --pretty=format:"* %h %ad | %s (%d) [%an]" --date=short
```

#### Checking Out Snapshots
* First snapshot
```bash
git checkout HEAD~2
```
* Second snapshot
```bash
git checkout HEAD~1
```
* Latest Version
``` bash
git checkout master
```
#### Taging
* Current version tagged as v1
* Previous version tagged as v1-beta
```bash
git tag v1
git tag v1-beta HEAD~1
```
#### Navigation
``` bash
git checkout v1
git checkout v1-beta
```
#### List Tags
``` bash
git tag
```

### Reverting & Cleaning Changes

#### Unstaged Changes
``` bash
git checkout -- hello.sh
```
#### Staged Stanges
``` bash
git reset hello.sh
```
#### Committed Changes
``` bash
git revert HEAD
```
#### Removing Commits After v1
``` bash 
git reset --hard v1
```
Deleted commits can be verified with:
``` bash
git reflog
```
Garbage collection:
```bash
git gc
```

### Moving Files
Moved hello.sh into lib/ using Git
``` bash
git mv hello.sh lib/hello.sh
git commit
```

### Objects, Trees, and Commits

#### Exploring .git/

* **objects/** stores blobs, commits and trees
* **refs/** branch and tag references
* **HEAD** current pointer
* **config** repository configuration

#### Inspecting Objects 
```bash
git cat-file -t <hash>
git cat-file -p <hash>
```
#### Dumping Trees
```bash
git ls-tree HEAD
git ls-tree HEAD:lib
git show HEAD:lib/hello.sh
```
### Branching 

#### Greet Branch
```bash
git checkout -b greet
```
Added:
* **lib/greeter.sh**
* Updates done on **lib/hello.sh**
* Updated **Makefile**

Differences between branches:
```bash
git diff master greet
```

### Conflicts, Merging & Rebasing

#### Merge main & greet
```bash
git merge master
```
This command brings changes from master into your current branch

#### Conflict Resolution
* Conflict in **hello.sh**
* Accepted changes from main
* Resolved it manually and commited

#### Rebasing 
``` bash
git rebase master
```

### Merge greet & greet
``` bash
git checkout master
git merge greet
```

* Merge preserves history
* Rebase rewrites history


### Local & Remote Repositories

#### Clone
``` bash
git clone hello cloned_hello
```
#### Remotes
``` bash
git remote -v
```
Shows the remote repositories your repo is connected to

#### Fetch & Merge
``` bash
git fetch
git merge origin/master
```
**Single-command equivalant**
``` bash
git pull
```

### Bare Repositories
A bare repository has no working files. Its used as a shared repo for collaboration so others can push and pull safely without editing the files

#### Creation 
``` bash
git clone --bare hello hello.git
```

### Conclusion 
This project shows practical Git usage from basic things to more advanced ones. All the requirements were completed with a clear commit history and documented steps ensuring understanding and simplicity




This is the Hello World example from the git project. (changed in the original)
