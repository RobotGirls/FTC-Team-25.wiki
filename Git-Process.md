This page seeks to describe the steps for using Git on the teams.

Formatting note: items in the `gray boxes` are meant to be typed or pasted into your terminal. Anything in `<Angle Brackets>` needs to be replaced by the correct value for your use case.

# Standard Meeting Start

At the start of a standard meeting, where you are working on a feature that you or someone else was working on last time, follow these steps:

1. Open your terminal. This can be the terminal program on a Mac or Git Bash on a PC.
1. If you are working on a modification to Terkel, check out the correct branch for Terkel. Note: Most of the time, you will not be making updates to Terkel so these steps can be skipped.
    1. Type: `goterkel`
    1. Perform a `git fetch`
    1. Ensure you are on the right branch by `git checkout <branch name>`
    1. Perform a `git status`
    1. If you are not up to date, perform a `git pull`
1. Check out the correct branch for your team code.
    1. Depending on the team, type `go25` or `go5218`
    1. Perform a `git fetch`
    1. Ensure you are on the right branch by `git checkout <branch name>`
    1. Perform a `git status`
    1. If you are not up to date, perform a `git pull`
1. You are now ready to work on your code!

# Meeting End

At the end of each meeting, you should push the latest version of your code. This is to ensure that your progress isn't lost if you're not the next person to work on the code (for example, if you can't make the next meeting) or if something happens to your computer (computers have died mid-season before).

1. Open your terminal. This can be the terminal program on a Mac or Git Bash on a PC.
1. If you are working on a modification to Terkel, check out the correct branch for Terkel. Note: Most of the time, you will not be making updates to Terkel so these steps can be skipped.
    1. Type: `goterkel`
    1. Perform a `git fetch`
    1. Ensure you are on the right branch by `git checkout <branch name>`
    1. Perform a `git status`
    1. Add the files you have worked on with `git add <file>`
        1. Repeat this step for as many files as you have changed
    1. Write a commit message that tells us what you changed in these files. Good commit messages are short and specific. For example: "Created wrapper class for HuskyLens Camera" or "Updated ColorSensorTask to include a getColors function"
        1. `git commit -m "#<Issue Number> <Commit message inside the quotes>"`
        1. Get the issue number from the repo's "Issues" page. Adding the number with the `#` in front automatically adds the commit to the history of the issue.
    1. Push your changes with `git push`
1. Check out the correct branch for your team code.
    1. Depending on the team, type `go25` or `go5218`
    1. Perform a `git fetch`
    1. Ensure you are on the right branch by `git checkout <branch name>`
    1. Perform a `git status`
    1. Add the files you have worked on with `git add <file>`
        1. Repeat this step for as many files as you have changed
    1. Write a commit message that tells us what you changed in these files. Good commit messages are short and specific. For example: "Updated autonomous path so the robot now turns right instead of left" or "Changed the power on the lift motor to prevent string snapping"
        1. `git commit -m "<Commit message inside the quotes>"`
    1. Push your changes with `git push`
1. You have now pushed your code and are done for the meeting!

# Starting a New Branch

When you want to start on a new feature for your code, there are several steps.

1. Open a GitHub Issue in the appropriate repository where you will be making the changes.
    1. This could be in your team code repository (FTC-Team-25 and FTC-Team-5218, respectively) if you are updating a Teleop or Autonomous, or in Terkel if you are updating how a class works/making a new class.
    1. In your web browser, navigate to the correct repo, and click on "Issues" at the top of the page.
    1. Click on the green "New Issue" button on the right side of the page.
    1. Give your issue a descriptive title. Some examples include "Implement Autonomous path for position 1" or "Add drone-launching servo control code"
        1. NOTE: Issues are meant to be features that are being implemented. They are NOT supposed to be things like "Software for LM0" or anything that does not describe what work is being done in the code.
    1. Give your issue some more information in the "Leave a comment" box. This can include what you're thinking for what the autonomous path does or what kind of servo you are using.
    1. Click on the green "Submit new issue" button at the bottom.
    1. On the right side of the screen, there is a field called "Assignees," and a little gear icon next to it. If you're going to start work on this soon, assign yourself.
1. Update your local master branch.
    1. Open your terminal. This can be the terminal program on a Mac or Git Bash on a PC.
    1. Navigate to the correct repo. This can be `goterkel`, `go25`, or `go5218`, depending on the repo you are working on.
    1. Perform a `git fetch`
    1. `git checkout master`
    1. Perform a `git status`
    1. If you are not up to date, perform a `git pull`
1. Make a new branch
    1. `git checkout -b issue-<issue number from github>`
1. Push your new branch onto github with `git push --set-upstream origin issue-<issue number from github>`
1. You are now ready to work on your code! Remember to push your changes at the end of the meeting!

# Merge Code Back into Master

When your new feature is working, you are ready to merge it back into the main branch so that the rest of your team can benefit from your hard work.

1. Make sure your latest changes are committed and pushed! See the Meeting End steps for how to push if you need them.
1. Make sure your local master branch is up to date.
    1. Open your terminal. This can be the terminal program on a Mac or Git Bash on a PC.
    1. Navigate to the correct repo. This can be `goterkel`, `go25`, or `go5218`, depending on the repo you are working on.
    1. Perform a `git fetch`
    1. `git checkout master`
    1. Perform a `git status`
    1. If you are not up to date, perform a `git pull`
1. Check out your working branch with `git checkout <branch name>`
1. Perform the merge of the master branch into your branch.
    1. `git merge master`
    1. If there are no merge conflicts, a Vi editor should open and show a commit message stating that a merge occurred. Type `:wq` to save the commit message. Push your changes with `git push` and skip the rest of the steps in this section.
    1. If there are merge conflicts, there will be a terminal message telling you that. Perform a `git status` to get a list of "Both changed" files.
    1. For each file on the "Both changed" list:
        1. Open the file in Android Studio
        1. Search for `<<<<<`. This shows the start of the merge conflict.
        1. Review the differences between your branch and the master branch, and keep the changes that you want to keep. Discard the changes you don't want by deleting the lines between `<<<<<` and `=====` or between `=====` and `>>>>>`. Make sure those three lines (`<<<<<`, `=====`, and `>>>>>`) are also removed.
        1. Once those three lines (`<<<<<`, `=====`, and `>>>>>`) have been removed every place they appear in the file, add the file with `git add <file>`
        1. Repeat these steps for every file on the "Both changed" list.
    1. Once all file conflicts have been resolved, perform a `git status`. See that there are no files in the "Both changed" list.
    1. Perform a `git commit` with no `-m`. This will open a Vi editor showing a commit message stating that a merge occurred. Type `:wq` to save the commit message. 
    1. Push your changes with `git push`
1. Test your merged code.
    1. Build and test the code on the robot. 
    1. If it works as expected, great! Continue to the next step.
    1. If it does not work as expected, stop these steps and ask a mentor for help.
1. Open a Pull Request on GitHub.
    1. In your web browser, navigate to the correct repo, and click on "Pull Requests" at the top of the page.
    1. Click on the green "New Pull Request" button on the right side of the page.
    1. Under "Compare Changes," there are two drop down menus. For the first, select "base: master." For the second, select "compare: <your branch name>"
    1. Click on the green "Create Pull Request" button on the right side of the page.
    1. Give the pull request a name that includes "Issue <issue number from Github>"
    1. In the description of the pull request, leave a comment stating what you've changed. This could be as simple as copying the description from the issue if that is all you did to as descriptive as you would like to be. 
        1. As part of the description, include "Implements issue #<issue number from Github>". When the pull request is merged, it will automatically close the issue.
    1. There is probably a save button that needs to be clicked somewhere in here.
    1. An email will be generated to the mentors asking them to review your pull request. This is to make sure code isn't merged in that shouldn't be.
    1. A mentor might request some changes to your code. For example, a mentor might request you add some comments to your code, or remove some code that is commented out. Make the changes that are requested (or discuss with the mentor why you think they aren't needed), and commit/push the changes like you always do.
    1. Once a mentor approves the pull request, they can merge your feature branch with the master branch. At this point, everyone on your team should perform a `git pull` on their local master branch, including you.
1. Once the pull request is merged, your code is now live on the master branch! You can start working on your next feature!
