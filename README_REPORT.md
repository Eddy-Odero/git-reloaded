# Git Project Documentation

## Setting Up Git
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

## Git commits to commit
# Created hello.sh and initialized repository
git init
git add hello.sh
git commit -m "Initial commit"

# Updated hello.sh and committed
git add hello.sh
git commit -m "Add shebang and use argument for name"

# Two separate commits for comment and default name
git add hello.sh
git commit -m "Add default comment"

git add hello.sh
git commit -m "Add default name and update echo"

## History
# Show full history
git log

# Show one line history
git log --oneline

# Show last 2 entries
git log --oneline -2

# Show commits from last 5 minutes
git log --since="5 minutes ago"

# Show personalized format
git log --pretty=format:"* %h %ad | %s%d [%an]" --date=short

## Check it out
# Restore first snapshot
git checkout <first-commit-hash>
cat hello.sh

# Restore second snapshot
git checkout <second-commit-hash>
cat hello.sh

# Return to latest version
git checkout master

## TAG me
# Tag current version
git tag v1

# Tag previous version
git tag v1-beta v1^

# Navigate between tags
git checkout v1-beta
git checkout v1

# List all tags
git tag

## Changed your mind?
# Revert unstaged changes
git restore hello.sh

# Unstage changes
git restore --staged hello.sh

# Revert committed changes
git revert HEAD --no-edit

# Tag and remove commits
git tag oops
git reset --hard v1

# Show deleted commits
git log --all --oneline

# Clean unreferenced commits
git tag -d oops
git reflog expire --expire=now --all
git gc --prune=now

## Move it
# Move hello.sh to lib/
git mv hello.sh lib/hello.sh
git commit -m "Move hello.sh to lib directory"

# Create and commit Makefile
git add Makefile
git commit -m "Add Makefile"

## Blobs, trees and commits
# Explore .git/ directory
ls .git/

# Find latest object hash
git cat-file -t HEAD
git cat-file -p HEAD

# Dump directory tree
git cat-file -p <tree-hash>

# Dump lib/ directory and hello.sh
git cat-file -p <lib-tree-hash>
git cat-file -p <blob-hash>

## Branching
# Create and switch to greet branch
git checkout -b greet

# Add greeter.sh and commit
git add lib/greeter.sh
git commit -m "Add greeter.sh"

# Update hello.sh and commit
git add lib/hello.sh
git commit -m "Update hello.sh to use greeter"

# Update Makefile and commit
git add Makefile
git commit -m "Update Makefile with comment"

# Switch back to master and compare
git checkout master
git diff master greet -- Makefile
git diff master greet -- lib/hello.sh
git diff master greet -- lib/greeter.sh

# Create README and commit
git add README.md
git commit -m "Add README"

# Draw commit tree
git log --all --oneline --graph

## Conflicts, merging and rebasing
# Merge master into greet
git checkout greet
git merge master

# Switch to master and make changes
git checkout master
git add lib/hello.sh
git commit -m "Update hello.sh with interactive input"

# Merge master into greet (conflict)
git checkout greet
git merge master

# Resolve conflict and commit
git add lib/hello.sh
git commit -m "Resolve merge conflict"

# Rebase greet on top of master
git reset --hard <pre-merge-hash>
git rebase master

# Continue after resolving conflict
git add lib/hello.sh
git rebase --continue

# Merge greet into master
git checkout master
git merge greet

## Fast-forwarding and differences
# Fast-forwarding: happens when there is no diverging history.
# Git simply moves the branch pointer forward without creating a merge commit.

# Merging: creates a new merge commit joining two branches.
# History shows a bubble/fork shape.

# Rebasing: replays commits on top of another branch.
# History stays linear and clean.

## Local and remote repositories
# Clone hello repository
git clone hello cloned_hello

# Show logs
git log --oneline

# Show remote name and info
git remote
git remote show origin

# List all branches
git branch -a

# Fetch changes and show logs
git fetch origin
git log --all --oneline

# Merge remote changes
git merge origin/master

# Add local greet branch tracking remote
git checkout -b greet origin/greet

# Add remote and push branches
git remote add shared ../cloned_hello
git push shared master
git push shared greet

# Single command equivalent to fetch + merge
git pull

## Bare repositories
# What is a bare repository?
# A bare repository has no working directory - just Git internals.
# It is used as a central shared repository that everyone pushes to and pulls from.
# Similar to GitHub or Gitea.

# Create bare repository
git clone --bare hello hello.git

# Add bare repo as remote
git remote add shared ../hello.git

# Commit and push to shared
git add README.md
git commit -m "Update README for shared repository"
git push shared master

# Pull changes in cloned_hello
cd ../cloned_hello
git remote add shared ../hello.git
git pull shared master
