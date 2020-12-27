# Rebase / Merge experiment
Just a transcript of experimentation with how to rebase or merge work on the old hashes.

The idea is to take an old master commit, do a massive change there, then a) rebase that onto main as well as b) merge it into main.

## prep
```
% git remote -v
freebsd git@gitrepo.FreeBSD.org:src.git (fetch)
freebsd git@gitrepo.FreeBSD.org:src.git (push)
github  git@github.com:freebsd/freebsd.git (fetch)
github  git@github.com:freebsd/freebsd.git (push)
github-legacy   git@github.com:freebsd/freebsd-legacy.git (fetch)
github-legacy   git@github.com:freebsd/freebsd-legacy.git (push)
origin  https://git.freebsd.org/src.git (fetch)
origin  https://git.freebsd.org/src.git (push)
uqs     git@github.com:uqs/freebsd.git (fetch)
uqs     git@github.com:uqs/freebsd.git (push)
```

## our special branch that we need to merge/rebase
```
% git checkout -b merge_test github/master
% git reset --hard HEAD\~1000
Updating files: 100% (4133/4133), done.
HEAD is now at 38fd2c571fb0 amd64: Make it easier to configure exception stack sizes
% hidesvn find . -type f | xargs sed -i '' -e '/\$FreeBSD\$/d'
% git diff
<yepp, looks sane, for specific values of sane>
% git commit -am "My own special fork from hell"
[merge_test 7c0f3b79de4d] My own special fork from hell
 32866 files changed, 33202 deletions(-)
```

## merge
Two options now, merge and rebase, let's do merging first. This mimics what would have happened in `master` for the last decade or so.

PLEASE NOTE: You'll end up with twice the history and `git log` output will show old history twice and will likely confuse you. Please make an effort to migrate your work over to a fresh branch based off of main.

```
% git merge github-legacy/master
<merge conflicts, of course, but just the usual kind>
% git status | grep "deleted by them" | awk '{print $4}' | xargs git rm
<auto resolve the deletions at least>
% vim "+windo />>>" -o `git status | grep "both modified:" | awk '{print $3}'`
% git status | grep "both modified:" | awk '{print $3}' | xargs git add
% git commit
<now we're cleanly merged against the last every update on the legacy branch>
% git merge -s ours --allow-unrelated-histories 3cc0c0d66a065554459bd2f9b4f80cc07426464a
<merge that "other" history, but only take files from us, we have our special sauce in the tree and fixed all conflicts already>
<yay, no conflicts, now lets advance to the latest and greatest main
% git merge origin/main
<as usual, the smattering of merge conflicts, due to our special sauce we introduced>
<fix them as above>
% git commit
```

Ok, so this works. A more direct approach seems infeasible, as using `--allow-unrelated-histories` on `origin/main` directly would result in horrible conflicts. Adding `-s ours` sounds tempting, but that means you'll lose all changes between 3cc0c0d66a065554459bd2f9b4f80cc07426464a and the tip of the branch. Not something you want.

## merge with the convenience commit on legacy/master that we're considering providing.

```
% git checkout -b merge_simple_test 7c0f3b79de4d
% git merge uqs/master
<merge conflicts, of course, but just the usual kind>
% git status | grep "deleted by them" | awk '{print $4}' | xargs git rm
<auto resolve the deletions at least>
% vim "+windo />>>" -o `git status | grep "both modified:" | awk '{print $3}'`
% git status | grep "both modified:" | awk '{print $3}' | xargs git add
% git commit
<ok, we've short-cut one additional command>
% git merge origin/main
<as usual, the smattering of merge conflicts, due to our special sauce we introduced>
<fix them as above>
% git commit
```

## rebase
What if you've rebased always?

```
% git checkout -b rebase_test 7c0f3b79de4d
<back to our special sauce on a new rebase_test branch that picks up from merge_test, see hash output above>
% git rm UPDATING; git commit -am "begone"
<get at least 2 commits to work with>
% git rebase --onto origin/main rebase_test
<of course we get the same merge conflicts as above>
% git status | grep "deleted by us" | awk '{print $4}' | xargs git rm
% vim "+windo />>>" -o `git diff --name-only --diff-filter=U`
% git diff --name-only --diff-filter=U | xargs git add
% git rebase --continue
<ok, the 2nd commit also runs into a merge conflict, no wonder>
% git rm UPDATING; git rebase --continue
% git slog
41272f5cb299 2020-12-27  (HEAD -> rebase_test) begone (Ulrich Spörlein)
ace7337381a9 2020-12-27  My own special fork from hell (Ulrich Spörlein)
098dbd7ff7f3 2020-12-27  (origin/main, origin/HEAD, freebsd/main, main) amd64 nmi handler: fix comment about %ebx (Konstantin Belousov)
d39f7430a6e1 2020-12-25  amd64: preserve %cr2 in NMI/MCE/DBG handlers. (Konstantin Belousov)
<yay!>
```


## summary
So in summary, rebasing works more easily. If you can cleanly rebase onto github-legacy/master, then you can easily rebase onto 3cc0c0d66a065554459bd2f9b4f80cc07426464a on the new main, and then rebase from there forwards, like usual.

If you've merged and want to retain that history, you have to merge in both old and new hashes at github-legacy/master and 3cc0c0d66a065554459bd2f9b4f80cc07426464a respectively and then merge forward on main from there.


