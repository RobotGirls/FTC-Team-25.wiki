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