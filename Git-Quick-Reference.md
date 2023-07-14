Things to remember when working on your Git repo:
- It’s good practice to keep the master branch clean of changes you make, and only to pull things into it from upstream. Do your new work on a branch instead!

***
When you want to make changes from an existing branch:
1. Check that you're in the branch you want to branch off of
   - `git branch`
1. Pull any changes that might have occurred since your last pull
   - `git pull`
1. Create a new branch and switch to that branch
   - `git checkout -b <branch_name>`

***
When pushing changes to your branch:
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
   - (optional) `git tag <tag_name>`
   - `git push origin <branch_name>`
   - (optional) `git push tags`
1. Go to https://github.com and verify commits and tags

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
If you want to branch from someone's GitHub repo:
- `git remote add <their_username> https://github.com/<their_username>/<repo_name>.git`
- `git fetch <their_username>`
- `git checkout -b <my_branch_name> <their_username>/<their_branch_name>`

***
If you already trashed a file before using `git remove`:
- The file is stored in your git repository but they are no longer part of your working directory
- You have to remove it first form the cache (index) `git rm --cached <deleted_file>`

***
To revert uncommited changes:
- 'git clean -nd' to preview the changes, to ensure you don't unintentionally remove untracked files or directories that you care about
  - `git clean -i` for interactive mode
  - `git clean -fd` to force remove files and directories
- `git checkout -- path/to/the/file.txt` undos the changes to one file in the repo
  - 'git checkout -- .' undos only unstaged changes in your current working directory
  - `git checkout --` lists the files that will be reverted (just lists, no action taken)
- 'git reset --hard' undos both staged and unstaged changes (undos all the changes you've introduced since your last commit)
    
***
| Command | Description	| Example |
| --------------- | ------------------------ |------------------ |
| `git help` | Get help on a command | `$ git help push` |
| `git status` | Show the status of the repository | `$ git status` |
| `git branch -a` | Get a list of all available branches | `$ git branch -a` |
| `git checkout <branch name>` | Checkout a branch | `$ git checkout master` |
| `git fetch` | Copy changes into your local Git repo | `$ git status` |
| `git pull` | Copy changes from a remote repository into your working directory | `$ git status` |
| `git add <name>` | Add given file or directory to staging area | `$ git add foo` |
| `git add -A` | Add all files or directories to staging area | `$ git add -A` |
| `git commit -m` | Commit staged changes with a message | `$ git commit -m "Add thing"` |
| `git commit -am` | Stage and commit changes with a message | `$ git commit -am "Add thing"` |
| `git diff` | Show diffs between commits, branches, etc. | `$ git diff` |
| `git commit --amend` | Amend the last commit | `$ git commit --amend` |
| `git show <SHA>` | Show diff vs. the SHA | `$ git show fb738e…` |

- https://www.git-tower.com/blog/git-cheat-sheet/
- https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet
- https://git-scm.com/docs