New in 2026.06:

+ Improvements:
    + Make Duration based on an Int rather than Real [9c322706]
    + Remove cases of Mu.POPULATE being called during setting compilation [ffecffda]

+ Fixes:
    + Properly support %g in 6.e sprintf [883770dd]
    + Gate @_/%_ shadowing semantics on language revision [9044b0d0]
    + Fix infinite recursion in Hash::Typed/Object INSTANTIATE-GENERIC [c08667c4][427f1f1d]
    + Break self-resolution loop in GenericHOW.instantiate_generic [d845850a]
    + Fix sql profiler output with too many entries in one table

+ Additions:
    + Introduce RAKUDO_ASSUMING_DEBUG environment variable [434bb30b]
    + Add native int/num method "bits" [cbc3852b]
    + Add infix:<cmp>(Iterable:D, Iterable:D) [ee30c34f]
    + Add :translate-nl named arg to IO::Path.slurp [46fc8602]

+ RakuAST:
    + initialize $*PACKAGE at compunit scope [c4f0c766]
    + sync quote-lang braid from $*PACKAGE, not cursor.package, stop "Out-of-sync package detected in LANG1" warnings
 [23cc9ccf][7aa98f7b]
    + don't cache heredoc quote-langs [6a2f89fd]
    + fix compound metaop assignment Z+=, X+=, <<+=>> [300deefb][7309b807]
    + propagate CannotLiteralize sentinel through every literalize multi [09e68b90][dfe8a85d]
    + fix BEGIN/CHECK-time compilation of inner thunks [0fb07e5c][e0a7c542]
    + drop obsolete BEGIN-thunk VMNull workarounds in tests [e6683add]
    + skip the lexical &name lookup for non-capturing <.name> [79251365][66878698]
    + stop using non-method packages as implicit invocant types [b7d25b88][7deef189]
    + apply :D/:U smiley outside the parameterization wrapper [07642cdc][f4b2566c]
    + detect duplicate `our multi method` declarations [907a23ac][61f6f855]
    + emit proper SORRY exceptions for invalid feed-operator stages [3abd2ae3][da62ae23]
    + make handling of @_ and %_ DRYer [f62b5005]
    + streamline Nodify lookup [abf53a60]
    + accept trailing #= declarator doc on routines [f4133e98]
    + move Code parse time resolver to QASTContext side table [b05721c4]
    + pass compile time helpers as parameters; drop Package compile time attributes [6131002c]
    + break AST references to CompUnit so CompUnit can't reach the SC [b93ee95e]
    + extract `IMPL-COMPOSE-TYPE` helper on `Package` [96b14bc6]
    + prevent bare meta-object reader from degrading Package compose [5c720427]
    + propagate custom-args for sub signatures at BEGIN time [cb262794]
    + evaluate non compile-time role parameterization args at BEGIN [886a459d]
    + allow `= Nil` as initializer on a typed attribute [43dda3c4]
    + tighten double-closure check and silence `xx` sink warning [512094e2]
    + emit empty concat for modifier-only alternation branch [cb6863ab]
    + allow anonymous declarations across all package kinds [f7576048]
    + clean up orphan IMPL-STUB-CODE freshcoderefs at end of compile [a7911111]
    + drop `:D` from the element type when parameterising a sigil role [5f2c8dd7]
    + silent-replace prior `package` declarator under multi-part names [f1230e5d]
    + declare the anonymous state variable for assign meta-operators [efd60a41]
    + don't worry about the comma at a statement-level list literal [f6a89a8a]
    + don't worry about a stub yada operator in sink context [64afabfc]
    + don't worry about rand, *, or ** at statement level [e2b28821]
    + route `.&f` and `.= &f` through `dispatch:<var>` [6cd8b9a6]
    + keep curried `|*.foo` arguments out of arglist flattening [74831cae]
    + propagate sink before BEGIN-time QAST emission [baa0552e]
    + give `o` and `∘` concatenation precedence [7da49b1e]
    + Make RAKUDO_RAKUAST=0 *not* activate the RakUAST logic [8695c143]
    + handle custom package declarators like legacy does [890f00c7]
    + re-resolve `Call::Name` at CHECK to pick up a forward `sub` [97175283]
    + skip compile-time trial-bind for type-capture generics [dde1224e]
    + ask the compiler for its QAST stage rather than probing by name [a6b63d6b]
    + add a no-op optimize phase [e5fee93c]
    + constant-fold pure operators in the optimize phase [801a103e]
    + collapse a ternary with a constant condition [35249474]
    + collapse a boolean short-circuit with a constant operand [bd3c6ebb]
    + remove unused attribute [5f72bad5]

+ Internal:
    + Remove antiflap protection from the release [216c855e]
    + Convert pre-compiled to precompiled [d8609a46]

+ IGNORE&DELETE:
    [e88c5f6e][fb9cf62d]
