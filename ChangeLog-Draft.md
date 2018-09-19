**⚠ Feel free to edit this page.**

**TODO final fixes & rewording **

New in 2018.09:
  + Fixes:
    + Made error on reading from closed handle just return `Nil` (if exhausted) [d419a313]
    + Made error on `chr(N)` where N is too large (almost) same regardless of size of N [c8db35e3]
    + `.Array` on shaped arrays now returns a proper `Array` instead of dying [efbd58c8]
    + Fixed `.keys` on one-dimensional native shaped arrays [5a9105ae]
    + Made `Parameter.twigil` also work on dynamic Parameters like in: `:($*a)` [39f2d68a]
    + Allow prefix calls with .:< ... > on integer literals [ec366c30]
    + Fixed Regex.ACCEPTS: NDF does not set $/ [cf1df1d7]
    + Added support for all coloncircumfix in the form 42.:<-> [1835f280]
    + Made native arrays throw when storing lazy Seq [fc8c7f84][bb963a25]
    + Made Seq smartmatch Iterables ok [d3cac14e]
    + Allow emitting Mu [3f10e2d1][db3768e3]
    + Fixed a bug in the optimizer where to optimalization where
        improperly combining (js, jvm) [e436f4e5]
    + Actually set initialized flag after running p6init [54bd7ce8]
    + Made sure the decoder is detached when closing [b07874e0]
    + Standardized use of proto's on .STORE methods [ed9b48de]
    + Made sure X handles empty lists on RHS [6c93fde8]
  + Additions:
    + A `PredictiveIterator` role for `Iterator`s that can determine how
        many values can still be generated, without actually generating
        them [3ffacb9f][5cbbcc6e][842d4b32][78ae9028][000ac81e]
        [c2c9df1c][cdf65305][ad64c757][eefbe6e1][da663afd][e717e21b][ca5825b4]
    + Added `use isms <C++>` and make `use isms` assume all available
        "isms" (now 'Perl5' and 'C++') [57f89278][c6c2b6c4][528def48]
    + Partially implemented Pod '#' alias for %config :numbered [b4bf1660]
    + Added utf16 decodestream and fh write support [8fcebb86][e8a7564d][0bf909bb]
  + Efficiency:
    + Made `Str.chop(N)` about 5x as fast [07089e89]
    + Made `Str.words` about 3x as fast [b8f37bfc]
    + Made `Str.lines` about 2x as fast [3dd09be3]
    + Made `Str.(r)index(needle,pos)` about 20% faster [5d1d792a]
    + Made `IO::Handle.lines` about 20% faster [874ec002] [d198c1b7]
    + Made `IO::Path.lines` about 10% faster [1905838c]
    + Improved `.elems` and `.Bool` on `Seq` by adding
        `count-only`/`bool-only` methods [89055755][86468e1e][070780e0]
        [64ddacab][9738dfbf][d1e80dfe][9ff17367][b1c645ed][bd832061]
        [708ff624][5f3c2bfc][2a011a0e][faed3a9c][e73e3ecc][78bebc7a]
        [d970c2b3][f5ebad98]
  + Internal:
    + Streamlined quoted words handling [92951168][ae739adf]
    + Simplified `Map.kv` iterator [6977973d]
    + Moved some iterators from Range to R::Iterator [fcd45ff8]
    + Replaced use of p6bool by hllbool and hllboolfor [672196cd]
        [20feda70][170ffd40][7e69c640][f1f6825b][3272207a]
    + Removed obsolete p6settypes extop [de4e8225]
    + Removed EmptySeq [a4db33e7]


<br><br><br><br><br><br>
  + IGNORE&DELETE:
      [a949a161][c1e62f08][607ac154][fa4d3963][1937fe29][39db408a][6a6b0afb][df2783ca][8593a0e0][82755848][d08a4145][5af3c501][656b0730][9b297074][741ae6f4][bd8e50b4][be07f300][53e82c9a][85da7b20][d5960313][b1a07f09][0a45ffbc][3b61d4f2][fa4fccb1][76c1f22a][1f44d169][970fafc5][0f05d27c][174e728c][0a416dad][1c3b7248][fc23b197][2f85fa37][5b34f696][ca1124c8][da0a81e3][18a6968b][0a2d8321][213e3282]
