### Rule of Thumb

* Commits should be atomic. In other words, it should be a completed unit of work that is functional (No half commits)
* Every commit should be described in a clear concise way with its related issue number e.g.
`Added new functionality to SomeCode() #23, #26`
* Branches should be representative of features. In most cases, these are the user-stories.

**Do NOT attempt to resolve merge conflicts by merging master into your own local branch. This will create unclear git history as well as create potential conflicts later down the line.**


### Merging
Merging should strictly be done only through Github. 

### Resolving Conflicts
Do not attempt to resolve conflicts strictly by merging a branch into another. 
Resolving conflicts should be done manually using  a kDiff or DiffMerge. Attempt to resolve conflicts using these tools manually. 
Manual resolutions of merge conflicts consist of comparing the current version with the version of the file containing the proposed changes. 
Using GitKraken it is possible to see the differences between these two versions and simply select either:
1. The individual lines that should be changed OR
2.Select the entire file version that you would want, and commit it. 

An image example is provided below:
![conflict](https://user-images.githubusercontent.com/25334458/76580395-2d904600-64a6-11ea-9cd6-5a93cab9d509.png)

If further help is required using the tool, use: https://blog.axosoft.com/merge-conflict-tool/
### Commit creation
Commits should be made when progress has been made on a feature and/or some type of correction. Avoid Micro-commits

### Tools
The git tools being used are primarily GitKraken and GitExtensions (one...single...person)
The merge-tools used are KDiff and Diffmerge

# Rebase Steps onto master for local development
![rEBASE_gIT](https://user-images.githubusercontent.com/25334458/76477215-f99c1e80-63da-11ea-9dad-e8cb2772bf8f.jpeg)
The idea of rebasing is displayed above. This can be done on Gitkraken or any other git history tool. 
Make sure that before beginning all of this, you simply do a "git fetch all" in order to make sure your local branches are up to date. 

Next, make sure you are on the branch that will have its base switched. Simply then right click  the commit on the branch that you are aiming to rebase onto [origin master] and select rebase. If there are no conflicts, this will succeed, if not refer to the resolving conflicts section.


