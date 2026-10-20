# My way of working with gdtk solver

I have

1. GDTK (original repo of University of Queensland)
2. My gdtk on my GitHub page (forked from main gdtk to my profile, github.com/UlaakanLN/gdtk)
3. Cloned the forked gdtk to my local computer
4. Created a master and a child branch

So, local child branch is the working branch from now on.

## How to keep updated with the main university code?

* Sync the forked gdtk on your GitHub profile when necessary 
(You can do it inside your GitHub page)

* In your local computer, check your branch and switch to master branch 

```
git branch
git switch master
```

* Pull the updated code from the fork to your local master branch

```
git pull
```

* Merge the master and child TO the child branch (let child know the updates). 

```
git switch child
git merge master
```
 
### Note :

* To check remote branches "git branch -r"

## How to upload changes in the code to your profile?

When you make changes/add folders in your local child branch (in any of your computers)
How can you reach these updates from another computer? How to push this updates in the branch to the GitHub profile?

When you are in the child branch:

```
git add .
git status
```

You will see the UNCOMMITTED added files

```
git commit -m "added new folder"
```

You can write any note you want instead of "added new folder" when you make a commit to the code.

Now you commit the changes you made and you obtain an updated child branch officially
To upload the changes in the code:

```
git push -u origin child
```

Now you have the child branch updated in your GitHub page. When you want to work with this updated version on another computer:

```
git switch child
git branch --set-upstream-to=origin/child child
git pull
```

The first command given above is required if you did not set tracking with the child branch in the fork and the child branch in your local. When you call "git pull"git must know from where it has to download the updates. When you call this command there will be an output similar to the following:

```
branch 'child' set up to track 'origin/child'.
```

To check if you set the upstream properly:


```
git branch -vv
```

You should see an output similar to the following:

```
* child  e0ab4d26 [origin/child: behind 18] gas: Add SSH_mass_factor and r_eq to the database for C2, NC, and CO

  master e0ab4d26 [origin/master: behind 15] gas: Add SSH_mass_factor and r_eq to the database for C2, NC, and CO
```

## How to work on latest version of child branch both in github and in local?
### (Added on 2th of October, 2026)
Before you start updating the code in local, do the following:

```
git switch child
git pull --ff-only origin child
```

After adding new lines of code, to match the local child branch with the github child branch, do the following:

```
git add .
git commit -m "Yaptığım değişikliklerin açıklaması"
git push origin child
```

When you would like to fetch the updates in the original gdtk code and sync your master with this one (before following the steps below, you are expected to do "Sync fork" on your master branch in GitHub repo):

```
git switch master
git pull --ff-only origin master
git switch child
git merge master
git push origin child
```

In some cases, when you try to pull your updated folders from the website to the local, you may encounter missing files or folders in local computer. In this case, the following command may help you to match the folders tracked by git with the ones on the website:
```
git reset --hard origin/child
```

## How to replace the tracked folder on the website completely with the local one?
### (Added on 20th of October, 2026)
Sometimes you may need to delete the folders in the website completely and push the folders in your local (i.e. replace the tracked folder completely with the local one). In this case, use the following commands respectively:
```
git add examples/eilmer/2D/mhd-validation/ -A
git commit -m "Update mhd-validation directory"
git push origin child-branch-adiniz
```




