Git Functions

git stash push -m [message]
git stash push --untracked
git stash push --keep-index
git stash pop --index [n]
git stash apply --index [n]
git stash drop --index [n]
git stash list

Each function is accessible in the Stash modal from the navigation bar.
A user can stage their files from the file panel and choose a push option with or without a message to create a stash.
The functions requiring an index can be accessed by the 3-dot menu.

Function Descriptions:

refreshStashHistory(): gathers the stashes from /.git/logs/refs/stash and stores them in an array to be displayed when the stash modal is generated

showStash(index): gathers the diff of files from the stash and the commit it was stored at and displays it similar to the command line.

addAndStash(options): stages files in the index tree and stashes the working directory with the given message from commit-message-input panel. Options are passed as a parameter depending on which button is pressed

popStash(index): pops the stash at the given index and tries to merge into the working directory. Fails if merge conflicts exist but will still apply the stash safely. Index is passed as a parameter depending on which stash is selected when the button is pushed.

applyStash(index): similar to popStash but does not remove the stash from the list

dropStash(index): removes the stash at the given index and updates the index tree

branchStash(index): create and checkout a local branch from the commit that the stash was stored at and pop the stash onto the branch. By default, the user can use the branch modal to create a branch from the most recent stash.

Additional Info:

The nodes on the graph will be colored orange to designate it is a stash and not a commit. 

NodeGit API requires a message for stashes therefore they will be named "On branch: commit-head commit-message" by default when no message is given

Known Issues:

NodeGit seems to recognize a merge conflict for any kind of change to the working directory. Therefore, if you are applying a stash to a clean working directory, it may still say there are conflicts from new, untracked files. However, if the merge is safe, the files without conflicts will still be applied to the working directory.

NodeGit will crash if two of the same commit nodes are added to the graph tree. This can happen if you apply a stash and restash it without any changes made.


Resources
https://git-scm.com/docs/git-stash
https://www.nodegit.org/api/repository/
https://www.nodegit.org/api/stash/
https://www.nodegit.org/api/commit/
https://www.nodegit.org/api/diff/
https://www.nodegit.org/api/stash_apply_options/