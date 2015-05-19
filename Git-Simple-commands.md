Git simple commands:-

1.	To see where git is installed- which git
2.	To see version of git- git --version
3.	For git configuration at user level use, git config --global “set the configurations”
4.	To view the configurations-  git config --list
5.	To view the git configuration file-  cat .gitconfig
6.	Git help command- git help or git help <concet> 
                                   E.x:- git help log
7.	For initializing git in our project- git init (Will create folder .git at the top of our project folder. To view content of the folder use ‘ls –la .git’ command)
8.	To add the project- git add .
9.	To commit project with the command- git commit –m “message”. 
To directly commit without adding to staging directory – git commit - - am “message”.(To be used only for modification of files not for new or deleting files.)
10.	To view the commit log- git log
Option with log command- git log –n <number> (To limit the no. of commits)
                                                  git log - -since=”date” (To see logs since given date)
                                                 git log - -until=”date”  (To see logs until given date)
                                                  git log - - author=”name”
                                                 git log - - grep=”regular expression”
                                               
11.	To know the difference between working directory, staging index and repository- git status
12.	To know difference between working directory and repository- git diff (use file name if want to see changes in specific file.)(Also one can use git diff - - color-words ‘File Name’)
13.	To know the difference between repository and staging directory- git diff –staged
14.	To delete the file from repository- git rm “file name”.
15.	To move/Rename file- git mv “file1” “file2”.
16.	For Undoing the changes- git checkout - -‘file name’ (- - symbol will be used when we want to remain on the same branch) 
17.	To unstage a file back to working directory- git reset Head ‘file name’.
18.	For amending previous commits- git commit - - amend –m “Commit message”.
19.	For retrieving older version of commit- git checkout  “SHA value” - - “File name”. After retrieving  perform the normal commit.
20.	For reverting changes we can also use- git revert “SHA value”.(This directly reverts the changes without adding to staging directory. We can edit the commit message using notepad).
21.	To remove untracked files: git clean –n/-f (-n for test run. –f for actual/force run)
22.	To view a change made in one commit- git  show “SHA value”.
23.	To compare present repository with previous commits- git diff “SHA value” “file name”.(File name can be passed to perform comparison specific to that file)
24.	To compare two different  commits- git diff “SHA value1”..”SHA value2” “file name”.(File name can be passed to perform comparison specific to that file)
25.	To know the current branch to which head pointer is pointing to- git branch.
26.	To create new branch – git branch “Branch name”.
27.	To switch to new branch- git checkout “Branch name”.
28.	To create and switch to new branch in same command- git checkout –b “Branch name”.
29.	To compare two branches with respect to changes they contain- git branch - -merged. (It will show a list of branches whose changes/commits are their in current branch).
30.	To compare we can also use- git diff ‘branch1’..’branch2’
31.	To rename branches- git branch –m “old name” “new name”.
32.	To delete a branch: git branch –d “branch name”.(Current branch can’t be deleted. The branch that is going to deleted needs to fully merged with the current branch. Otherwise we need to use- git branch –D ‘Branchname’).
33.	To merge branches: git merge “Branch name” (Here ‘Branch name’ gets merged with the current branch)
Some of the options with the merge are- git merge - -no-ff “branch name” (Here no-ff option specifies not to use fast forward commit)
                                                                            git merge - -ff-only “branch name” (Here only-ff option specifies to use fast forward merge only if it is possible)
34.	Conflicts arises while merging when we have two changes to the same line or set of lines in two different commits.
We can see the conflicts by opening the file when git in the middle stage of merging. Git will show us the two changes to the same line or set of lines in two different commits using different symbols.
35.	Conflicts can be resolved by- aborting the merging process, resolving conflicts manually, using merging tools.
To abort merge- git merge - -abort.
To graphical view of merging with the logs-  git log - -graph - -oneline - -all - -decorate
To use merge tool- git mergetool tool=”tool name”



