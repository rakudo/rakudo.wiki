**⚠ Feel free to edit this page.**

**Status: Pretty much finished**

New in 2018.08:
  + SPECIAL NOTES:
    + Changed filenames and permissions of many scripts in the repo
      (e.g. install-dist.pl is now install-dist.p6) [07b4100c][9d8b6600]
      [c5c4ea38][59a6f7d2][248ee79c][906bec8c][683ae67b]
  + Deprecations:
    + Deprecated RAKUDO_EXCEPTIONS_HANDLER [5e1df41b][d2116efd]
    + Deprecated `undefine` in v6.d [72bac670]
  + Fixes:
    + Improved auto-printing of low-level (non-`Mu`) objects in REPL [9ea427a3]
    + Made `Map.list` return a List instead of a Seq [60447c62]
    + Made `Proc.command` return an immutable List instead of Array [925c1134]
    + Fixed failure to set up encoder/decoder in IO::Handle via
        `.encoding` call in certain cases/encodings [86846ac5]
    + Fixed several crashes and bugs involving meta assign operator [b9b0838d]
    + Fixed `is required($reason)` [7c349b7e]
    + Swapped `QuantHash`.hash/Hash return values [76298204]
    + Fixed `Map.WHICH` to reflect subclasses correctly [199d276b]
    + Fixed problem in concatenation of 2 `Junction`s [4ef8433a]
    + Fixed `Test`'s `diag` to no longer die on `Junction`s [5ec2c96e]
    + Fixed `.comb` on allomorphs with leading 0's [f8d6a3f4][72ccd432]
    + Fixed roundtrippability of `QuantHash`es [ddf496c7][84f60ada]
    + Fixed sanity check in `BagHash` wrt to assignment of big int values [fd779109]
    + Fixed `Range.roll(*)`/`roll(N)`/`pick(N)` with regards to big ints [b30800c8]
    + Made sure that onlystar Routines cannot be optimized away when wrapped [434ede49][1188f801]
    + Fixed .assuming on subs with slurpies [93a8ec66]
    + Made .perl of `(|)` signature a bit more idiomatic [24467ed6]
    + Made internal safely_stringify routine safer [0e2a7d93]
    + Fixed coping with failures to open a directory in internal DIR-RECURSE sub [e9351cba]
    + Fixed preservation of newlines in pod blocks [c6433838]
    + Fixed crash when doing EVAL :lang<Perl5> from multiple threads [66683080]
    + Fixed potential race condition in EVAL [80bbfbb3]
    + Fixed &prompt to convert numeric data to allomorphs [38d7f2a0][0275ea29][07b032d0]
    + Fixed Cool consistency in arguments of &round [e547811a]
    + Many fixes and improvements to the contributors.p6 script [7a87b7f5][8fee8d48]
        [c5cfbc64][f6c8159d][1197c3f6][ade83c86]
    + Added some missing `is rw` [6caf86be][832ccd81]
    + Fixed IO::Handle.encoding to check if$!decoder was set up [edf81bfe]
    + Make it impossible to assign to a Map [fffe89c5]
    + Gave PseudoStash its own non-value based .WHICH [bb5db6a8]
    + Fixed `loop` to always return Nil [aff96bae]
    + Make an uncomposed class type-check against roles that have been added
    + Fixed a ThreadPoolScheduler memory leak whereby certain usage
        patterns caused it to build up an ever-deeper call stack, due
        to continuation mis-use [bf514c15]
    + [6.d] Reserved `:sym` colonpair on names of routines [a68784a6]
