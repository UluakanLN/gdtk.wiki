My way of working with gdtk solver

There are
1) GDTK (original repo of University of Queensland)
2) My gdtk on my GitHub page (forked from main gdtk to my profile, github.com/UlaakanLN/gdtk)
3) Cloned the forked gdtk to my local computer
4) Created a master and a child branch
Child branch is the working branch from now on

-How to keep updated with the main university code?
Sync the forked gdtk on your github profile when necessary 
(You can do it inside your GitHub page)
In your local computer, switch to master branch (check your branch using "git branch")
Call "git pull" so from fork to local master
Then merge the master and child TO the child branch (let child know the updates)
To do that, switch to child branch ("git switch child") and call "git merge master" 

Note : To check local branch "git branch"
       To check remote branches "git branch -r"
       To check status "git status"

When you make changes/add folders in your local child branch (in any of your computers)
How to reach these updates from another computer? How to push this updates in the branch to the GitHub profile?

When you are in the child branch:
Call "git add ."
Then "git status"
You will see the UNCOMMITTED added files
Then type "git commit -m "added new folder"
You can write any note you want instead of "added new folder".
Now you commit the changes you made and you obtain an updated child branch officially
Then type "git push -u origin child" 
Now you have to have the child branch updated in your GitHub page.

When you want to work with this updated version on another computer:
git switch child
git pull
