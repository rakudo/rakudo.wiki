New in 2026.06:

+ Improvements:

+ Fixes:
    + Properly support %g in 6.e sprintf [883770dd]

+ Additions:

+ RakuAST:
    + RakuAST: initialize $*PACKAGE at compunit scope [c4f0c766]
    + RakuAST: sync quote-lang braid from $*PACKAGE, not cursor.package [23cc9ccf]
    + RakuAST: don't cache heredoc quote-langs [6a2f89fd]
    + RakuAST: fix compound metaop assignment Z+=, X+=, <<+=>> [300deefb]
    + RakuAST: propagate CannotLiteralize sentinel through every literalize multi [09e68b90]
    + RakuAST: fix BEGIN/CHECK-time compilation of inner thunks [0fb07e5c]
    + RakuAST: drop obsolete BEGIN-thunk VMNull workarounds in tests [e6683add]
    + RakuAST: skip the lexical &name lookup for non-capturing <.name> [79251365]
    + RakuAST: stop using non-method packages as implicit invocant types [b7d25b88]
    + RakuAST: apply :D/:U smiley outside the parameterization wrapper [07642cdc]
    + RakuAST: detect duplicate `our multi method` declarations [907a23ac]
    + RakuAST: emit proper SORRY exceptions for invalid feed-operator stages [3abd2ae3]

+ Internal:
    + Remove antiflap protection from the release [216c855e]

+ IGNORE&DELETE:
    [e88c5f6e][fb9cf62d]
