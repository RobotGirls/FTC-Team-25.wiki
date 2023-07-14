To make sure code changes are easy to understand, follow this workflow when pushing changes

1. Check that you're in the branch you want to push changes to
   - `git branch`
1. Pull any changes that might have occurred since your last pull
   - `git pull`
1. Check the status of your repo
   - `git status`
   - If you want to check the specific changes you made to a particular file, use `git diff <filename>`
1. Add, commit, and push your changes
   - `git add <filename1> <filename2> ...`
   - `git commit -m “<description of changes made>”`
   - `git tag <tag-name>`
   - `git push origin <branch-name>`
   - `git push tags`
1. Go to https://github.com and verify tags and commits

***

If you are continuing from your own previous work:
- Then nothing special, continue working and check in code at the end

***

If you are taking over someone else’s work:
- Make sure all your current changes are commit per method above
- Switch to master
- Check out a new branch from the person you are resuming from
- At the end create tags per method above

***

If you need a single file from someone else’s branch:
- `git fetch`
- `git checkout origin/master -- path/to/file`

Example:
~~~
$ go25
$ git fetch ash SkyStone_meet2
$ git checkout ash/SkyStone_meet2 -- SkyStoneAutoMeet3.java
~~~

***
| Command	| Description	         | Example          |
| --------------- | ------------------------ |------------------ |
| `git help`	| Get help on a command	 | `$ git help push` |
| `git config`	| Configure Git	         | `$ git config --global …` |
| `source <file>`	| Activate Bash changes	 | `$ source ~/.bash_profile` |
| `mkdir -p`	| Make intermediate directories as necessary	| `$ mkdir -p java-tutorials/basics` |
| `git status`	| Show the status of the repository	| `$ git status` |
| `touch <name>`	| Create empty file	| `$ touch foo` |
| `git add -A`	| Add all files or directories to staging area	| `$ git add -A` |
| `git add <name>` | Add given file or directory to staging area	| `$ git add foo` |
| `git commit -m`	| Commit staged changes with a message	| `$ git commit -m "Add thing"` |
| `git commit -am`	| Stage and commit changes with a message	| `$ git commit -am "Add thing"` |
| `git diff`	| Show diffs between commits, branches, etc.	| `$ git diff` |
| `git commit --amend`	| Amend the last commit	| `$ git commit --amend` |
| `git show <SHA>`	| Show diff vs. the SHA	| `$ git show fb738e…` |
| `git checkout -b <branch name>` | Create a branch | `$ git checkout -b dev` |