New in 2026.09:

+ Improvements:
    + Fold the plus reduction over bare values [af214e70][fd7bd6f5][adf522f2]
    + Cache interpolated regex compilations by pattern source [d88b94ac]
    + Share the revision gate mixin across gated routines [db40e8ca]
    + Code coverage instrumentation filtering [aa293aaf]
    + Bump mimalloc to v3.5.0 [cadbbc3e]
    + Serialize precomputed grammar NFAs in their VM form [8f994c6f][37afd779]
    + Sort, slip and split without work the answer does not need [9c07b320][4e974d0a][37ed71b6][5ab677af][de9d8b55]
    + Remove one %*ENV lookup from startup [20ab5ae8]
    + Move setting $*SCHEDULER to much later in the setting [edeae963]
    + Make setting up $*SCHEDULER *not* vivify %*ENV [242b33ac]
    + Take the Slip raw where SlippyIterator recognizes Empty [c68f3e17]
    + Use more precise return type [7d5540e5]
    + Let a block reference resolve to its own compilation frame [b63c7dd9]
    + Recompute block quantifier limits after a cursor restart [dafc6dda]
    + Give each repetition of a bounded quantifier its own NFA state [c5510a67]
    + Drop the cached match when backtracking trims captures [58c63c55]

+ Fixes:
    + Answer reductions over endless sequences [9bbff6bd][3b6a4052][ac2ce1c1]
    + Key precompilation stores to the setting they bind to [754d3dcf]
    + Answer reductions over a Range of Ints from its endpoints [68129a9a]
    + Make the 6.e sprintf produce C compatible output [26d2dba7][fc2132af][a01340b9][011e1047][1219af1b][ab7e8043]
    + Share unit lexicals between BEGIN code and the mainline [99be3abe][75b29a1d][00ccf31f]
    + Make Signature.new and Parameter.new match what the compiler builds [d9353786][2148e7f0][48f76da2][8eb62eae][6a08e0ee][4100ca40][be933e36][e7c55fb2][35334d0b][6e699331][6dba1ec5]
    + Scope the language revision to the compilation unit [6ec31943]
    + Keep a unit lexical container out of a dependent's serialization [3815433c]
    + Let make attach to a capture's own match in its code block [35f83b26]

+ Additions:
    + Refuse a regex or branch made up of modifiers alone from 6.e [a8c9e4d1]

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
    + Drop a statement's match tree once its node exists [5b01efdd]
    + Keep a slurpy for body off the statement form [c7281e44]
    + Optimize code compiled ahead of the unit [cb8d537f][4b9458a5][a9720d65][ca897798]
    + Report worries once and render them readably during the setting build [47db6ac5][31bc8d6b][81adc5cc][4264a976][66e40153]
    + Honor a user operator wherever the setting's was assumed [a5b3e459][9cfe2735][a5139fb5][77b92586][e9f13bbc]
    + Assign a native compound assignment's result without the metaop [1c58d4a2][07d2adf3][25bd823f][a52c50ce][f418804c][be995eb7]
    + Make native arguments behave like container arguments [9ee3dfb5][7f0c740d][6ab905c0][886052cc][9e120a10][a764035b]
    + Resolve an operator again before folding or deciding its dispatch [6727d6a9]
    + Look up routines the syntax calls by a static lookup [67c81bd6]
    + Make a regex's slurpy hash behave like a method's [62d918a6][fda8509f][1ccc78a7][01a44001]
    + Fix package naming and version parsing for Inline::Perl5 [a35b0af0][578952e6][45d527bd]
    + Don't set the caller's $/ in 6.e [8e83400c][d2e76337][22b64651][3984a1ed]
    + Compile the block without modifier via the without op [5252b452][16eb0b5a][f4f05f29]
    + Link an EVAL's code objects inside the compiler [4bce2f4b][572529e4][ce63098b]
    + Bind a BEGIN-called routine to the running compilation [7f091c0f][988b229e][714d6f2e]
    + Fix several compile-time variable constructs [fdc7d635][e9f4e2e2][763ee553][e7824956][6d54dd2b][c2f25bf4][82314082][0cba65d5][98bc3053]
    + Pass the paired literal of a negated operator natively [37f23cac]
    + Reduce a reversed operator with reversed associativity [53496f24]
    + Only decide a compile-time dispatch for a Routine [aaa7d4c8]
    + Gate flatten candidates on the runtime binder flag [53542595]
    + Give a nested EVAL its enclosing compilation's package [8f427a4c]
    + Show the source around a compile time problem [d5a78515]
    + Parse -M arguments as use statements [8bb5ba5a]






+ Internal:
    + Clean up all generated build artifacts on make clean [bd5bab3c]
    + Some more implementation-detail marking [1fced104]
    + Make Raku.legacy completely lazy [60c19932]
    + Slightly change checking for deprecations in END processing [df41eb19]

+ IGNORE&DELETE:
    [561c5121][a0a60ed3][682fbc6b][79c849db][d1abb79b][12b5be61]
