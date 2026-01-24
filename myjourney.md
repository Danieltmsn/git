# My Git Journey

## How I Started

In this file i will be documenting my whole journey learning git as a 21 year old with minimal experience

Here is how it all began:

I had used git before starting this project but i only knew the basic commands
* add
* commit
* push
* and a few more...
       
During our two week christmas break i decided to learn git because it was becoming daily routine on campus. I opted in for a 40 hour git course on Coursera and studied daily for about 3-4 hours before starting this project. I can definintely say that i learned a lot which made this project way easier for me to complete. Although i learned a lot more in the course i will be documenting in detail only the topics within the zone01 project.

## Chapter 1: Git Setup

### Initial Configuration

The journey began with a figuring out how to install Git on my MacBook device. I quickly learned a few things about **brew** which is a packet manager and after setting it up i used this command to install git
```bash
brew install git
```

After setting up git on my system i went through the cofiguration process

```bash
git config --global user.name "Daniel Tymoshenko"
git config --global user.email "danieltymoshenko@gmail.com"
git config --global core.editor "nano"
git config --global init.defaultBranch "main"
```

After manually setting up my details/preferences i wanted to be able to check them

```bash
git config --global --list
```

This command lists all the global git settings someone would configure on their computer

### What I Learned
This part wasn't just setting up software. I was entablishing my digital identity on my device. The details i attached would be attached to every commit that would become my professional signature. The choice of changing my branch name also taught me about Gits evolution and that word choices matter even in programming

### Challenge Faced
Initially i did not understand why i had to configure these settings locally and globally. After some research i understood that global settings are applied to all repositories on my computer while local settings are only applied to one specific repo. This was important to undertand in case a project needs different rules

### Key Insight 
Git Configuration is about establishing your identity. Well configured settings are very important because they show professional practices from the very first commit

## Chapter 2: Git Commits
My first exercise creating the hello/ directory contained a few lessons. 
```bash
git init
```
The simple act of running this command transformed my directory into a repository a space where all your changes could be
- tracked
- understood
- reversed

### My Workflow
```bash
mkdir work
cd work
mkdir hello
cd hello
touch hello.sh
nano hello.sh
echo "Hello, World"
git init
git add . 
git commit -m "first change"
```
### What I Learned
Commits are crucial because they create a clear history of changes. Each commit tracks what was changed, why it was changed and when. This makes it so much easier to track debug issues and track progress. They allow collaboration safely by isolating work into small manageable steps where changes can be reviewed/tested. In short they make developement well organized, reversible and collaborative which are all essential to build

### Challenge Faced
This exercise required two separate commits for different parts of the same file. One of them was for a comment change and the other was the logic change. This taught me that each commit should represent one logical change which makes the history easier to review understand and even revent if needed

## Chapter 3: Exploring History

### Learning from the Past
The history commands that really helped me master the commit history:
```bash
git log # Basic history
git log --oneline # Compact view
git log --graph --all # Visual branch relationships
git log --since="2 days ago" # Time-based filtering
git log -p "hello.sh" # See exacle changes to a file
```

### What I Learned
Git history is basically like your projects evolution. You can see the full history of your project in one place. You can track who mho made changes, when they were made and why. This makes debugging easier because you can find the bug when it was introduced. Overall a good git history is always needed to make the project look clean, professional and have control over the project's history

### Challenge Faced:
Learning and seeing all the different options of the **log command** i was a little overwhelmed. For example when and why should I use --onelin e vs --graph vs --stat?

**Through practice I learned:**

- **--oneline** Quick overview of all the commits
- **--graph** Commit history as a visual tree
- **--stat** Summary of changes per file are also shown
- **-p** Examining exact code changes

## Chapter 4: Check It Out

### Navigating Through History
The Git checkout commands
```bash
git checkout HEAD~2 #Go back two commits 
git checkout v1-beta #Visit a tagged version
git checkout -- hello.sh #Discard uncommited changes
```

### What I Learned

I learned that git checkout lets developers safely switch between branches and commits of a project. This allows you to test features or even inspect past stats of the code without affecting current work. By checking out branches or commits you can experiment freely. My favorite command that i now use daily is:
```bash
git checkout <commit-hash>
```
This command makes you check out the **exact** commit that you inputed. You can always find the exact commit hash by using:
```bash
git log
```

