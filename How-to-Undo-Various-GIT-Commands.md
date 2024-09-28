# Undo GIT merge before GIT push
* If you do a git merge before you do a git push and you want to undo it, you can do the following
  * Reference: [git how to undo merge before push](https://www.google.com/search?q=git+how+to+undo+merge+before+push&sca_esv=8a06bdaa2719f1fe&sca_upv=1&rlz=1C5MACD_enUS1059US1061&sxsrf=ADLYWIKbHKcXjh-nkFP0_vBipKPSwSZ_SA%3A1727539466191&ei=Cin4ZoucC_3PkPIPzee-oQY&ved=0ahUKEwiLyd6BguaIAxX9J0QIHc2zL2QQ4dUDCA8&uact=5&oq=git+how+to+undo+merge+before+push&gs_lp=Egxnd3Mtd2l6LXNlcnAiIWdpdCBob3cgdG8gdW5kbyBtZXJnZSBiZWZvcmUgcHVzaDIFEAAYgAQyCxAAGIAEGIYDGIoFMgsQABiABBiGAxiKBTIIEAAYgAQYogRIxjBQtwxY9R5wAXgBkAEAmAFuoAGhBqoBAzkuMbgBA8gBAPgBAZgCC6ACzAbCAgoQABiwAxjWBBhHwgIGEAAYFhgemAMAiAYBkAYIkgcEMTAuMaAH9UE&sclient=gws-wiz-serp)
  * This is the simplest way if you haven't made any new commits after the merge.
    * git merge --abort
  * If you've made commits after the merge, you can use git reset to go back to the state before the merge.
    * git reset --hard HEAD~1
      * HEAD~1 refers to the commit before the most recent one (which is the merge commit in this case).
      * --hard flag discards any uncommitted changes. If you want to keep your uncommitted changes, use --merge or --soft instead.
      * Important:
        * Be cautious with git reset --hard as it completely rewrites history.
        * If you have already pushed the merge, you'll need to use git revert to undo the merge.


# How to Compare a Local Git Branch with its Remote Branch 
* Reference: [How to Compare a Local Git Branch with its Remote Branch](https://www.geeksforgeeks.org/how-to-compare-a-local-git-branch-with-its-remote-branch/)

# Get out of Detached Head State
* Reference: [Recovering from the GIT Detached HEAD state](https://circleci.com/blog/git-detached-head-state/#:~:text=It%20just%20means%20you%20are,result%2C%20your%20HEAD%20is%20detached.)
* In Git, the detached HEAD state occurs when the HEAD does not point to a branch, but instead points to a specific commit or the remote repository.
* If you find yourself a detached HEAD state and realize it right away, you can quickly recover by checking out the previous branch.
* 