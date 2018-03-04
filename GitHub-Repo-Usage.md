Cloning
----
Using ssh keys:
`git clone git@github.com:convell/ParkR.git`

Sign in on every pull/push/clone:
`git clone https://github.com:convell/ParkR.git`

Check your remote settings to see if you are using ssh or https url:
`git remote -v`

Set your git remote to the other option (ssh/https):
`git remote add-url origin https://github.com:convell/ParkR.git OR git@github.com:convell/ParkR.git`

Workflow Commands
----
Update LOCAL repo with recent changes (but dont pull them down to workspace):
`git fetch origin`

Note: This is useful when working with branches being added or deleted on remote but hasn't reflected on your local remote. If a branch exists on github but it wont let you checkout on local, try running this command

Pull ALL changes from REMOTE MASTER to LOCAL:
`git pull origin`

Pull a specific branches changes to you current LOCAL branch: 
`git pull origin $branchName`

Check files that have been changed, and then stage them fpr commit:
```
git status
git add $fileModifiedFromStatus
```

Add all files changed to staging (careful not to drag in unwanted files):
`git add .`

Commit files with a message from terminal:
`git commit -m "ready to push to branch`

Push LOCAL commits on your branch to your REMOTE branch
`git push origin $remoteBranchName`

Branches
----
Creating a new LOCAL Branch:
`git checkout -b $branchName`

Pushing the new LOCAL branch to REMOTE (github):
`git push origin $branchName`

Moving to an already existing LOCAL branch:
`git checkout $branchName`

Link a LOCAL branch to a REMOTE branch:
`git checkout $localBranchName $remoteBranchName`

Delete a LOCAL branch (note you cant have that branch currently checked out): 
`git branch -D $branchName`

Delete a REMOTE branch
`git push origin :$branchName`

Rewrite a REMOTE branch with another REMOTE branch:
`git push -f origin $branchWithDesiredChanges:$branchToRewrite`

Big Picture
----

![](https://camo.githubusercontent.com/6d599db858665e9813a8103f356678c8c5e4e3e4/687474703a2f2f6934332e74696e797069632e636f6d2f32726d773769782e706e67)