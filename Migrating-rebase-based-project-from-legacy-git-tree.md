The legacy git repository at https://github.com/freebsd/freebsd, that was an automatically imported subversion repository, has been discontinued (a backup copy will remain at https://github.com/freebsd/freebsd-legacy). The new official read-only repository is now located at anongit@git.freebsd.org:src.git. Due to historical bugs and merge commit omissions in the svn2git converter in the past the new repository has a different history than the new one (but still the same content, obviously).


# Old and New commit hashes

You need to pull both refs into your repo and `master` is the reference to the legacy tree while we switched over to `main` for the new, canonical tree.

`master` and `main` should be published in lockstep (up till the last SVN revision 368820, but here's how to find the common shared tree between them. You can fetch the git notes and grep them, and/or compare the trees that the commits point to.

TODO: both notes in the same repo doesn't work, one needs to fetch refs/notes/commits from the legacy repo into refs/notes/commits_legacy and provide a flag to git log to read the commit notes from there. The below works mostly if you have 2 separate clones, though. We've also published the final conversion hashes, so you can simply rebase to the lastest version of master, then to 3cc0c0d66a065554459bd2f9b4f80cc07426464a on main.
An example run is provided in https://github.com/freebsd/git_conv/wiki/Rebase---Merge-experiments

```
% git config --add remote.origin.fetch '+refs/notes/*:refs/notes/*' && git fetch
% git log --oneline -n1 --notes --grep=revision=360820 master
96bb1adb3813 bhyve: Pass the full string of options to the network backends.
Notes:
    svn path=/head/; revision=360820
% git log --oneline -n1 --notes --grep=revision=360820 main
5bebe9232715 bhyve: Pass the full string of options to the network backends.
Notes:
    svn path=/head/; revision=360820
```

To verify, let's check what tree (i.e. the content) they point to:
```
% git show -s --format=%t 96bb1adb3813
593ecea9b887
% git show -s --format=%t 5bebe9232715
593ecea9b887
```

# Rebasing existing work topic to the converted 

First, rebase to a "conversion" SHA1 (tip-of-tree revision of the old repository when the conversion happens, denoted as `old SHA1` below) that we know on the old repository and know a new SHA1 that represents the same image of that point (denoted as `new SHA1` below) in the new repository, do a:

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

Finally, rebase to new parent branch, e.g. main:

`git rebase <upstream branch>`

The result `topic` would have your work migrated to new main.