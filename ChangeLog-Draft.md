**⚠ Feel free to edit this page.**

New in 2021.04:

  + Additions:
    + Make methods `keys`, `values`, `kv`, `pairs`, `antipairs`, `invert` work on `Enum`
      [3a112938][615030d2]
    + Add the `user` and `group` methods to `IO::Path` [2fa6413b]
  + Removals:

  + Build System:
    * Handle signals (e.g. out of memory) on Unixes more gracefully. [71d31a61]

  + Changes:

  + Efficiency:
    * Make `now` ~38x faster [0665851]
    + Make `Str.wordcase` about 5x as fast [5d058ea8]
    + Make `Str.uniparse` about 10% faster [9cc65028]
    + Make the `lines` and `words` subroutines up to 20x as fast [b954ef94]

  + Fixes:
    + Fix and edge case of sub-signature handling, making `say :([]) eqv :(@);`
      properly result in `False` [41fd1d9f]
    + [JVM] Properly show name of a subset in the error message
      of `X::TypeCheck::Binding::Parameter` [b4367a8f]
    + Make signal handler setup synchronous to avoid race conditions [2d1f4904]
    + Fix a potential issue on subclassing from NQP classes or consuming NQP roles [5959a21c]
    + Fix a potential issue during inlining [c0d7464a]
  + Internal:
    * Disable superseded CIs: Travis, AppVeyor and CircleCI [d272f4fd]
    + Remove two five-year-old compatibility wrappers [1e94845b]
    + Relax lots of Cool subs access checks [c993e33b]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Other: [fc359927]
    + Minor: [b20d4d88][2562d574]
    + Bumps: [580ee974][195e4461][fe0c2daa]
    + Merge Commits: [76022f6f][2c7acb74][bccb2ce2][b21a0c37][11ba67d4][e8b9e040][6d27bf65][776f1a62]
    + Reverts: [23b0bed8][ea102883]