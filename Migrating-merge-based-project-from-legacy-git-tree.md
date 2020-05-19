First, why the legacy repo at https://github.com/freebsd/freebsd is discontinued and a new one is created when project switches over from subversion? The legacy repo has several historical bugs and isn't reproducible, that's why the conversion group decided to create a new, fresh, thoroughly reviewed git repo.

Let's assume you have been running a long term project that is either based on FreeBSD or includes full FreeBSD tree as its subtree. You have seeded it from https://github.com/freebsd/freebsd long time ago and you have done numerous merges from there. How do you proceed with the new git repo?

After the switchover day the legacy repo won't be updated anymore, except a single commit that will merge new repo on to of the legacy one. This commit is expected not to alter the tree at all, so it will pull in only history. It will help to migrate your project from legacy repo to the new one.

To illustrate that, let's assume at subversion revision r800666 the subversion is stopped and new git repo is instantiated. The old exporter will produce git hash bb800666 that will correspond to svn r800666, and new converter will produce cc800666. Then, the old exporter will be stopped and cc800666 will be merged onto it, creating a merge commit dd800666. This commit will have double history, including legacy one and new one:
```
dd800666
├── bb800666
│   └── 926961d0
│       └── a1abd113
│           └── af730b13
│               └── beginning of history
└── cc800666
    └── 9868ef9a
        └── bf188dc3
            └── 5332a7b9
                └── beginning of history
```
Note that all three of dd800666, bb800666 and cc800666 will point at the same tree object:
```
% git show -s --format=%t bb800666
ea800666
% git show -s --format=%t cc800666
ea800666
% git show -s --format=%t dd800666
ea800666
```

This dd800666 will ease your migration to the new git repo. In your project you need to do the last fetch from legacy repo, forget it and configure new one (name TBD!) and from now on do your merges from new one:
```
% git remote rename freebsd legacy
% git remote add freebsd https://git.freebsd.org/src
% git fetch legacy/master
% git rev-parse legacy/master
dd800666
% git merge legacy/master # the last merge from legacy
% git remote delete legacy
% git fetch freebsd/master
% git merge freebsd/master # the way to merge from now on
```