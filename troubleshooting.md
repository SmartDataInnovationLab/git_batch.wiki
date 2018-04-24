
error: `remote: git: 'worktree' ist kein Git-Kommando. Siehe 'git --help'.` after pushing into remote repo

reason: old version of git (e.g. the ones shipped with the latest version of redhat in 2017/18) don't know about worktrees yet

solution: install your own git: https://stackoverflow.com/a/16974714/5132456