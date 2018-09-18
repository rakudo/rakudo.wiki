**⚠ Feel free to edit this page.**

New in 2018.09:

  + SPECIAL NOTES:
    + …
  + Security:
    + …
  + Deprecations:
    + …
  + Fixes:
    + Make error on reading from closed handle just return `Nil` (if exhausted) [d419a313]
    + Make error on `chr(N)` where N is too large (almost) same regardless of size of N [c8db35e3]
    + `.Array` on shaped arrays now returns a proper `Array` instead of dying [efbd58c8]
    + Fixed `.keys` on one-dimensional native shaped arrays [5a9105ae]
    + Make `Parameter.twigil` also work on dynamic Parameters like in: `:($*a)` [39f2d68a]
  + Additions:
    + A `PredictiveIterator` role for `Iterator`s that can determine how many values can still be
      generated, without actually generating them [3ffacb9f] [5cbbcc6e] [842d4b32] [78ae9028] [000ac81e]
      [c2c9df1c] [cdf65305] [ad64c757] [eefbe6e1] [da663afd] [e717e21b] [ca5825b4]
    + Add `use isms <C++>` and make `use isms` assume all available "isms" (now 'Perl5' and 'C++')
      [57f89278] [c6c2b6c4] [528def48]
  + Removals:
    + …
  + Build system:
    + …
  + Efficiency:
    + Make `Str.chop(N)` about 5x as fast [07089e89]
    + Make `Str.words` about 3x as fast [b8f37bfc]
    + Make `Str.lines` about 2x as fast [3dd09be3]
    + Make `Str.(r)index(needle,pos)` about 20% faster [5d1d792a]
    + Make `IO::Handle.lines` about 20% faster [874ec002] [d198c1b7]
    + Make `IO::Path.lines` about 10% faster [1905838c]
    + Improve `.elems` and `.Bool` on `Seq` by adding `count-only`/`bool-only` methods [89055755] [86468e1e] [070780e0]
      [64ddacab] [9738dfbf] [d1e80dfe] [9ff17367] [b1c645ed] [bd832061] [708ff624] [5f3c2bfc] [2a011a0e] [faed3a9c] [e73e3ecc]
      [78bebc7a] [d970c2b3] [f5ebad98]
  + Internal:
    + Streamline quoted words handling [92951168] [ae739adf]
    + Update `Iterator` documentation [3b61d4f2]
    + Simplify `Map.kv` iterator [6977973d]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + …
