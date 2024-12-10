## BEGINNING STEPS:
* First go to https.github.com.
* Click '+'
* Create new account with username and password.
* Now click '+'
* Select *new organization*. 
* Choose create a free organization.
* Under **PEOPLE** tab we can invite members.
* Once the people added we have to give the permissions(roles) to them.
* Then under **TEAM** tab we can create *new team*.
* Under **REPOSITORIES** tab we can create *new repository*.
* Now *add repository* to the Team.
* Install Visual Studio Editor.
* In VS Editor select *Terminal*
* Create new folder for saving the files created from VS Editor.
* Now open the same folder in VS Editor.
* Now we can `add` `modify` `delete` the file. 

Usage of **GIT COMMANDS**
1. git clone:
   * Type git clone and give origin link from repository -> Now we connected the GIT repository with VS Editor.
2. cd- change directory:
   * It is used to go back to select the folder.
3. git status:
   * Create new file in VS Editor-> type *git status* to know the status of the file (untracked, added, deleted)
4. git add:
   * Now the created new file is in untracked status-> type *git add* 
5. git commit:
   * Type *commit and give the commit message (-m new file created)*. It is used to commit(save) the file which is in staging(waiting) Area. 
6. git push:
   * Type *git push origin main*. It is used to push the changes towards git. Now we get the file in Git.
similarly if we **modify** something in that file we use the same process `add->commit->push`.
7. git init:
    * It is used to get the .git file in the Library for new repositories.
8. git remote add origin:
    * It used to add a remote repository to your local Git repository.
9. git branch -a:
    * It is used to know the name of the branches  (main, master, or other created branches) available to push or pull.
10. git branch -M main: 
    * It is used to change the branch from to another.
11. git checkout  `branch name` :
    * It is used to enter the wanted branch. Branch name = wanted branch. 
`Similarly we can use these commands to pull the changes from git to Vs editor.`
12. git diff 'branch name' : 
    * It gives the difference between the 'branch name' with 'main' branch(where we are now in)
13. git merge 'branch name' : 
    * To merge the 'branch name' with main branch.
14. pull request
    * If we don't have access for main repository. 
In that time we rise the `pull request` (notification) to BOSS(who has access for main) to add the changes to main branch.
    * Select *pull request* tab 
    * It is done at github page-> new pull request-> select the branch which you want to merge with main-> click *create pull request*-> create pull request. Then he will merge the branch with main.
15. git branch 'branch name' : 
    * Is used to create new branches for main branch.
16. merge conflict:
    * If we have two branches under main branch. (eg: In main city:none, In branch1 city:bangalore, In branch2 city:chennai)
Now we are going to merge two branches with main. what will the main take bangalore or chennai. This is called **conflict**.
now rise pull request from branch1 to main. now there is no conflict. So it changed to bangalore.
Now rise the pull request from branch2 to main. Now the git get confused. Click `Resolve conflicts`.
set what e want.-> mark as resolved-> commit merge. Then BOSS will merge the branch with main.
17. git pull origin main: 
   * This is used to pull the changes from branch1 to branch2 . 
18. git rebase:
   * The git rebase command changes the base of a branch in Git, making it appear as if the branch was created from a different commit. This is done by creating new commits and applying them to the specified base. 
19. git stash:
   * Use git stash when you want to record the current state of the working directory and the index, but want to go back to a clean working directory.
20. git stash pop:
   * The git stash pop command lets a developer move their most recently shelved changes into their working directory, and also delete that popped stash upon command completion.




 

