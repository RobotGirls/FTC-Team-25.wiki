Objectives:
-what’s the working state - tested working (TW), tested not working(TNW), untested(UNT)
-what the origin - who it was last pulled from (DG, AD,AG, etc)
-what Terkel version (JP-SSM2-v1

Origin>state->


AD-SSM2-v7-DG-SSM2-v2-UNT

DG-SSM2-v3-JP-SSM2-v4-TW-

## Terkel Check-In
Check in Any and *ALL* Terkel updates
~~~
git add <filename1> <filename2>  (for every file that you want to commit
Git commit -m “Updated Terkel from TK-AD-SSM2-v3 and update X and Y”
Git tag TK-JP-SSM2-v1 
Git push origin <branch name>
Git push tags
~~~

Go to github.com and verify tags and commits


git add <filename1> <filename2>  (for every file that you want to commit
git commit -m “Meaningful commit message TK-JP-SSM-v2”

Scenarios:

If you are continuing from your own previous work,
Then nothing special, continue working and check in code at the end

If you are taking over someone else’s work,
Make sure all your current changes are commit per method above
Switch to master
Check out a new branch from the person you are resuming from
At the end create tags per method above

If you need a single file from someone else’s branch

git fetch
git checkout origin/master -- path/to/file

Example

go25
git fetch ash SkyStone_meet2
git checkout ash/SkyStone_meet2 -- SkyStoneAutoMeet3.java