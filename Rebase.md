# Rebasing existing work topic to the converted 

TODO(uqs): we will need to record old/new SHA1 pairs as of the conversion

First, rebase to a "conversion" SHA1 (tip-of-tree revision of the old repository when the conversion happens, denoted as `old SHA1` below) that we know on the old repository that we know and know a new SHA1 that represents the same image of that point (denoted as `new SHA1` below) in the new repository, do a:

```
git checkout topic
git rebase <old SHA1>
```

This checks out the topic branch, and rebase everything to `old SHA1` (if applicable).  You will have to resolve conflicts if there is any.

Then save the work:

`git branch topic_old`

If anything were messed up, consult output from `git reflog` or reset to `origin/topic` would get you back to the known good state.

Then reset the tip of tree to the new SHA1 and cherry-pick topic onto it:

```
git reset --hard <new SHA1>
git cherry-pick <old SHA1>..topic_old
```

(There would be no conflicts this time as old_SHA1 is equivalent to new_SHA1)

Finally, rebase to new parent branch, e.g. master:

`git rebase <upstream branch>`

The result `topic` would have your work migrated to new master.