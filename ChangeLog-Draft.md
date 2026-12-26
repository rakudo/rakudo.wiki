New in 2026.12

## Release Announcement

The 2026.12 of the Rakudo compiler marks the first Rakudo release **without** the legacy backend of the original Rakudo implementation.  This also makes the use of the `RAKUDO_RAKUAST` environment variable meaningless: the new RakuAST backend is the only implementation of the Rakudo bootstrap available.

It is the intention that the March 2027 release will be the Rakudo release that makes the 6.e language level the default.

## Commit listing

_Actual commits for changelog - combine where possible. Actual commit IDs will be removed in the announcement, will stay in the Changelog_
 
+ Improvements:
  + Make `OperatorProperties` class fully functional, introduce `Operator` class for operators [9ad9ffc2]
  + Respect `XDG_DATA_HOME` env var for `CompUnit` repositories [0e26b769]
  + Make float to string conversions faster on MoarVM [efa3a509]
  + `Cancellation.new` defaults to empty `async_handles` argument [a9bb12e4]
  + Micro-optimization in `Array`'s `Todo` iterator [674625d8]
  + Micro-optimization in `NativeCall` by using pre-increment instead of post-increment [b71e0073]
  + Simplify some container/attribute logic [b0be8005]
  + Nano-optimization of Rakudo startup (about 20K nsecs) [ef04d4a1]

+ Removals:
  + Remove the legacy backend [428aace2][152a229a]

+ Additions:
  + Add `QAST::Children.elems` method [ac36b306]
  + Add `Str.(r)index(@needles, $pos)` variants [73735165]
  + Add support for `RAKUDO_OPTIMIZE_DEBUG` env var to show result of any static optimizations [4b0d5f46]

+ Fixes:
  + Fix problem with `return` and `List.join` [850ad931]
  + Fix problem with negative values raised to negative powers [8f711b1f]
  + Fix problem with `Seq.rotate(0)` consuming the `Seq` [e619b4d6]
  + Fix internal error on `use variables :D` [342a1cbb]
  + Properly containerize elements in result of `Array.splice` [fed6699e]
  + Don't mention use of deprecated `PERL6LIB` if `RAKULIB` is also used [c26f6f42]
  + Fix pointer overflow issue on MoarVM [c66fcecb]
  + Properly close bound STDIN on MoarVM [8e36510f]
  + Keep a pending suspend request when GC collection ends in MoarVM [4c816807]
  + Fix issues with VMarrays in MoarVM [703a86c4][e9d316dc][dc63ee27]
  + Fix Unicode normalization issue on MoarVM [4c205cc1]
  + Fix issue with re-compiling Rakudo when Raku programs are running [66a03eea]
  + Fix typos in IN-MEMORIAM.md [a8d2fd00]
  + Fix grammar in error message [5b93ca80]
  + Fix IRC log link in CONTRIBUTING.md [e3613c0d]

+ Internal:
  + No longer include doc changes in CI runs [651c1633]
  + Remove unneeded augment of `Sub` class [f641fb05]
  + Fix zmij config [09d91cf2]
  + Update mimalloc version used [aab2218f]
  + Show stagestats for all NQP builds [a84c84a7]
  + Use more modern Windows versions in CI [cbbffcce]
  + Internal documentation fixes [d1c87609][14af94dc]
  + Streamlining RakuAST bootstrap [41bbc8d3][4c95045e][300e99da][35772a89][a19acbdb][692f91f0]
[0bdd8ac0][51785979][2a031a15][01a5a22e][ee2b82c6][ea37c3fb][ef87063b][91d67ba4][be952dd4][d8bf324a][146d3a6d][5763c3d8][052e8632][1242acc7][5d6e6c17][11304a2f][4602d176][2b201771][6aff1ac2][437f7a13][359d713a][9a168b35][d3d7df60][8e33eea9][3162953c][c1e80205][660e68fb][2cfb496f][5877ff8c][c83fa83d][68fb96f1][499f8768][dcb67d61][f50d4d3f][379acb2a][a65e2908][95aff88c][975d7dc5][d2bcf8e6][1678f351][c404adc2][810dd6cc][52371882][2b41c1ac][32c51c00][136ee1d8][db18dda7][548b8dbd][ab7fac2b][92c7bb36][644193e7][6608c84d][b3c723aa][a0030bdb][936fddc4][ac5fe0c7][bb15fd5b][c8133577][436c4d4b][e92b20b6][c6e04ff0][5ab93c0b][1779202f][785b9641][aa123795][9f16f935]
[13f8f4af][d699b078][65a8daa0][96823fbd][a4f00dea][675cb016][c1558c17][c5c3510a][20be0972][3e09dd79][4ed37d3f][e24f4415][99dfa773][3871e2c4][a0c064c0][c543d140][f5376804][7671a9fa][d1a6e6c0][1f8b3f69][b14b9e08][f8b07e4a]
[e088b485][a77321b7][b36445f5][63f73050][d1e505ac][7c9fbbf5][7b315206][43029e8c][0283d4d5][d6a15fd9][863687ed][06c36c12][0858e241][376a3327][97fcd35c][02cb86e0][a447bf3f][e152ad2e][f97975d2][7bb31faf][f2696e1e][8778ca96][5fcf85ae][9fcb1575][7e018814][40afd487][a5cc5de9][dc202bb5][f962b36a][15910bd7][80b7f8c1][e6bba453][696b1f8d][a9587bfc][e3211954][6bbd47c3][672cd7b1][0dd4e36c][0ee01e32][10ec4869][a248d5ae][faa59c84][0a17ce72][38e11223][ee2bcde5][f152093d][ea1476ad][694f7c76][e2451828][c9dc3972][27b04033][ff5feb34][81b8d276][8370a915][a838d893][61254191][b45b7577][48ef45bc][85f2e8b3][9d5decd0][333fa05c][591b87ff][8b75df02][a1f253cc][5e11573a][075fe635][104f23c6][069d9ccc][356fb0e8][dba6ed80][8694042f][43f0a671][81e2b7ad][fdde5592][34bc64f4][aae4eba2][5cff7d5c][363cd4b4][08d51e52][d07e2020][94ccd4d2][12c606f3][c788227f][f1b66033][a6c49462][c11d2495][558dd6f2][6dae5d1b][165c70c1][59958769][727d04c5][ee3a5f71][f0ead3b5][d9fa393e][0b53bd95][1fab1357][a364d455][2e48cbdd][54195944][7d1dac68][fb82075b][0f48286d][c9c331ac]


+ IGNORE&DELETE: [323d701d][2e80bfb0][73a1d9df][705b7213][34c38b3d][2f48103e][d3e80045][9d49d811][862cff73][38460aec][d8262654][95aa98b1][bac79ca1][4a08d674]




