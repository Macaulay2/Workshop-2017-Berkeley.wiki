### 5 Things I wish I knew...

####Adam Boocher

1.  If you want git to use emacs instead of vi then in a terminal shell type:

            config --global core.editor emacs

####Alexandra Seceleanu

 Workflow for git (as explained by Branden)


1. turn on machine
2. check what branch you’re on using ‘git branch’ 
3. to change branch (if you need to) use 'git checkout <your branch>’
4. `git pull`
5. do programming work and save your file
6. `git commit -am “message”` (This assumes you want to stage and commit everything in your branch that is being tracked) Alternative, a two step process of `git add filename` then `git commit -m "message"`
7. can repeat steps 5. & 6. as desired 
8. `git pull` (this is an extra precaution)
9. `git push` (better to always specify the references `git push origin branchname`)
10. `git checkout "project branch"`
11. `git pull`
12. `git checkout "your branch"`
13. `git merge "project branch"`
14. fix any conflicts and commit/push any changes following steps 3. to 6.
15. `git checkout "project branch"`
16. `git merge "your branch"`
17. `git push`
15. go back to  number 3 (you will need to change back to your branch) 
