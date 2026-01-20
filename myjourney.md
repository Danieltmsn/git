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
















