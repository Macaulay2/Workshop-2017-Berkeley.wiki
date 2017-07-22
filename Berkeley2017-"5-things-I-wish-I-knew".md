# 5 Things I wish I knew...

### Adam Boocher

1.  If you want git to use emacs instead of vi then in a terminal shell type:

            config --global core.editor emacs

2.  Typing * often behaves how you want, e.g.  

            rm *.aux

3.  Typing Ctrl-L will clear the screen in terminal to clean up the display.


### Justin Chen

1. One instance that `apply` should not be used: if you want to prematurely stop evaluation, `return` may not behave as expected inside an `apply` (the `return` statement is caught by the function that is being applied, but not by any function which the `apply` statement lives inside). E.g.

       i1 : hasAMultipleOf5 := L -> ( apply(L, i -> if i % 5 == 0 then return true); false );

       i2 : hasAMultipleOf5 {1,2,3,4,5}

       o2 = false

   The workaround is to use a `for` loop (which also has `break`, `continue`, etc.)

2. In Emacs/Aquamacs, if certain "random" parts of code are colored red, the reason is that the start comment characters are `--` and `{*`, and (due to design choices) the syntax highlighter also interprets `{-` and `-*` as starting a comment (although functionally they do not!). A solution is to use spaces, e.g. `{-1, 0}` could become `{ -1, 0}`.

3. One can use the global variable `debugLevel` (which has default value `0`) inside a function to give more information in case of an error. However, entering debug mode due to an error (which changes the input prompt from `i*` to `ii*`) does not automatically increase `debugLevel`.

### Alexandra Seceleanu

Workflow for git (as explained by Branden)

The following steps outline how one could work on your personal branch while at the same time using `git` to track your changes. Tracking changes with multiple commits allows us to easily go revert our work back in time in case you introduce an unwanted feature. 
1. turn on machine
2. check what branch you’re on using `git branch`
3. to change branch (if you need to) use `git checkout <your branch>`
4. `git pull`
5. do programming work and save your file
6. `git commit -am “message”` (This assumes you want to stage and commit everything in your branch that is being tracked) Alternative, a two step process of `git add filename` then `git commit -m "message"`
7. can repeat steps 5. & 6. as desired 

Now that you have made, saved, and committed all of your desired edits, you will need to distribute your changes to the main project branch. The following steps assume you are currently on your personal branch. 

8. `git pull` (this is an extra precaution just to make sure your local branch is up to date with the remote branch)
9. `git push` (better to always specify the references `git push origin branchname`)
10. `git checkout <project branch>` (You are moving over to the project branch in order to pull all the updates from the server. We want to make sure everything is up to date before merging)
11. `git pull` (updates the project branch)
12. `git checkout <your branch>` (Now we move over our personal branch so we can move the latest version of your project branch into your personal branch.)
13. `git merge <project branch>` (Now your personal branch is the latest and greatest)

If you followed the above steps, then you may or may not have created conflicts. That is ok, just resolve them the way we learned in the GitHub crash course. Further, you should run through your program one more time. You have just merged someone else's changes from the project branch to yours, so you should check to see if their code breaks your code. If all is working as desired, commit/push any changes following steps 3 to 6, and then do the following.

15. `git checkout <project branch>` (moving over to the project branch in order to merge your stuff into it)
16. `git merge <your branch>` (merges your changes over on your local machine)
17. `git push` (pushes your local changes to the GitHub servers so that your teammates can view the changes)
15. go back to  number 3 at the beginning (you will need to change back to your branch) 
