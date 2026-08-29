New in 2026.09:


+ Improvements:
    + Fold the plus reduction over bare values [af214e70][fd7bd6f5][adf522f2]
    + Cache interpolated regex compilations by pattern source [d88b94ac]
    + Share the revision gate mixin across gated routines [db40e8ca]
    + Code coverage instrumentation filtering [aa293aaf]
    + Bump mimalloc to v3.5.0 [cadbbc3e]

+ Fixes:
    + Answer reductions over endless sequences [9bbff6bd][3b6a4052][ac2ce1c1]
    + Key precompilation stores to the setting they bind to [754d3dcf]
    + Answer reductions over a Range of Ints from its endpoints [68129a9a]

+ Additions:

+ RakuAST:
    + Name stub packages without their container [ec663ef2]
    + Generate the POPULATE method from the build plan [7070da83]
    + Re-form BEGIN-compiled code with the optimize walk's marks [c9828b2a]
    + Elide unused implicit setup in re-formed frames [6801dead]
    + Re-form regex code with the optimize walk's marks [c6d72c56][e84cb29a][fd7cbde5]
    + Set the read only mask on produced signatures [9b19ab39]
    + Fix issue with m:p/foo/ and s:p/foo/bar/ codegenning [0cb1dd6c]
    + Attach doc blocks to the statement that follows them [e8a0c688]
    + Implement FOREIGN-LANG for Raku level slang grammars [478d8ff7]
    + Report variable trait errors when the argument needs a thunk [4b9c34f8]
    + Resolve &?ROUTINE in the scope the term stands in [0da4c7c4]
    + Don't run LAST in a loop that never runs its body [d1a0e2fc]
    + Type check the source of a bind [8453867d][ca8111a7][a1f5b655][08d39cb9][ad0c2c41][bdd4d938]
    + Stop forming discarded closure clones of declared routines 2eb3a1c0]
    + Classify the node before offering it to the optimize ladder 1386f7bb]
    + Stop forming discarded closure clones of declared routines [2eb3a1c0]
    + Classify the node before offering it to the optimize ladder [1386f7bb]
    + Fix -n/-p loop wrapping issues [f7cd5ace][ce3c0887][c4f66e62][730d16f1][ab18aafb][d0400160]
    + Drop a statement's match tree once its node exists (#6602) [5b01efdd]
    + Keep a slurpy for body off the statement form (#6603) [c7281e44]

+ Internal:
    + Clean up all generated build artifacts on make clean [bd5bab3c]
    + Some more implementation-detail marking [1fced104]

+ IGNORE&DELETE:
    [561c5121][a0a60ed3][682fbc6b][79c849db][d1abb79b]