### Challenge Faced
This lesson was the most helpful so far combined with **Chapter 3**. I did not face many challenges but the one challenge i faced was returning to the present.
```bash
git checkout main
```
I was trying to return to the present with this command but it was not letting me. I panicked because i thought i broke my whole repo but i did some research and turns out my branch was called **master** and **not** main. I am glad i faced this simple challenge because i also learned how to check and even change my branch name

### Pro Tip Learned 
Always run **git status** after using git checkout since you can accidentally make changes while in detached HEAD state

## Chapter 5: Git Tags

You can tag commits to mark project milestones 
```bash
git tag v1 #Tags Commit
git show v1.0 #Examins tag details
```

### Pro tip 
You can also use the **checkout** command from Chapter 4 to checkout the exact version
```bash
git checkout v1
```

### What I Learned
Git Tags are pretty simple. They are used like bookmarks for important milestone commits. I understood very quickly why they are so useful. Imagine working on a big project where there are hundreds of commits and you are able to bookmark your most important milestones instead of scrolling through hundreds of commits. Tags make it easy to return to a version as well with **git checkout**. Tags help organize and track versions cleanly

### Tagging Strategy
- **v1.0.0**: Major releases (breaking changes)
- **v1.1.0**: Minor releases (new features, backwards compatible)
- **v1.1.1**: Patch releases (Fixing Bugs)
- **beta1**: Beta versions

### Challenge Faced:
At first i did not understand why tags were even a thing. I felt like it was a useless feature since we already have **git log** and **git commit**

I had this question:

- Why do we need tags if we already have commits

Commits include everything you need 
- Date
- Name
- Hash
- Message

**So why do we need git tag?**

But then i realized that tags are simply used as bookmarks to mark project updates to keep the repo clean and professional

## Chapter 6: Changed Your Mind?

### Mistakes Can Be Fixed

I found this section very important because it transformed my fear of mistakes into confidence. 

### Three Stages of Undoing
1. **Before staging**: git checkout -- filename
2. **After staging**: git reset HEAD filename
3. **After commiting**: git revert **or** git reset

### What I Learned
Git provides us with multiple safety nets. The exercise where I added bad comments, staged them and then cleaned the staging area just taught me the purpose of the staging area. Its a holding area where you can review your changes before commiting them.

### Revert vs Reset
```bash
git revert #Creates a new commit that undoes previous changes
git reset #Moves the branch pointer backwards
```
### Challenge Faced
The most complex exercise for me was tagging a commit as **oops** and then removing commits after **v1**. 

It taught me about:

```bash
git reset --hard #Go back to v1, discarding later commits
git reflog # See all reference changes
```

### Realization
The reflog is Git's ultimate safety net. Even after **reset --hard** the commits remain in the reflog for 90 days. This eliminated many of my fears of accidental destructive mistakes.

## Chapter 7: Move it

### Structuring Projects

Commands that i had to learn:

```bash
git mv hello.sh lib/ # Git-tracked move
git rm --cashed file.txt # Stop tracking but keep it locally
git clean -fd # Remove untracked files
```

### What I Learned:
Git tracks content, not the files. When you move files with Git commands (git mv), Git understands its the same content but in a new location so it preserves the history.

### Challenges Faced 
Personally this was one of the hardest lessons to understand for me. Understanding **git clean** was a bit tricky as well. 

```bash
git clean -f # Remove untracked files
git clean -fd # Remove untracked files and directories
git clean -n # Show what would be removed
```

**git clean** is used to remove untracked files from your working directory.

### Mistakes I Made 
When i was testing what **git clean** did i lost a few temp files i had for testing purposes.

**What I Should Have Done**
I should have used **git clean -n** to preview the files that i want to clean. Never run **git clean -f** like i did because the files can never be recovered since they are not tracked by git. Always make sure to track the files you want to keep. Painful but valuable lesson.

### Key Insight
Always use **git clean -n** to see what will be removed, you never want to lose your precious files on accident.

## Chapter 8: Blobs, Trees and Commits 

Exploring the .git/ directory was so confusing. It was like opening the hood of a car and knowing almost nothing about cars. I accessed the .git/ directory by first locating it and then using **ls -a** to make sure its there. There were so many directories inside it and after exploring for a while it felt like a never ending chaos. 

I was greeted by a lot of directories like:
- config
- hooks
- info
- refs
- objects

and a lot more...

The more i explore the more i understand but its still so confusing. So many things are familiar but some are **just not**

### What I Learned:

1. **Blobs**: File Contents
2. **Trees**: Directory Structures
3. **Commits**: Snapshots (author, messages)

From what i understood:

**Blobs** store the contents of files but they do not include folder/file names or some kind of structure its just the raw data of the file

