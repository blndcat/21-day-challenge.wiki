This kata is to practise syncing up a forked repo.  Source material: http://stackoverflow.com/questions/7244321/how-to-update-github-forked-repository

* I do a pre-step of deleting the remote upstream (if it exists)

Then 

* I recreate it
* I fetch upstream
* Switch to my own master
* Issue the rebase command

## Steps in detail

Remove remote if exists

`git remote rm upstream`

Recreating the remote upstream

`git remote add upstream git remote add upstream https://github.com/RubySteps/21-day-challenge.git`

Fetch upstream

`git fetch upstream`

Switch to my own master branch

`git checkout master`

or since I have some aliases set up I use

`go master`

Issue the rebase command

`git rebase upstream/master`

## Explanation of what git rebase upstream/master does:

