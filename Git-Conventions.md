### Merging
Merging should strictly be done only through Github. 

### Resolving Conflicts
Do not attempt to resolve conflicts strictly by merging a branch into another. 

### Commit creation
Commits should be made when progress has been made on a feature and/or some type of correction. Avoid Micro-commits

### Tools
The git tools being used are primarily GitKraken and GitExtensions (one...single...person)
The merge-tools used are KDiff and Diffmerge

# Rebase Steps onto master for local development
![rEBASE_gIT](https://user-images.githubusercontent.com/25334458/76477215-f99c1e80-63da-11ea-9dad-e8cb2772bf8f.jpeg)
The idea of rebasing is displayed above. This can be done on Gitkraken or any other git history tool. 
Make sure that before beginning all of this, you simply do a "git fetch all" in order to make sure your local branches are up to date. 

Next, make sure you are on the branch that will have its base switched. Simply then right click  the commit on the branch that you are aiming to rebase onto and select rebase. If there are no conflicts, this will succeed, if not refer to the resolving conflicts section.

### Don't Do's
Do NOT attempt to resolve merge conflicts by merging master into your own local branch. This will create unclear git history as well as create potential conflicts later down the line. 