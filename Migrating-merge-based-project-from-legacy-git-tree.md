The legacy git repository at https://github.com/freebsd/freebsd, that was an automatically imported subversion repository, has been discontinued (a backup copy will remain at https://github.com/freebsd/freebsd-legacy). The new official read-only repository is now located at anongit@git.freebsd.org:src.git. Due to historical bugs and merge commit omissions in the svn2git converter in the past the new repository has a different history then the new one (but still the same content, obviously).

This page describes how a long running project, that is either based on FreeBSD or includes full FreeBSD tree as its subtree, can be migrated to the new repository as source of truth.

The very last subversion revision r368820 has corresponding commit hash 9e4440ca5ba7072e6b8c4d0d9799fb9d82c5ad49 in the legacy repository and the corresponding commit in the new one is 3cc0c0d66a065554459bd2f9b4f80cc07426464a. The very important point is that these two commits point at exactly same tree!
```
% git show -s --format=%T 9e4440ca5ba7072e6b8c4d0d9799fb9d82c5ad49
cc6c1f26fc50f4d3af56e398f9b1cdcf0e9e6098
% git show -s --format=%T 3cc0c0d66a065554459bd2f9b4f80cc07426464a
cc6c1f26fc50f4d3af56e398f9b1cdcf0e9e6098
```
This confirms that content-wise the old and new repositories are identical at the moment of switchover. Now, the legacy repository has one final commit crafted, that links in the new history together with the old. This commit is de1aa3dab23c06fec962a14da3e7b4755c5880cf. It will ease your migration to the new repository. In your project you need to do the very last fetch from legacy repository, forget it and configure the new repository and from now on do your merges from new one. In the following example we assume that name of your remote is "freebsd":
```
% git remote rename freebsd freebsd-legacy
% git remote add freebsd anongit@git.freebsd.org:src.git
% git fetch freebsd-legacy/master
% git rev-parse freebsd-legacy/master
de1aa3dab23c06fec962a14da3e7b4755c5880cf
% git merge freebsd-legacy/master # the last merge from legacy
% git remote delete freebsd-legacy
% git fetch freebsd/main
% git merge freebsd/main # the way to merge from now on
% git gc   # you may want to run this once after the first merge
```