TODO WRONG COMMIT    + Fixed Proc to get correct exitstatus and signal values from Proc::Async [51e41da8]
    + Fixed misscoping of blocks in whatever curries [85495890]
    + Made it possible to use Array:: as a top level namespace in modules [a71e370b]
    + Fixed Distribution::Resource.^mro to not error [bb46381a]
    + [6.d] Set $*ARGFILES to $*IN inside sub MAIN [84d45f07]
    + [6.d] Default `num` to 0e0 [f045042d]
    + Made Rationals fully-immutable [5c429e4e]
    + Fixed problem in QuantHash.ACCEPTS [712d0f0f]
    + Slightly changed semantics of (+), (-), (&), (.), (^), (|) on QuantHashes
        [3a6c1197][b826a07a][42595c27][f1693f26][64ab7179][8cedbbd1]
    + Fixed wrong math with largish Ints [fec1bd74][8e2c70fa][342c5a9c]
    + Fixed crash with attr + submethod TWEAK [d09756ae]
    + Removed sig from Routine.perl if it is empty [546d08c1]
    + Gave Routine its own .gist [6ad50d79]
    + Made sure "my ($a,$b)" does not have any runtime effect [90ef3061]
    + Prevented REPL from writing to filehandle when opening a file [07d00db1]
    + Fixed a couple of thinkos in Map.STORE [6587bf75]
    + Fixed Unicode Regional Indicators [80a7cff6]
    + Normalized the path portion of repo specs [aae0827f]
    + Gave Blob.subbuf the same feature set as Str.substr [26b49169]
    + Added support for Buf.subbuf(x,Any) [22f779a8]
    + Gave native arrays their own ACCEPTS [9726e644][6a481323]
    + Gave Buf/Blob their own ACCEPTS [9531455d]
    + Made `Routine.perl` more verbose / precise [d6c161ba]
    + Fixed occasional crashes in deprecation location handling code [0979b775]
    + Various improvements to produced messages [7a7e5e96][1956df25]
        [21eb168c][08b449e1][e2e42181][9a45b2b8][d60be5e4][b5e92a55]
        [2c7692fc][e2bbe3f0][35fec8e0][e9e8cd55][2e90c660][03574546]
        [4494a249][ef61ce32]
  + Additions:
    + Added enforcement of type constraints on constants [1dea3034]
    + Improved auto-coercion of values to `@`- and `%`-sigilled constants
      (the `%`- one requires use of `v6.d.PREVIEW` pragma) [1dea3034]
    + Added `X::ParametricConstant` exception [b6cd6122]
    + Added a warning on definition of anon sub in `sink` context [d6c05395][08a54212]
    + Exposed host and port of IO::Async::Socket.listen via the Tap [cb2ea932][2d16e12c]
    + Added ability to mixin roles on attributes, aka `has %.a does Foo` [3158ae7e]
    + Added proper handling of pod =defn block (and specced =defn) [6e8ca327]
    + Added Callable indexing candidate for CArray [541922a0][68ebe71e][2a803a39]
    + Added QuantHash.Setty|Baggy|Mixy coercer methods [3d9ea6eb][76e5f9c8]
  + Removals:
    + Use of syntax for parameterized constants now throws (such
      constrains were never enforced) [1dea3034]
    + Removed unspecced/used pre-6.c jvm modules [e6c5e859]
    + Removed unused Universal role [2670236f]
    + Renamed IO::Handle.*-internal methods to their final names [03d79975]
  + Build system:
    + Bumped JVM memory limit to survive setting build [80dca6b7][8feb13cd]
    + Added passing of --execname to nqp so that nqp::execname() works [359ac12d]
  + Efficiency:
    + Made nested meta assign operators 3.9x as fast [b9b0838d]
    + Made `Map` initialization logic 1.5x-4x as fast [6850a64f][ae6058ce][9f524d0a][8f090821][ee800ada]
    + Made `Map.WHICH` about 8x as fast [ac2fa03b]
    + Made initialization of native `int` array from a `Range` about 1.7x as fast [5682ee1f]
    + Made native `int` array `.sum` between 1.2x and 35x faster [88e913b6]
    + Made `Int != Int` about 4x as fast [b236faec]
    + Marked `set()`, `bag()` and `mix()` as `is pure` [c37c3b59]
    + Made `.first()` and `:first(:end)` (without other parameters) about 2x as fast [e6e9daf1]
    + Optimized `for N..M {` where `N` or `M` are `my constant \foo = 42` [c6033401]
    + Made subbuf up to 8.5x as fast [4e56ce95]
    + Made @a[1,3] with literal indices 5.6x as fast [67a528f0][c1044bce][1978a2fc][a3a87125]
    + Made .? 1.5x as fast by using a spesh plugin [708c1326][a167e6cc]

    + Many low level and other improvements [bd0a1f8b][aedf41ae][4f0b585c]
        [6d271667][d3c5381b][8c0d9de8][5e5c7870][c4076b70][bfe69474][3f832108]
        [397263e3][a7e3dce3][ea9cf08f][bdb9193a][593611ec][9ab3ad27][04b86ae0]
        [1e825793][bfd9ee4e][3b40b1c7][40d19c75][a3c12486][a2208b0d][92026f54]
        [35528c6c][52f1b89d][e9e89f88][ca2360a4][ebc6b124][27a7e9bb][4f4fb613]
        [5b985f93][a30ae153][163e7759][beae9686][d1c755af][bff1bb83][7885f357]
        [523ffae8][8d652761][59faed1d][5a6af277][0baeec02][d0aab741][05d7c39b]
        [1b3dd35e][fa073679][ae25c4b0][8a76c00c][abfa1b15][38d046fa][980f692c]
        [4766536b][8607f682][656b763d][0b1e6d54][99f7f4cc][1f65bf24][37c7e6e5]
        [90f678f3][fe5c8d49][fa73bb48][db96cab3][f8be2a2d][bf9ab42e][a41c37c8]
        [fd6164a1][9a5c538f][c60a347f][5559f4c9][ec7de841][8d8c755b][0b3fc077]
        [574212ab][2b2f568a][66aa6892][06073c5b][34468f11]

      More specifically:
      + Refactor Scalar and numerous container operations, resulting in Scalar being
        one attribute smaller and paving the way for a range of new optimizations
      + As part of the Scalar changes, also extensively refactor auto-vivification
        to be cheaper and more optimizable
      + Implement specializer plugin for type-check elimination for assignments
      + Refactor the way return value handling is done, to generate a shorter code
        sequence
      + Improve the code generated for signature binding so as not to repeatedly
        decontainerize passed values, but rather to only do this once
      + Avoid a number of exceptions that could be thrown and caught in the optimizer,
        for a small performance win
      + Avoid a number of situations where parts of the compiler were repossessed for
        serialization purposes, resulting in smaller precompilation output
      + Tune Map and Hash for better lookup and assignment performance, as well as
        more compact code in numerous other operations; this made it possible for
        single-element hash access to be fully inlined
      + Tune Array.AT-POS to enable it to be fully inlined
      + Tune Array.ASSIGN-POS to do less work
      + Improve `p6bindattrinvres` code-gen quality, which is a slight improvement
        for the many places in CORE.setting that use it
      + Make sure references to the Scalar type-objects compile into a constant, not
        a lexical lookup

    + Made the `for ^100` loop optimization about 2% faster [f43f118a]
        [7043559b][d69fd2f3][9b07e7bf]
    + Made Rational reduction 43% faster [3d10a7f1]
    + Made argless Rational.round 4.7x faster [097826ef]
    + Optimized/fixed Rational.new [db66a138]
    + Made infix:<**>(Rational, Int) more than 10x as fast [d1729da2][f9963bbf]
    + Made my @a = $string.comb about 25% faster [df5d82e8]
    + Streamlined Buf.subbuf a bit more (up to 2.5x as fast) [cd43c4f1][a50c0492]
    + Micro-opt method LANG (~2.2x faster) [a6edf511]
    + Simplified a lot of internal code [6e661e9e][0f1b36a7][bc2ca535]
        [36d37cbc][81a5e4ba][9e71c22d][4da2f607][0601c43c][4eaff452]
        [12bd328b][f0b705cd][9327f95b][934c3f9d][eee77141][1070fa0c]
        [36841543][81bcc540][fc865a9a][7f1e41dd]
    + Optimized interpolation (up to 2x as fast) [3ae97e5f]
    + Moved the Any ~ Any candidate to Str.pm6 [45df171a]
    + Reduced the number of nqp::getattr calls [327cae7c]
    + Other minor perf improvements [8f807fc4][ecd899c9]
  + Internal:
    + Implemented `Perl6::World.lang-ver-before` for easier language version check [4dcf5929]
    + `PseudoStash` "pseudoers" hash is now a native hash [8a8ce95e]
    + Simplified `Hash` → `Map` coercion [c567af73]
    + Added "in sink context" only once [6c62be62]
    + Removed `Set`, `Bag`, `Mix` `.clone` special casing [7865bfa6]
    + Various `Range` internal changes [6ad096c8][806752fb]
    + Made `infix:<!=>` for `Ints` consistent with the other infix operators [46e7640f]
    + Tightened up some `trait_mod:<is>` signatures [f6209d73]
    + Renamed nqp::getstrfromname to nqp::strfromname [4522132d]
    + Updated makeUNIPROP.pl6 with Unicode 10 property names [2ff46764]
    + Removed propname->propname mapping from Cool.pm6 [a9e844a8]
    + Turned p6reprname into a desugar [07cfbeb2]
    + Use + prefer full namespace for builder identifier [0249afc2]


