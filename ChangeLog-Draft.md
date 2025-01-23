**⚠ Feel free to edit this page.**

New in 2024.12:

+ Improvements:
    + Add lower-bounding for the revision-gated trait [7c7ad5bd]
    + Pod::To::Text: Sort enum pairs by value [c7004109]
    + Change "ownup" to "own-up" [70d66b98]
    + Give each hash their own lock [b6242f4b]
    + Use .raku suffix for install-dist instead of .p6 [a66b2e16]
    + Get PRs working for everyone [b6ea5783]
    + Allow native arrays to be endpoints for Ranges [17fe51b8]
    + Make native arrays Cool [8f38af87]
    + Add proper support for regexes to multi-needle .split [77c4c64e]
    + Final step of re-imaginining .trans [d7feae2f]
    + Update documentation of recently added syscalls [3265ff3b]

+ Additions:
    + Add VM.ownup to produce backtraces of all threads and exit [7ef44ef5]
    + Provide adverbial forms of map [24b4001e]
    + Revise adverbial map forms to be more direct [720cd014]

+ Fixes:
    + Fix stupid thinko in handling regex in multi-needle split [bea1f099]
    + Fix .trans, :c if none of the needles matched [e5a715ab]
    + Fix multi-needle .trans without replacements [bcd7beaf]
    + Fix obsolete reference to CompUnit::PrecompilationStore::File [b2dd1185]
    + Prevent concurrent hash access [4919b647]
    + Make sure strarray.raku doesn't die [c0c2e01f]
    + Move setting of local $/ [f055c31e]
    + Move precomp docker host ubuntu 24.04 -> 20.04 [eba9332d]

+ Deprecations:

+ Internal:
    + Run full spectest in CI (#5747) [ebecbeaf]
    + Remove unnecessary stubs [3559bb9b]
    + Move test file that dies on JVM to t/09-moar [4aa8d331]
    + [JVM] Add extra check for GLOBAL being null (#5710) [e7f9223c]
    + [JVM] Reduce backend-specific code in find_best_dispatchee (#5714) [8991173f]
    + Remove playful "just yet" in error messages [87f0e37f]
    + Optimze Str.(words|lines) [603b07ac]
    + Don't forget a key thing to ignore [0e9a2d73]
    + Remove now unnecessary R:I:ALL_TYPE method [26fbd4c3]
    + Only call ensure-sc if there is a descriptor [70c268ba]

+ RakuAST Development:
    + Make  A, P, and Δ = Capital Greek Delta) produce AST like markup X [f57a989a]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Fix spellos in comment text [cacc8761]
    + Merge pull request #5731 from rakudo/release-2024.12 [aeca75cf]
    + Merge pull request #5738 from patrickbkr/fix-precomp-release-pipeline [3efc376a]
    + Merge pull request #5299 from rakudo/ugexe/readd-original-protect-block [f58bed9f]
    + Merge pull request #5753 from patrickbkr/make-PRs-work-for-everyone [49d06524]
    + Merge pull request #5765 from MasterDuke17/optimize_words_and_lines [d87aa6f5]
    + Bump NQP for latest MoarVM fixes [cfa01ab4]
    + Bump NQP to get spesh guard guard [79fb513a]
    + Bump NQP to get gdb extensions fix [f12ff834]
    + Bump NQP to get size checks in qast compiler mast [0bf65ec7]
    + Bump NQP to get MoarVM fallthru fixes [6363b8e1]
    + Bump NQP for some minor NQP fixes [c3d9b3d5]
    + Bump NQP to get getattr micro-opt MasterDuke++ [dc02fbf4]
    + Bump NQP for complete JIT disabling on ARM architectures [633df289]
    + Bump NQP to get 32bit Windows fix [b4d79832]
    + Pick up repl-mode default fix in NQP [1bd183d4]
