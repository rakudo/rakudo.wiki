**⚠ Feel free to edit this page.**

New in 2021.07:

  + Additions:
    + Make `cmp` routine work properly on `Iterator`, `Seq`, `Uni`, native arrays and empty `List`s [efb3116a][f3ff0621][76714ca4][39ba8884]
    + Implement `last` and `next` with a value [402ea056][2542a0ac]
    + Properly support nearly all HTML5 entities in Pod `E<>` formatting code [910179d7]
    + Allow `Ctrl-C` to stop entry in REPL  [cf7b4f18]
    + Add `⩶` and `⩵` as Unicode synonyms for `===` and `==` [eab780f3]
  + Deprecations:
  + Build System:
  + Changes:
  + Efficiency:
    + Optimize calls to `map` [a8f144cc]
    + Make `List cmp List` about 25% faster [50bd1717]
   Micro-optimize levenshtein sub used to suggest alternatives in error messages [da0f561c]
  + Fixes:
    + Clean up sockets created by `IO::Socket::INET.new` on error [bee5c7af][271f17b0]
    + Fix freezes caused by concurrently produced iterators [8eae05b9][2d396ae7][6e66c2e5][24b0df8a]
    + Fix `unimatch` for non-base properties [0a1256af]
  + Internal:
    + Implement support for `moar::hllincludes` config variable [a96bfdc2][552f2810]
    + Fix binary release `set-env.*` scripts with space in path [a4a46e3c]
    + `Rakudo::Iterator::UnendingValue` no longer a `PredictiveIterator` [917d674b]
    + Separate `Rakudo::Iterator::IntRange` into two classes [03aef65c]
    + `PredictiveIterator` provides own `push-until-lazy` [7cf3927d]


<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Other: [1f0122ef][d6dc3e0e][f7e9b92d][944fc149][96a1c494][14f2f05f][afab892d]
    + Minor: 
    + Bumps: [853dc393][8f6e41ea]
    + Merge Commits: [cd017062][eab5fcd0][37dd25f6][772711ad][ad94ef1d][27929357][6b186020]
    + Reverts: [06ae4cf4][af50f628][dba9f56a]