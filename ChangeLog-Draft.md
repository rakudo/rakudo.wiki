New in 2026.06:

+ Improvements:
    + Make Duration based on an Int rather than Real [9c322706]

+ Fixes:
    + Properly support %g in 6.e sprintf [883770dd]
    + Gate @_/%_ shadowing semantics on language revision [9044b0d0]
    + Fix infinite recursion in Hash::Typed/Object INSTANTIATE-GENERIC [c08667c4][427f1f1d]
    + Break self-resolution loop in GenericHOW.instantiate_generic [d845850a]

+ Additions:
    + Introduce RAKUDO_ASSUMING_DEBUG environment variable [434bb30b]
    + Add native int/num method "bits" [cbc3852b]
    + Add infix:<cmp>(Iterable:D, Iterable:D) [ee30c34f]
    + Add :translate-nl named arg to IO::Path.slurp [46fc8602]

+ RakuAST:
    + RakuAST: initialize $*PACKAGE at compunit scope [c4f0c766]
    + RakuAST: sync quote-lang braid from $*PACKAGE, not cursor.package, RakuAST: stop "Out-of-sync package detected in LANG1" warnings
 [23cc9ccf][7aa98f7b]
    + RakuAST: don't cache heredoc quote-langs [6a2f89fd]
    + RakuAST: fix compound metaop assignment Z+=, X+=, <<+=>> [300deefb][7309b807]
    + RakuAST: propagate CannotLiteralize sentinel through every literalize multi [09e68b90][dfe8a85d]
    + RakuAST: fix BEGIN/CHECK-time compilation of inner thunks [0fb07e5c][e0a7c542]
    + RakuAST: drop obsolete BEGIN-thunk VMNull workarounds in tests [e6683add]
    + RakuAST: skip the lexical &name lookup for non-capturing <.name> [79251365][66878698]
    + RakuAST: stop using non-method packages as implicit invocant types [b7d25b88][7deef189]
    + RakuAST: apply :D/:U smiley outside the parameterization wrapper [07642cdc][f4b2566c]
    + RakuAST: detect duplicate `our multi method` declarations [907a23ac][61f6f855]
    + RakuAST: emit proper SORRY exceptions for invalid feed-operator stages [3abd2ae3][da62ae23]
    + RakuAST: make handling of @_ and %_ DRYer [f62b5005]

+ Internal:
    + Remove antiflap protection from the release [216c855e]
    + Convert pre-compiled to precompiled [d8609a46]

+ IGNORE&DELETE:
    [e88c5f6e][fb9cf62d]
