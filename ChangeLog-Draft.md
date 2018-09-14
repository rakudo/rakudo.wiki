**⚠ Feel free to edit this page.**

New in 2018.09:

  + SPECIAL NOTES:
    + …
  + Security:
    + …
  + Deprecations:
    + …
  + Fixes:
    + Make error on reading from closed handle just return `Nil` (if exhausted) [d419a31]
    + Make error on `chr(N)` where N is too large (almost) same regardless of size of N [c8db35e]
    + `.Array` on shaped arrays now returns a proper `Array` instead of dying [efbd58c]
    + Fixed `.keys` on one-dimensional native shaped arrays [5a9105a]
    + Make `Parameter.twigil` also work on dynamic Parameters like in: `:($*a)` [39f2d68]
  + Additions:
    + A `PredictiveIterator` role for `Iterator`s that can determine how many values can still be
      generated, without actually generating them [3ffacb9] [5cbbcc6] [842d4b3] [78ae902] [000ac81]
      [c2c9df1] [cdf6530] [ad64c75] [eefbe6e] [da663af] [e717e21] [ca5825b]
    + Add `use isms <C++>` and make `use isms` assume all available "isms" (now 'Perl5' and 'C++')
      [57f8927] [c6c2b6c] [528def4]
  + Removals:
    + …
  + Build system:
    + …
  + Efficiency:
    + Make `Str.chop(N)` about 5x as fast [07089e8]
    + Make `Str.words` about 3x as fast [b8f37bf]
    + Make `Str.lines` about 2x as fast [3dd09be]
    + Make `Str.(r)index(needle,pos)` about 20% faster [5d1d792]
    + Make `IO::Handle.lines` about 20% faster [874ec00] [d198c1b]
    + Make `IO::Path.lines` about 10% faster [1905838]
    + Improve `.elems` and `.Bool` on `Seq` by adding `count-only`/`bool-only` methods [8905575] [86468e1e] [070780e]
      [64ddaca] [9738dfb] [d1e80df] [9ff1736] [b1c645e] [bd83206] [708ff62] [5f3c2bf] [2a011a0] [faed3a9] [e73e3ec]
      [78bebc7] [d970c2b] [f5ebad9]
  + Internal:
    + Streamline quoted words handling [9295116] [ae739ad]
    + Update `Iterator` documentation [3b61d4f]
    + Simplify `Map.kv` iterator [6977973]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + …