**⚠ Feel free to edit this page.**

New in 2021.04:

  + Additions:
    + Make methods `keys`, `values`, `kv`, `pairs`, `antipairs`, `invert` work on `Enum`
      [3a112938][615030d2]
    + Make `uniname` method work on all `Cool` values such as `Num` or `Match` [31331a28]
    + Add the `user` and `group` methods to `IO::Path` [2fa6413b]
    + Add new methods `day-fraction`, `modified-julian-date` and `julian-date` to `DataTime` [6841ed5e]
  + Deprecations:
    + The NQP operators `time_i` and `time_n` were deprecated in favor of `time` which
      returns integer nanoseconds since the epoch [b6448c7e][acaef290][c1f341cc]
  + Removals:

  + Build System:
    * Properly handle signals (e.g. out of memory) during build phase
      and provide a more informative output [03854ed7]
  + Changes:
    + Calling `ord` method on `Str:U` now throws an exception
      instead of silently returning `Nil` [92dc60b7]
    + The subroutine `subtest` from the `Test` module now outputs a test header
      as a comment `Subtest` with an optional description provided [a7c57a01]
  + Efficiency:
    * Make `now` ~38x faster [0665851]
    + Make `Str.wordcase` about 5x as fast [5d058ea8]
    + Make `Str.uniparse` about 10% faster [9cc65028]
    + Make the `lines` and `words` subroutines up to 20x as fast [b954ef94]
    + Make `my %h is QuantHash = ...`  about 5x as fast [ec73d6c9]
    + Make `Int.unival` and `Str.unival` faster [fb19daa7][bcfa5489][504c89a9]
    + Make `Str.ords` up to 2x as fast [74e449ec]
    + Make `List.sum` faster [18c4c5d4][8f4db8b6]
    + Make `Any.sum` about 40% faster and check for laziness [07aa4aea]
    + Make `chrs` method faster for native int arrays [f75957dd]
    + Make `uninames` method about 2x as fast [d14dda68]
    + Micro-optimization of a for loop construct [23036f1d]
    + Micro-optimization of startup [9ec3a128]
  + Fixes:
    + Fix and edge case of sub-signature handling, making `say :([]) eqv :(@);`
      properly result in `False` [41fd1d9f]
    + [JVM] Properly show name of a subset in the error message
      of `X::TypeCheck::Binding::Parameter` [b4367a8f]
    + [JVM] Fix `Bag` objects behavior regression [dc50951e]
    + Make signal handler setup synchronous to avoid race conditions [2d1f4904]
    + Fix a potential issue on subclassing from NQP classes or consuming NQP roles [5959a21c]
    + Fix a potential issue during inlining [c0d7464a]
    + 
  + Internal:
    * Disable superseded CIs: Travis, AppVeyor and CircleCI [d272f4fd]
    + Remove two five-year-old compatibility wrappers [1e94845b]
    + Relax lots of Cool subs access checks [c993e33b]
    + Split history `src/core.c/Cool.pm6` to `src/core.c/unicodey.pm6`
      [0156f521][2d615fcc][4a9098ae][082800c4]
    + Re-organize Unicode related files [2d5e81b1][9f73552a][009d90b8] [069c0b20]
      [9d7279d5][2251b70c][dc74f081]
    + Introduce a new private method `!lazy` on `List` [d99bd6b8]
    + Introduce `throw-iterator-cannot-be-lazy` and `fail-iterator-cannot-be-lazy`
      internal helper methods [8e56c8c8][6e5d742e][e592277f][d3c4ff30][057620c9]
      [2cd963de][ec3c7bba][190dc553][28b2a953][3c178036][b1880263][b7b6230d]
      [db778174][fe133c2b][9d1b4821][71960b16]
    + Introduce `throw-iterator-cannot-be-empty` and `fail-iterator-cannot-be-empty`
      internal helper methods [ac9f40d8]
    + Abstract `unival` logic into separate class [504c89a9]
    + Various smaller fixes and improvements [f0a345df][2a972b24][6d03c78b]
      [8668474d][e191266f][b0910d5b][bc8a0997]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Other: [fc359927][932685f5]
    + Minor: [b20d4d88][2562d574]
    + Bumps: [580ee974][195e4461][fe0c2daa][80d2034e]
    + Merge Commits: [76022f6f][2c7acb74][bccb2ce2][b21a0c37][11ba67d4][e8b9e040][6d27bf65][776f1a62][71d31a61][06658515][8fc4cb56]
    + Reverts: [23b0bed8][ea102883]