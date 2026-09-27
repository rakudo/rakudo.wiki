New in 2026.09:

## Release Announcement

The 2026.09 release marks a major step towards a Rakudo release with
language level 6.e.  It makes the RakuAST implementation of the Raku
grammar and actions the default.  This concludes (for now) the work
that went into approximately 5000 commits since 2020.

So from now on it will as if you have specified the `RAKUDO_RAKUAST`
environment variable with the value "1"  before execution a Raku program.

Great care was taken for this migration to be as painless and unnoticeable
as possible, both from a features point of view, as well as performance
point of view,

In the unlikely event that a problem is found with this release, you can
specify the `RAKUDO_RAKUAST' environment variable with the value "0" to
force Rakudo to use the legacy grammar and actions, and thus revert to
the behaviour before this release.

Should a regression in features / performance, or some other problem be
found, please report them (as always) via [github](https://github.com/rakudo/rakudo/issues)

Barring unforeseen circumstances, one of the next releases of Rakudo
will shift to Raku language level 6.e.  If you want to see if your code is
ready for that, you can add a "use v6.e.PREVIEW" to your code.  Or if
you do not want to make any changes to your code, set the RAKU_LANGUAGE_LEVEL
environment variable to 'v6.e.PREVIEW'.

## Commit listing

_Actual commits for changelog - Combine where possible. Actual commit IDs will be removed in the announcement, will stay in the Changelog_
 
+ Improvements:
    + Make RakUAST default for core and programs [2c066074][f0a24041][75efc97c][ef77b533][0563e019]
    + Fold the plus reduction over bare values [af214e70][fd7bd6f5][adf522f2]
    + Cache interpolated regex compilations by pattern source [d88b94ac]
    + Share the revision gate mixin across gated routines [db40e8ca]
    + Code coverage instrumentation filtering [aa293aaf]
    + Bump mimalloc dependency to v3.5.0 [cadbbc3e]
    + Serialize precomputed grammar NFAs in their VM form [8f994c6f][37afd779]
    + Sort, slip and split without work the answer does not need [9c07b320][4e974d0a][37ed71b6][5ab677af][de9d8b55]
    + Remove one %\*ENV lookup from startup [20ab5ae8]
    + Move setting $\*SCHEDULER to much later in the setting [edeae963]
    + Make setting up $\*SCHEDULER *not* vivify %\*ENV [242b33ac]
    + Take the Slip raw where SlippyIterator recognizes Empty [c68f3e17]
    + Use more precise return type [7d5540e5]
    + Let a block reference resolve to its own compilation frame [b63c7dd9]
    + Recompute block quantifier limits after a cursor restart [dafc6dda]
    + Give each repetition of a bounded quantifier its own NFA state [c5510a67]
    + Drop the cached match when backtracking trims captures [58c63c55]
    + Match the initializer symbol before rejecting a signature declaration [f4f55b27]
    + Match the lookahead greedily in the LTM before-assertion test [ab802d1e]
    + Allow anything that can coerce to an IO::Path in $\*CWD, $\*TMPDIR [626e1ff9][557d4948]
    + Streamline setting core dynamic vars [40947920][a22cab8f][e5afe1fd][270fec1d][03aea8d4]
    + Check the object types declared on parameters [6fd3fde7]
    + Give character class methods a declarative prefix [3703bd64]
    + Sort a multi candidate typed with Mu after every other type [fdde48d8][c5030d7a][fb1fab90]
    + Make quote parsing linear in the number of escapes (#6664) [f1264ab3]
    + Assign to a new Array or Hash element from its own callsite [87d31514]
    + Only use new Rat.raku rendering in 6.e+ [7ded5ff7]
    + Keep the Array BIND-POS fast path small enough to inline [1f2362ef]
    + R:I.IS-ISOLATED-MATCH does not need boolification [afe36892]
    + Measure a case-folded interpolation match against the target (#6652) [00feb606]
    + Rebuild a flattened method table that came from deserialization (#6665) [7e9a743c]

+ Fixes:
    + Quote dependency specification matchers in .raku (#6685) [f2d4e8ce]
    + Accept metamodel types as declared types and as roles to compose [a228c7c0]
    + Fix for get empty args in Windows build [bcb3ef7a]
    + Use NQP's own home for the build dir runner (#6717) [8bf3e83d]
    + Stop rejecting valid attribute and is default defaults at compile time [c3aef3ad][a6cfbf45][2b844e3f]
    + Answer reductions over endless sequences [9bbff6bd][3b6a4052][ac2ce1c1]
    + Key precompilation stores to the setting they bind to [754d3dcf]
    + Answer reductions over a Range of Ints from its endpoints [68129a9a]
    + Make the 6.e sprintf produce C compatible output [26d2dba7][fc2132af][a01340b9][011e1047][1219af1b][ab7e8043]
    + Share unit lexicals between BEGIN code and the mainline [99be3abe][75b29a1d][00ccf31f]
    + Make Signature.new and Parameter.new match what the compiler builds [d9353786][2148e7f0][48f76da2][8eb62eae][6a08e0ee][4100ca40][be933e36][e7c55fb2][35334d0b][6e699331][6dba1ec5]
    + Scope the language revision to the compilation unit [6ec31943]
    + Keep a unit lexical container out of a dependent's serialization [3815433c]
    + Let make attach to a capture's own match in its code block [35f83b26]
    + Honor zerowidth and negate on regex group nodes [490a5909]
    + Fix ignoremark and escape handling in character classes [3b9bf772]
    + Flush the regex position before subrule arguments and limits blocks run [17f3157c]
    + Take apart only an index or coercion on the right of but and does [63811d17]
    + Settle a channel's closed promise even when the marker is in flight [a63417ba]
    + Compare routine identity instead of addresses in the qualified call test [93df74e3]
    + Stop the declarative prefix at a sequential alternation [6b984fe7]
    + Backtrack into interpolated regex alternatives [d6ada9bd]
    + Look ahead greedily for a bare rational or complex literal [3044d0d4]
    + Stop :s substitution copying marks into the replacement [00fca760][5a378d24][682c0a23][23dd8d35]
    + Serialization context fix [ccbd569f]
    + Remove thread blocking while reading [af3df50d]
    + Keep the reference a two operand conditional yields [67f2e3bc]
    + Support older GCCs with zmij fix [4f26b03b]
    + Object repossession fix from MoarVM [f890e01c]
    + Fix indentation snafu in dynvar initialization logic [58aab767]
    + Fix empty args in Windows script runner [dd116c27]
    + Fix empty args in Windows build dir rakudo binary (#6721) [0dc4f983]
    + Coverage slot fix [7f1c9ad6]

+ Additions:
    + Refuse a regex or branch made up of modifiers alone from 6.e [a8c9e4d1]
    + Throw for a hash used as a regex assertion [b61226d8]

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
    + Drop marker flags from character class subtraction [1a21cd5a][5be14389][c69055bd]
    + Fold character class entries after assembling them [8bb460f2]
    + Look up a sigiled indirect name at run time [13e3f3a3]
    + Split long decimal numbers before converting them to Int [2d14ad28]
    + Fix deparse holes found by round tripping Raku code [ab26c885][72bd24d1][4d0dace7][0426ee1e][aab07787][eecb0cbe][17624ebe][95b5247d][82afcd05][a8c47347][272146d4][e52f2c3a][3e97ff6f][69569dcd][23816276][cfda2269][ad7cc3de][4d7db968][1161c87f][efdf1a86][6f08dd6d][13436ebc][dfe03df4][a88291e5][414fbcb6][f5bda983][60606e7f][69c645c5][92a8657a][50cd6b3d][405c10ea][495ddcb9][82431b2e][5aa00de7][1ea83f2d][7cac5a29][f1fc881e][48f3a725][f12a0f8b][2b858d9a][cc079797][708b4cf6][69670b99][5d5afed1][718edcd7][fe79cd1e][d7dc4392][a3261c86][5686b817][6699b36a][c4f68f3d][699d2bbb][aedc06e5][8984074a][ad2af56d][b7cac9b9][6cf8cfc4][f437ab89][00c09089][9d183f35][41fe4dc3][ea9c8171][558ef7e4][eb5ba44f][4f0946db][40ff7d1b][d85d75db][1f98f5c2][06cf46e3][bc3badfb][7300f01b][7aa3bbc0][b443c075][80cf45f5][fcdcdeea][e860d1b9][d64d884a][042d6d79][d3004b50][c1359efa][75e65b16][37b4ec0c][a17ce347][a7845948][86a3a875][3feb5e70][c43b398a][f1390095][0b462ca0][e1b6ce74][1374bf4c][92ef0de8][5ba69133][4b2a1291][43de83c0][da8c2a3d][9fdebcf8][654f1e9e][e2862490][4d5648fb][09e963a9][9e932163][9e036475][fd94174d][48b0a5f9][c09b1777][76cf121f][8ba3d956][173d0643][735bee8d][0b1a4385][664938bb][c322e72d][71a6e0d1][40890776][62dbc616][fbe04dc1][514c0f46][8fe79e52][a337d796][326f75b3][7f749c5d][01ccd6f3][98d9ad60][f96a4bba][49d9e2fa][5c6fa009][16b8b571][c249993b][a7fdab1d][e3e5f2cc][cbaf3fa3][83490b71][cbfd7b93][6a49b29d][0ba9a738][a697fefb][a9f2ebfd][c3edb178][3f5fbd7f][96893623][af39326c][939e9d0c][09d7af58][407e47bb][e6c19fc7][e11bc651][52d00218][79adb103][fd7b3ebf][231b9b53][ec8c8fd6][9297de26][701d05af][2408e2fa][374b8378][9d81abc4][26c0d08a][1f82d65c][2cfddf36][5d8ef580][9c75134d][6b652912][f841d9ac][3d5fb957][94f961ec][6a449aca][a565186f][28edc28a][12609aa7][912d78a5][a965775b][6952ffaa][7d01b112][2877336f][5e278843][74d665e1][ed39bc65][cb37c306][94510a78][ff026d95][7f74fd3c][3b408c9b][a92301d9][095b42eb][a37df257][3c56ae84][c54f34b5][0895c871][e19a4597][6357ccf9][dc4c2049][9db26b1a][365d4d2e][4679dbe2][a64fbf33][4e9610c6][7a0d33a9][9949a92b][da065578][356c36ea][55eae312][eb4561fc][f0627150][24462e41]
    + Evaluate package colonpairs of a hand built tree [b88ac8f8][92488516][44a6111e]
    + Resolve declarator HOWs through the use statements of a tree [e17a1d43][83c1c648][634f6bb8][43bb88ff][485b21a2]
    + Give nodes complete and exact source spans [8533f669][d1e782ba][68cf2254][c1aafd3b][7ccdf622][9baf52be][d2f1b7e2][d2616abe][78ffee61][d8fa4b64]
    + Fix thunks stacked over a WhateverCode [98a6ae6b][ee62d826][11177343]
    + Settle argument passing for short circuit operands and at check time [c2209ec2][607a39b5][b16a0224][3123411f]
    + Enforce the parameter and return types node methods declare [99b531a0][7da056c6][9f1f7330][fd84efef][d90e32f4][972cee60]
    + Let node declarations be roles, and make the mixins roles [29d41e01][57508a2f][2cfad8a1][e61fe02a][6cf7c71a][500cd96a][39f3bc92][21491576][8311fc7b][1081f8f8][71467bc7][800a8598][245be2dc][09a0301e][1e167346]
    + Let a declaration name the lexical its scope already declares [66cb1418][f1459580][bed72be1][306b7d5a]
    + Reject a character class in a transliteration [ef640c9d]
    + Simplify .raku on RakuAST::Regex::InternalModifier::xxx [8d0908b0]
    + Report a worry on the line of its cursor [f29f6744]
    + Drop a parameter's meta-object when its where or type changes [bc78a3c7]
    + Check an attribute default against the base type of its meta-object [8464af23]
    + Keep a call's references when an assignment to one follows a native read [3f7eeeef]
    + Typed-panic is spelled with a hyphen [df6b1f84]
    + Make my num $a initialize to NaN in 6.c [7a3abc5a]
    + Streamline setting up native vars [a60447bb]
    + Fix C<> format code legacy rendering [14d92059]
    + Report the composition error of a documented type [26d8ff70]
    + Make node methods with a return type inlinable [0f34b7f4]
    + Keep a loop body a frame once a loop has finished in its scope [6e5474c2]
    + Compile a recursive sub call with a static callee lookup [be8107f3]
    + Don't allocate a container for a lowered parameter [ec79f378][be5e720d][90276fe4][5c6c7b4c]
    + Lower sigilless term declarations to locals [153cfad5][a2465acc][febf0e76]
    + Reject a Perl5 regex adverb as an unknown adverb, remove slang [1cdf64d6][0dd07126][8f641819]
    + Fix the PDF modules failing in latest Blin [6227a3f6][1015ba0d][62e5e7e8][75d5cba6][c903735b][75d0b97b][684f6dc9]
    + Fix the two Selkie failures from the latest blin run [d56246d4][b07ba79a][182b0a20]
    + Fix BEGIN-time calls to routines with a native return type [99ca13d6][694dc8fa][1ad01c36][d172e8a7]
    + Make the test suite pass with the optimizer off [b2aada60][146b8ed2][ebd6b8e9][716a126e][d5b534fb][0cf2af9b]
[8a7e9178]
    + Give a FIRST or POST statement's declarations to its attach block [c023c4a5][3dfd1b0b][7f82eda8][04bf1aa3] [0bb23634]
    + Lower a block given as a type argument and inline a native compound assignment's operator [bfdc9d34][16263059][0fb5cac3][0f336b24]
    + Optimize a WhateverCode formed for a type argument [bc23c1a1][0b403f9c][a72da883]
    + Add a method to its package as soon as it is declared [eb6d4be9][30ebd72c][3fefa055]
    + Improve error trying to instantiate a native a bit [64c2f51f]
    + Annotate signature binding with the routine's position [0768b3f3]
    + Decide a generic coercion needs the full binder at begin time [facfdfee]
    + Reduce <!before .> to the end anchor [ef1ebb03]
    + Call AT-POS itself for an array subscripted by a native int [8dccf3ac]
    + Unmark the native condition QAST tests as todo [81bd2b75]
    + Keep .WHAT of a raw VM value as the VM type [223946a5]
    + Let a my $_ shadow a topic bound from the enclosing scope [1ebe99f4]
    + Call AT-POS itself for a native int operator result index [f520d5f5]
    + Type a native assignment as an argument by its variable [654e1256]
    + Accept an invoked term as a feed stage [df32415c]
    + Make unfolded junction comparisons match autothreading [bb2d7c40]
    + Lower placeholder parameters to frame locals [09dcbe66]
    + Expect a native int assignment index to call AT-POS itself [ddc5c5b5]
    + Coerce the value a native-returning routine ends with, however it ends [dc708f47]



+ Internal:
    + Clean up all generated build artifacts on make clean [bd5bab3c]
    + Some more implementation-detail marking [1fced104]
    + Make Raku.legacy completely lazy [60c19932]
    + Slightly change checking for deprecations in END processing [df41eb19]
    + Make frontend detection and switching in tests less fragile [4152f0e8][57ba63f2][0a9e73be]
    + Reduce number of dynvar lookups when testing [627decc7]
    + Initial overview of changes since 6.d [15a9a615][ed1af967]


+ IGNORE&DELETE:
    [561c5121][a0a60ed3][682fbc6b][79c849db][d1abb79b][12b5be61][b83057b1][ff413403][a107b0ce][a456c3a3]