**Trees** are like folder snapshots. It tells git which files exist, their names and where they are located. A tree connects folders to files and other folders showing the project's structure

**Commits** are snapshots of the project. I learned about them in Chapter 2. They include author, message, and a timestamp forming the projects history

### Challenges Faced
The exercise that required me to find the latest hash and then dump directory trees took me a long time to understand. But after doing some research and playing around with the **git ls-tree** command helped me visualize it

```bash
git ls-tree HEAD # Show tree for latest commit
git ls-tree HEAD lib/ # Show tree for lib directory 
```

## Chapter 9: Branching

### The Freedom to Experiment

Branching transformed my workflow tremendously

I was so excited to learn about branches. I worked with a few of my zone01 colleagues on some projects but since we are all newbies we havent expirimented with branches much. Its unfortunate because they are so helpful. Its like having multiple workspaces to expiriment on, propose new changes without breaking the main code. You can always switch between them, create new ones and compare the code between them. This teaches organized, safe developement using Git.

```bash
git branch greet #Create new branch
git checkout greet #Switch branch
```

Here are the two basic commands i first learned to operate with branches.

### What I Learned
Branches are **not** copies of code. They act like seperate workspaces where changes can be tested safely

**Branch Workflow**
1. Create branch for a new feature
2. Develop the feature
3. Test the feature
4. Merge back when ready

### Challenges faced 
Understanding on what branch i am at all times. Sometimes i forget to switch branches before committing and it creates a lot of confusion


## Chapter 10: Conflicts, merging and rebasing

Merges were once terrifying, but here is what i learned:

### The Conflict Scenario:
```bash
git checkout greet
git merge main #Conflict happens
#Conflict happens in hello.sh
```

**What should you do in this scenario?**
1. Identify what files conflicted(use git status)
2. Examine the differences (git diff)
3. Edit the files 
4. Mark as resolved
5. Complete the merge (git commit)

### The Rebase Alternative
Rebasing rewrites history by applying commits on top of another branch
```bash
git checkout greet
git rebase main #replay greet commits on updated main
```

### Challenge Faced
**When do i merge or rebase?**

**Merge** preserves history and shows collaboration timeline(good for branches that are shared)

**Rebase** creates a linear history, cleaner but it rewrites history(good for local branches)

## Chapter 11: Local and Remote Repositories
Without some of these commands its impossible to collaborate 
```bash
git remote add origin <url> #Connect to remote
git remote -v #check where you are connected
git remote remove origin #Remove remote
git fetch origin #Download without merging
```

and a lot more...

### What I Learned
A local repository lives on your computer and lets me work, commit and experiment safely by myself. A remote repository is just a shared version of a project and it gets stored online so people can collaborate and backup.

### Challenge Faced
**Understanding fetch/merge/pull**
I would say that i got very confused about what the difference was between **git pull** and **git fetch**. In my mind they did the same thing but there is a difference. 

**git fetch** updates info about the repote

**git pull** changes your branch immediately

### Audit Question 

**What is the single git command equivalent to what you did before to bring changes from remote to local main branch?**

```bash
git pull origin main
```

### A Few Skills Developed
- Adding multiple remotes(origin, upstream)
- Renaming remotes
- Changing the URL of a remote
- Inspecting remote details (git remote show origin)

## Chapter 12: Bare Repositories

Here are a few commands that i used to understand how git repositories work
```bash
git clone --bare hello hello.git #Create bare repository
git remote add shared ../hello.git #Add as remote
git push shared main # Push to bare repo
```

### What I Learned
Bare repositories have no working files. They only store commit history and branches. They are used as a shared repo where people can push and pull.

### Challenges I Faced
One of the biggest challenges i faced was trying to understand why everyone needs their own local repo. I have found very helpful using branches so i started wondering why we can't just work on the same remote. But then i kind of started understanding that bare repos are meant to be used as a library to store commits. I can now confidently say that bare repos prevent chaos in collaboration

## The End
After completing this Zone01 exercise, taking a 40 hour Coursera course and writing 12 chapters about Git, I finally feel like I'm starting to understand a lot more how powerful Git actually is in so many different ways. This project took me a whopping 18 days to complete(mainly because of the 40 hour course) **but it was so worth it**. Working on projects now is so much easier now. It was a bit confusing at first but it all makes sense now. I know one thing for a fact, Git will be a major tool in my future career, and by mastering it feels like i unlocked a whole new level of **Freedom**, **Professionalism** and **Contribution**. 





















































