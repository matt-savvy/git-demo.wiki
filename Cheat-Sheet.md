## Config

### git config core.editor

#### Want to use your preferred editor instead of the default?

You want to use VS Code so you don't get trapped inside vim
- `git config --global core.editor "code wait"`

See more here [https://git-scm.com/book/en/v2/Appendix-C%3A-Git-Commands-Setup-and-Config#ch_core_editor]( https://git-scm.com/book/en/v2/Appendix-C%3A-Git-Commands-Setup-and-Config#ch_core_editor)

You can also set your preferred `difftool` and `mergetool`.

### config commit.verbose

#### See a diff in the commit message

You are about to write your commit message but you want to see exactly what
you just did while you figure out what to write.
- `git config --global commit.verbose true` to update your global config
    - `commit.verbose` will show you the diff in the editor while you write your
commit message

## Pre-reqs

Some basics to get you through the day to day.

### TLDR
If you take away one thing, it's that you should read [Pro Git](https://git-scm.com/book/en/v2), available free online. You'll learn so much.

### git show

#### See changes made in one commit

You want to see the changes that one commit made.
- `git show` to see the diff for the current `HEAD`
- `git show <commit>` to see what a specific commit did

### add --patch

#### Stage hunks at a time

You made several changes in the code that you want to commit, but they shouldn't be all in
the same commit.
- `git add -p` to stage hunks that will go into the same commit
    - use `y` to stage a hunk
    - use `s` to split a hunk and be asked about each piece
    - use `q` to be done
    - use `?` to learn the other options
- now you will have some changes in your working tree and some changes staged
- `git commit` to commit your changes
- repeat

This is a command line way to do what might be a common flow in your IDE.

### commit --amend

#### Add more to latest commit

You just made your commit and then realize you left in a log
statement, made a typo, or just otherwise missed something that should go in
this commit.
- make your changes in the code as normal
- stage these changes as normal
- `git commit --amend`, update your commit message if desired

`git commit --amend -m "Message"` to amend using the specified message

`git commit --amend --no-edit` to skip the screen and just use the existing message.

### rebase --interactive / rebase -i

#### Drop a commit or commits from a branch

You have a branch. You want to remove a commit or commits from the history between now and
`master`.

- `git checkout feature-branch` to checkout your feature branch
- `git rebase -i master` to enter interactive rebase, targeting `master`.
- Change `pick` to `drop` or delete the lines for any commits you want to drop. For example:
```
pick ded9770 Rename number to num
drop d1a5080 Add new functions and rename values and convert to arrays
pick cb4e550 Add new game mode to dict
pick 9451c94 Update rules
```
- Save and quit editor (same as making a commit)
- Rebase will run, prompting you to resolve any merge conflicts if needed
    - Resolve merge conflicts, then using `git rebase --continue` to continue
- It will be as if `feature-branch` never contained the dropped commit.

#### Try this yourself with the `rebase-drop` branch!

- `git checkout rebase-drop`
- `git log --oneline master..` to see all commits on this branch that aren't part of `master`
- We are told that there is a bug in the commit with message: "Update game, add getFirstLetter"
- `git rebase -i master` to enter interactive rebase
- delete the line with the commit we want to remove
- Save and quit editor (same as making a commit)
- Rebase will run
- `git log --oneline master..` to see all commits on this branch that aren't part of `master`,
notice that our offending commit does not exist here at all.
- `git log --oneline --graph rebase-drop origin/rebase-drop` to compare your branch with the
remote branch. Notice `origin/rebase-drop` share a common history right up until the commit
that we dropped, then each has their own path.
- This is normally where you would `git push --force` to make the remote branch match your
local branch.

Messed something up or otherwise just want to get back to where you were before the rebase?
- `git reflog` to show the logs of your refs
    - this shows all the refs that `HEAD` has referred to in reverse chronological order
- find point you want to get back to
    - in this case, the first commit below `HEAD@{n}: rebase (start): checkout master`
- copy that commit hash
- `git reset --hard <commit hash>` to make your branch point to this commit, dropping all changes
    - It'll be as if you never rebased in the first place

### reset

#### Make branch point to a specific commit, putting all changes in your working tree.

You have one or more commits. You want reset `HEAD` to a specific point (e.g. `master`) but keep your changes.
- `git reset master` to reset your `HEAD` and put all changes in your working tree.
    - It's as if you just cut this branch from `master`, wrote all this code in one go and haven't made any
commits yet.

### reset --hard

#### Make branch point to a specific commit, dropping all changes. As if you never made those changes.

You want to set your branch to a specific point and don't want to keep any of the changes you've made.
- `git reset --hard <commit>` to reset your `HEAD` to this commit and drop your changes, as if you never made
the changes or commits after that point.

Useful also for
- getting local branch back in sync with a remote branch that's been force pushed
    - `git reset --hard origin/branch-name`
- getting your branch to where it was before you messed up a merge or rebase
    - `git reset --hard <commit>`
- undoing and discarding the last commit. Useful when you accidentally make a quick change on the wrong branch.
    - `git reset --hard HEAD~` as if you never made that commit

# Workflows

Putting the building blocks together to clean up your history.

## Reset workflow

### For when you made a bunch of commits that you want to redo.

You have one or more commits. You want to keep the final result of the code but restructure the commits.

- pick the point you want to reset back to. Might be only a few commits back or it might be `master`.
    - let's say you are working on a feature branch that was branched off `master` and now you want to clean up
everything you did on this branch
- `git reset master` to reset `HEAD` to `master` and put all your changes in the working tree.
    - It's as if you just wrote all that code and haven't made any commits yet.
- Use `git add -p` and `git add <file>` to stage just the changes for one commit.
- `git commit` to make your commit with a good commit message.
- Repeat last two steps to build a nice, clean history.

Messed something up or otherwise just want to get back to where you were before the reset?
- `git reflog` to show the logs of your refs
    - this shows all the refs that `HEAD` has referred to in reverse chronological order
- find point you want to get back to
    - in this case, the first commit below `HEAD@{n}: reset: moving to master`
- copy that commit hash
- `git reset --hard <commit hash>` to make your branch point to this commit, dropping all changes
    - It'll be as if you never reset in the first place

#### Try this yourself with the `reset-flow` branch!
- `git checkout reset-flow`
- `git diff master` to see what this branch adds:
    - we add a "sometimes Y" rule to `isVowel`
    - we change the rules of the game to require the last letter to also be a vowel
    - we add a comment around `process.argv`
- `git log` to see the history. notice all three changes happen in one commit
- follow the steps above to reset this to `master` and creating one commit for each change above


#### This flow is good for
- simplifying your history if there are some dead ends that you went down during development
- re-organizing one or more commits into a more understandable history. especially those `wip` commits!

#### This flow isn't good for
- cleaning up messy refactors

Ideally a refactor will be done methodically and deliberately, committing at
each step of the way. Mostly the intermediate steps will get lost in this flow,
making it harder to read and review. Reset workflow is no replacement for
making your changes in a intentional way in the first place.

- cleaning up code with unrelated changes happening on the same lines
If one change should be part of one commit and another change on the same line
should be another commit, there's not a lot of easy ways to deal with this. The
best way I know is still bad:
    - On a line you want to stage, revert the unrelated changes by hand.
    - Use `git add -p` and `git add <file>` to stage the changes you want for this commit.
    - `git commit` to commit your changes.
    - Use your editor's undo to undo the revert you did by hand.
    - Repeat above steps.

## rebase -i, edit workflow

### For when you want to break up and re-do some commits inside your history.

You have a branch with one or more commits that you want to re-do followed by commits that you want to keep.

- pick the point directly before the earliest commit you want to break up. If
  you're lazy, just use the branch you cut your branch from (e.g. `master`)
- `git rebase -i master` to enter interactive rebase
- Change `pick` to `edit` for any commits you want to break up. For example:
```
pick ded9770 Rename number to num
edit d1a5080 Add new functions and rename values and convert to arrays
pick cb4e550 Add new game mode to dict
pick 9451c94 Update rules
```
- Save and quit editor (same as making a commit)
- Rebase will stop at this point
- Use reset flow above to re-do this commit
    - `git reset HEAD~` to reset HEAD back one commit and put your changes in the working tree
    - `git add -p` and `git add <file>` to stage related changes
    - `git commit` to commit
    - repeat until all changes are committed
- `git rebase --continue` to resume rebasing
- Rebase will continue as normal

Messed something up or otherwise just want to get back to where you were before the reset?
- `git reflog` to show the logs of your refs
    - this shows all the refs that `HEAD` has referred to in reverse chronological order
- find point you want to get back to
    - in this case, the first commit below `HEAD@{n}: rebase (start): <commit message>`
- copy that commit hash
- `git reset --hard <commit hash>` to make your branch point to this commit, dropping all changes
    - It'll be as if you never rebased in the first place

#### Try this yourself with the `rebase-i` branch!
- `git checkout rebase-i`
- `git log` to see the history. get the commit hash for the commit with the message "Update isVowel, use lowercase nly"
- `git show <commit>` to see the patch for just that commit. Notice how this commit does 3 things:
    - we add a "sometimes Y" rule to `isVowel`
    - we change the rules of the game to require the last letter to also be a vowel
    - we add a comment around `process.argv`
- follow the steps above to use interactive rebase
    - break this commit into three commits

## rebase -i --autosquash workflow

### Fix up a single commit inside your history.

You have a branch with one commit that you'd like to amend, followed by one or
more commits that you want to keep. Perfect when you realize you left in a log or debugger statement.

- use `git blame <file>` or `git log` / `git show` to find the hash of the commit you want to update
- make your changes
- stage your changes
- `git commit --fixup=<commit>` to add this as a fixup commit
- `git rebase -i --autosquash <commit|branch>` to enter interactive rebase
    - fixup commits will be moved below the commit they fix up
    - fixup commits will be marked to be squashed into the commit they fix up
- Save and quit editor (same as making a commit)
- You may need to resolve a conflict if your fixup commit does not cleanly apply
- Your fix up commits will now be squashed into the commit you wanted to amend, as if you never made the mistake

#### Try this yourself with the `fixup` branch!
- `git checkout fixup`
- `git log` to see the history. get the commit hash for the commit with the message "Update isVowel, use lowercase nly"
- `git show <commit>` to see the patch for just that commit. Notice how this commit ass `lowerLetter` to `isVowel`
- look at index.js in your editor, notice how `isVowel` does not use `lowerLetter` for the "sometimes Y" case. This is a mistake.
- follow the steps above to add a fixup commit that gets squashed

## bisect

### Binary search to find the commit that introduced a bug

You have a branch that used to work fine but now has a bug and you want to find the commit that caused it.

- Find a point that you know does not contain the bug (e.g. the tag for the last release, `release-99`)
- `git bisect start` to enter bisect mode
- `git bisect bad` to indicate this commit contains the bug
- `git bisect good release-99` to indicate that `release-99` does not contain the bug
- git will now check out a commit halfway between these points, telling you roughly how many steps left
- run your code, checking for the bug
    - `git bisect bad` if this commit contains the bug
    - `git bisect good` if the commit doesn't have the bug
    - `git bisect skip` if the commit doesn't run or you are sure that commit doesn't contain the bug.
- git will use your feedback to rule out half of the commits, then check out the next halfway point
- repeat
- git will stop and tell you when it has narrowed down the first commit that contains the bug
- `git show <commit>` to see the commit and diff
- `git bisect reset` when you are done

Even if you have 1024 commits since `release-99`, you will only have to check about 10 commits.

#### Try this yourself with the `bisect-demo` branch!
- `git checkout bisect-demo`
- `git log` to see the history.
- `node index.js fire` will return `true`. This is our bug, we want it to return `false`.
- follow the steps above to bisect between the head of this branch and `master`

#### Two things that make `git bisect` even more useful:

##### atomic commits that always leave the code in a working state

Having a history of commits where any commit will compile and run means you never have to use `git bisect skip`.
It also means any commit can be checkout out and ran.

##### fast forward merges (instead of recursive)

Using a workflow that allows for fast-forward merges instead of recursive
(three-way) merges means `git bisect` will never land on a commit with two
parents (merge commit). This leaves your history as a list that can easily be binary searched.

Two ways to get this kind of history
1. always squash (`git merge --squash`) when merging. This makes an entire
   branch's worth of changes get applied as if it were one commit. Not ideal,
   especially for `git bisect`. You'll narrow it down to the commit that
   introduced the bug, but if the branch was very large, this might not narrow it
   down enough to be helpful.

2. rebase branches onto their target branch before merging. This will allow the
   target branch to be fast-forwarded, preventing the need for a merge commit.

## dependent branch rebase -i workflow

### Work on one branch that depends on another.

You have `branch-A` that introduces some change and `branch-B` that does some work that depends on the change
in `branch-A,` but you want to keep them separate.

- from your starting branch, `git checkout -b branch-A` to create and checkout `branch-A`
- make your changes and commits to get `branch-A` to a logical stopping point
- `git checkout -b branch-B` to create and checkout `branch-B`
- make your changes and commits to get `branch-B` to its stopping point

If `branch-A` gets squash-merged into the target branch (e.g. `master`),
`branch-B` will now contain all the commits from `branch-A`, but `master` will
only contain a single squashed commit containing all these changes. This can
cause git to have a hard time merging `branch-B` into `master` and/or rebasing
`branch-B` onto `master`, making all changes register as merge conflicts.

You can use `rebase -i` to drop the commits that are now part of `master`.

- `git rebase -i` to enter interactive rebase
- Mark all of the commits made up `branch-A` as `drop` (you can also just
  delete these lines)
- Save and quit editor (same as making a commit)
- Your branch will now contain only the commits unique to `branch-B`, as if this had been
branched off of `master` with `branch-A` already squashed

#### Try this yourself with the `rebase-i-dependent-branches` branch!
- `git checkout master` to checkout master
- `git merge --no-commit --no-ff bisect-demo` to squash instead of fast-forwarding
- `git commit` to create your squashed commit
- `git checkout rebase-i-dependent-branches` to checkout `rebase-i-dependent-branches` branch
- `git log --oneline` to see the history. notice this is branched off of our
  `bisect-demo` branch. Take note of the commits that are unique to `rebase-i-dependent-branches`
- `git rebase -i master` to enter interactive rebase
- Delete lines for all but the commits that are unique to `rebase-i-dependent-branches`
- Save and quit editor (same as making a commit)
- Your branch will now contain only the commits unique to  `rebase-i-dependent-branches` as if this
had been branched off of `master` with `bisect-demo` already squashed

# Merge / Rebase

## merge strategy fast-forward

Scenario: `feature-branch` is branched off the tip of `master`.

```
.git/refs/heads/master: D
.git/refs/heads/feature-branch: G

                             E---F---G feature-branch
                            /
               A---B---C---D master
```

Result is a linear history with no merge commit. The pointer for `master` just
gets updated to now point to the tip of `feature-branch`. Nothing else needs to
happen.

```
.git/refs/heads/master: G
.git/refs/heads/feature-branch: G


               A---B---C---D---E---F---G master, feature-branch
```

This gives you a clean history that is like a linked list. Each commit only has one parent.

## merge strategy recursive

Scenario: `feature-branch` was branched off `master`, but more commits have been
added to `master` that `feature-branch` doesn't have.

```
.git/refs/heads/master: I
.git/refs/heads/feature-branch: G

                             E---F---G feature-branch
                            /
               A---B---C---D---H---I master
```

Result is a merge commit (J) that has has multiple parents and ends up with a
non-linear history. Commit J has 2 parents: I, G


```
.git/refs/heads/master: J
.git/refs/heads/feature-branch: G


                             E---F---G feature-branch
                            /         \
               A---B---C---D---H---I---J master
```

## rebase

Same as last scenario: `feature-branch` was branched off `master`, but more commits
have been added to `master` that `feature-branch` doesn't have.

```
.git/refs/heads/master: I
.git/refs/heads/feature-branch: G

                             E---F---G feature-branch
                            /
               A---B---C---D---H---I master
```

Each commit is applied to the current tip of `master`. Result is now as if `feature-branch`
had been branched directly off of I, the current tip of `master`.


```
.git/refs/heads/master: I
.git/refs/heads/feature-branch: G`

E` is just notation that indicates that this is the contents of commit E but is
actually a new commit since it has a different parent, timestamp, and is
potentially updated content from resolving conflicts.


                                     E`---F`---G` feature-branch
                                    /
               A---B---C---D---H---I master
```

Notice that this is now a scenario where `feature-branch` can be merged cleanly
with a simple fast-forward.


```
               A---B---C---D---H---I---E`---F`---G` master, feature-branch
```

## squash merge

Same as last scenario. `feature-branch` was branched off `master`, but more commits
have been added to `master` that `feature-branch` doesn't have.

```
.git/refs/heads/master: I
.git/refs/heads/feature-branch: G

                             E---F---G feature-branch
                            /
               A---B---C---D---H---I master
```
### squash merge

All changes get applied to `master`, squashed into one new commit. As if you
wrote your entire branch in one go.

J includes all the contents of E, F, and G. Notice that J has only one parent,
letting `master` keep a clean, linear history.

```
.git/refs/heads/master: J
.git/refs/heads/feature-branch: G


                             E---F---G feature-branch
                            /
               A---B---C---D---H---I---J master
```
