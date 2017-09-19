A lot of people have been slowed or stopped by Git and mulling through the entire documentation is fairly time consuming. Hopefully, this shorter guide tailored towards our project should help some people.

# Getting the Project from Github:

`git clone https://github.com/qcha0s/lostbox.git`

The clone command copies a repository to a new location. In this case it creates a new folder where you're currently at called "lostbox" and copies the contents of the online repository to the new folder. If you don't like that folder name for some reason you can use this:

`git clone https://github.com/qcha0s/lostbox.git <your new folder name>`

# Creating a Branch:

There are several options when it comes to creating branches. The easiest is to just create a local branch. It'll make your life easier however, to create a local branch that tracks a branch on GitHub.

## Step -1: Checking Out a Branch

Unless you want to create a branch from the default (Prototype) branch, you probably don't want to call the `git branch` command on a freshly cloned repository. Instead you should probably switch to the branch of your team. (Networking, UI, Sound, etc.) To do this, type:

`git checkout <your team branch name>`

`git checkout` does a lot of things. In this case it basically switches from your current branch to `<your team branch name>`.

## Just a Local Branch:

`git branch <your branch name>`

Creates a branch with the same name as `<your branch name>`. The new branch starts at the commit you are currently at. If the branch already exists, git will yell at you.

## A Branch That Tracks Another Branch on GitHub:

`git branch --track <local branch name> origin/<GitHub branch name>`

This is really useful for keeping a local copy of a branch on GitHub. Tracking a GitHub branch will let you know if your branch is ahead or behind the GitHub version. I recommend keeping a branch like this so you can test integrating your changes into the team branch locally without messing up either branch.

## A Convenient Command:

`git checkout <name of github branch>`

This command will create a local branch named `<name of github branch>` locally which tracks `<name of github branch>` on github and switch to that branch. Basically several commands in one.

# Committing Changes Locally:

## Staging a File:

`git add <path of file>`

This command stages the file. Think of this is preparing the file to be committed. Wildcards like `*` or the current directory path `.` are convenient for adding many changed files. you can also use the `-A` to add all changes.

## Committing Changes:

`git commit -m "<your commit message>"`

This command commits a file to your current branch with a message explaining what you've done for this commit. You should be descriptive with your commit messages and generally avoid vague messages like "changed some files" or "made some changes"

# Interacting With Remote (GitHub):

Heads up: GitHub uses "origin" as the name the remote repository. This is why you'll see a lot of "origin" in the next part

## Getting Changes From Remote (GitHub):

`git pull origin <GitHub branch name>`

Gets the changes from `<GitHub branch name>` and applies them to your current local branch.

If your current branch is already tracking the branch you want to pull from you can just run `git pull` to apply the changes from remote.

## Applying Your Local Changes to Remote (GitHub):

`git push origin HEAD:<name of remote branch>`

Applies your local changes to the HEAD (latest commit) of the remote branch named `<name of remote branch>`. 

If your current branch is already tracking the branch you want to pull from and has the same name as the remote branch, you can just run `git push` to push your changes to remote.

# Other Things to Keep in Mind:

## Merging:

You probably want to work in a local branch that isn't your team's main branch and only apply your changes to the team branch when your part is ready. To do this, first switch to the team branch `git checkout <name of team branch>` then run `git merge <name of your branch>`. Now your changes are in the team branch locally and you're ready to push them to GitHub.

## Stashing:

Sometimes your changes may not be ready for a commit, but you need apply changes from another branch. You can call `git stash` to temporarily save your changes and revert your project to your last commit. Calling `git stash apply` will reapply your stashed changes.

## Getting Repository Info:

### Current Branch Btatus:

`git status`

Gives you a lot of useful information about what files have changed since last commit. If the current branch is tracking a remote branch it'll also show how your branch is doing relative to the remote branch.

### Overview of All Local Branches:

`git branch -vv`

Lists all local branches, which commit they're on and whether they're tracking a remote branch. Very useful if you want to check if your branch is tracking a remote branch.

# Example Workflow With Git:

Assume I'm working on the Mechanics team:

```bash
# this is a comment
git clone https://github.com/qcha0s/lostbox.git
git checkout Mechanics
# you only have to do the above once. You'll probably want to create a new branch for each new feature though.
git branch newFeature
# make some changes to the project, added files, deleted files, etc
git add -A
git commit -m "Implemented newFeature. Players can now use newFeature."
git checkout Mechanics
# pull to make sure your branch is up to date with remote first
git pull 
git merge newFeature
# before pushing, make sure your project and feature works after merging your changes to the team branch
git push
```

