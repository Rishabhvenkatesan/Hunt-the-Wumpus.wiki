# Definitions

**repository/repo** - a collection of files, usually encapsulated within a single root directory

**local** - happening on your computer

**remote** - a git server (denoted by a given name & URL - 'origin' is the default name)

**branch** - a sequential set of commits (default is 'master'); can diverge from other branches at some commit its history

**clone** - initialize a local repository by pulling changes from a remote git repository

**changelist** - the current set of file adds, deletes, and modifies in a local git repository

**unstaged changes** - changes which haven't been added to the changelist

**staged changes** - changes which have been added to the changelist

**stage** - the act of moving a file into the changelist

**commit** *(verb)* - package files in the changelist into a single, indivisible 'commit'

**commit** *(noun)* - a packaged set of file changes - which now acts as a unit of change instead of individual changes to files

**push** - pushing local commits to the remote git repository

**history** - the full set of commits which compose the current state of git repository files

**head** - most recent commit in a git repository

**diff** - visualization of the differences between an old and newer versions of a file

**merge** - pulling commits from the server and updating your local repository with them

**merge conflict** - when file changes in a commit from the server contradict file changes in local commits

**resolve** - resolve merge conflicts by manually specifying which changes are correct


# Command line commands

```
// Initialize a local directory with a remote git repository
git clone

// Integrate new changes
git pull
git merge

// Change branches
git checkout
git branch

// Push changes workflow
git add
git commit
git push
```

# Common workflows
```
// Clone a repository
git clone

// Pull new commits from remote (ensure no pending changes in changelist)
git pull

// Add, commit, & push files. (The 'pull' is because our local repo needs to be up-to-date before we can push changes.)
git add .
git commit -m "Whatever message I want to tell the good people of the Git what these changes do."
git pull
git push

// Revert all local unstaged/staged changes
git reset --hard

// Create new local branch
git branch my_new_branch_name_here

// Create new local branch and checkout
(Ensure you're in the correct branch you'd like to branch from)
git checkout -b my_new_branch_name_here

// Switching branches
(Commit/revert all local changes in branch)
git checkout my_already_existent_branch_name

// Push local branch to remote for the first time
git push -u origin my_already_existent_branch_name

// Update branch which changes to its parent (let's assume master)
(Commit/revert all local changes in branch)
git checkout master
git pull
(May need to resolve merge conflicts if pending commits to master)
git checkout my_already_existent_branch_name
git merge master
(May need to resolve merge conflicts if pending commits to my_already_existent_branch_name)
```