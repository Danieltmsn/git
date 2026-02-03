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
git log #shows logs
```

**You should be able to see:**
- Added comment in line 3
- Changes in line 4 & 5

#### Did the student make two separate commits, with the first commit for the comment in line 1 and the second commit for the changes made to lines 3 and 4, as instructed?

**Yes this can be vefiried with:**
```bash
git log #shows logs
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