<br><br><br><br><br><br>
----
----
----
----
----
----
----
----
----
----
----
----
  + Deliberately not logged (IGNORE&DELETE):
    + [fadc2563][0a32c621][ecbf44fb][f8f4ae31][c2db40b7][9dce6331][db5cc063][032c6c0b][321306a2][4b0f3985][587cd4f9][2177ee23][23045bc8][4dcf5929][b36f54b4][4854c05c][dd0cea31][1ad34320][9abc1021][7848cdb4][5a9168e7][f830bf34][5a4c95e7][ea161384][e4e753b0][2a414aee][105f4db3][e0e221d4][b5a74398][3cbf25e0][ee44d4b4][72c8cf68][0ef7109e][2138197b][2a16dd42][c49a6ed1][2871cd9e][40bf22e9][6698b12e][ff2bc114][304239d7][3ed20db2][eb986467][82866b72][4bdb9787][b109541c][55b2e32b][2f8074be][058addf1][c441d8d8][8fa99414][68ed6f2d][44ae3789][eb6656b8][612d071b][3905ac0b][83b4c8dc][be786857][49363d69][2e5912c0][c65c8fa8][9d1e624a][b7379a80][d77a51de][3c8c6006][1ab07c77][c4bb1b19][6e8ca327][85050ac2][7c08ba74][a2c34504][dc68b932][eb8f608e][1b4b73fa][e23e2f68][0721bfa7][64bdb3dd][54368f1f][513577c3][b659a9c2][5cf0afce][bfa8d37e][20b1756a][a847abe5][f9743ad8][e6d6f248][c47e3681][ea84a465][28df1bb0][74ea72e7][36890f17][11e7b3cc][3c93f3fa][229fa2c1][c2446b03][7dfc6023][ee9314d0][0990945d][4f027ff6][ea387a12][2d85f8a1][a6df35af][651c4750][0ac42761][eb8c5f5c][e0a27ce3][1cd654a2][d021af23][a9c44f49][681ab712][c3e1ec0b][d8d51d0d][7c75ab8e][b7190f64][8abd6c40][927945da][9800902a][ae9a3628][9246b035][b5892dd8][b6cc7168][16b69fee][72831b91][0ec4f5f2][29dc1952][ff8d8d82][75192f2d][b213fbe1][7d9ca4fa][a5ab50d6][4ee71ece][9e752718][62f7c378][729edb4a][1f27a19b][c9780503][bb6a6f80][45080856][f9236702][38de1e51][2999d4fc][01dac1e2][d4d82895][3cfa77ac][f8b79306][b308db24][677f23fb][09f5d0b6][a1f544ad][e93032a9][e5568aa5][8b106374][498be29f][d9be6e1d][d168ceff][9b5dec93][a2933ac1][c6a1536d][3cc00e05][141ec68d][62cb070d][7b1d16fe][f121de3a][3b2e9dd6][f8713290][79d7c4be][8e4a01ee][ce5a0113][3301ddb1][d8d23e30][9cc81283][1bf08612][5ab2906c][6247bc5d][a50597bd][b0ba1eae][1ebf7db2][1c2d9d88][2232dc35][140ee345][4cac2551][e8df0ece][0ab62894][d0a8a7af][4a44dcd5][f965e26a][558fa31e][562f60c2][0ec0de6a][cc2291e2][3bc19b16][4195ea57][7710d761][fd6f512b][5b1bf7aa][8f061f47][b621e0ce][f7b891da][47a5ae4c][5437326f][268ce3cb][5ee9afae][543b54c2][6f897b6b][f7c53f6b][8b53e55c][f4f8cbb4][3117cfd9][9cd0e9f2][7d598988][5262301f][c0f713b2][37a30ab9][cf10780d]