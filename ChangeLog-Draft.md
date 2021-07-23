**⚠ Feel free to edit this page.**

New in 2021.07:

  + Additions:
    + Make `cmp` routine work properly on `Iterator`, `Seq`, `Uni`, native arrays and empty `List`s
      [efb3116a][f3ff0621][76714ca4][39ba8884]
    + Add the `ACCEPTS(Uni)` method on `Uni` candidate [6b6459f3]
    + Implement `last` and `next` with a value for `6.e` language revision
      [402ea056][2542a0ac][a5d81353][0761d4b2][47ebc86c][a2faac4b]
      [e777fc4f][4f190875][21576423]
    + Properly support nearly all HTML5 entities in Pod `E<>` formatting code [910179d7]
    + Allow `Ctrl-C` to stop entry in REPL  [cf7b4f18]
    + Add `⩶` and `⩵` as Unicode synonyms for `===` and `==` [eab780f3]
  + Deprecations:
    + Deprecate the `status` method on `Proc` in place of `exitcode` and `signal` methods
      [249fdba2][2fd458cc]
  + Build System:
    + Tidy and improve cleanup rules [e771bd8a]
    + Support creating an MSI installer [4e93b84e]
  + Changes:
    + Allow `add` method on `IO::Path` to take multiple values (e.g. `"foo".IO.add(<bar baz>)`) [b4d33982]
  + Efficiency:
    + Optimize calls to `map` [a8f144cc][38626c68]
    + Optimize loops without phasers for one and two arguments case [265888ce]
    + Make for / map with 2+ arguments up to 2x as fast [4c417f31][4f5fb9e6][bfa6b295]
    + Make `List cmp List` about 25% faster [50bd1717]
    + Reduce overhead of loops with phasers by at least 5% [5ecc8308][7a1b729b]
    + Make the `grep(Callable)` method about 3% faster [52ffc125][bb09bbb8][71f6bada]
  + Fixes:
    + Fix `rakuw.exe` to be a non-console app [57885f66]
    + Fix CURI probing and installation edge case issue on Windows [2839cef6][d668d992]
    + Clean up sockets created by `IO::Socket::INET.new` on error [bee5c7af][271f17b0]
    + Fix freezes caused by concurrently produced iterators
      [8eae05b9][2d396ae7][6e66c2e5][24b0df8a]
    + Fix `unimatch` for non-base properties [0a1256af]
  + Internal:
    + Implement support for `moar::hllincludes` config variable [a96bfdc2][552f2810]
    + Fix binary release `set-env.*` scripts with space in path [a4a46e3c]
    + `Rakudo::Iterator::UnendingValue` no longer a `PredictiveIterator` [917d674b]
    + Separate `Rakudo::Iterator::IntRange` into two classes [03aef65c]
    + `PredictiveIterator` provides own `push-until-lazy` [7cf3927d]
    + Various internal fixes and improvements
      [5976e30e][bdc5092f][1bd0411c][f2959ad5][ddc7c9ff][9c69b7d5]
      [941349d0][eae82f09][2efe4302][7f5f60e8][22f78f4e][9bf1e1c2]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Other: [1f0122ef][d6dc3e0e][f7e9b92d][944fc149][96a1c494][14f2f05f][afab892d]
    + Minor: [64b38ba3]
    + Bumps: [853dc393][8f6e41ea][2bf59702][f4b4bc1d][ac92caa8]
    + Merge Commits: [cd017062][eab5fcd0][37dd25f6][772711ad][ad94ef1d][27929357][6b186020][2a13c31b][3f5271bc][1e6d93c2][68b08a35][798878cd][6eea2621][f1959972][694a36ec]
    + Reverts: [06ae4cf4][af50f628][dba9f56a][6928d208][a124df83][a3b79397][1ed28638][6dbe45ee][d8281722][271b64f0][b0caab5b]