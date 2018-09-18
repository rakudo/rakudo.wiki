**⚠ Feel free to edit this page.**

**⚠ WIP, unfinished ⚠**

New in 2018.09:
  + Fixes:
    + Make error on reading from closed handle just return `Nil` (if exhausted) [d419a313]
    + Make error on `chr(N)` where N is too large (almost) same regardless of size of N [c8db35e3]
    + `.Array` on shaped arrays now returns a proper `Array` instead of dying [efbd58c8]
    + Fixed `.keys` on one-dimensional native shaped arrays [5a9105ae]
    + Make `Parameter.twigil` also work on dynamic Parameters like in: `:($*a)` [39f2d68a]

    + Allow prefix calls with .:< ... > on integer literals [ec366c30]

    + Fix Regex.ACCEPTS: NDF does not set $/ #2176 [cf1df1d7]
    + Add support for all coloncircumfix in the form 42.:<-> [1835f280]

    + Make native arrays throw when storing lazy Seq [fc8c7f84][bb963a25]

    + Make Seq smartmatch Iterables ok [d3cac14e]
    + Allow emitting Mu [3f10e2d1][db3768e3]
    + Fix a bug in the optimizer where to optimalization where improperly combining (js, jvm) [e436f4e5]
    + Actually set initialized flag after running p6init [54bd7ce8]
    + Make sure the decoder is detached when closing [b07874e0]
    + Standardize use of proto's on .STORE methods [ed9b48de]
    + Make sure X handles empty lists on RHS [6c93fde8]

  + Additions:
    + A `PredictiveIterator` role for `Iterator`s that can determine how many values can still be
      generated, without actually generating them [3ffacb9f] [5cbbcc6e] [842d4b32] [78ae9028] [000ac81e]
      [c2c9df1c] [cdf65305] [ad64c757] [eefbe6e1] [da663afd] [e717e21b] [ca5825b4]
    + Add `use isms <C++>` and make `use isms` assume all available "isms" (now 'Perl5' and 'C++')
      [57f89278] [c6c2b6c4] [528def48]
    + Partially implement Pod '#' alias for %config :numbered [b4bf1660]
    + Bump Moar/NQP to get utf16 decodestream and fh write support [8fcebb86]
    + Add utf16le and utf16be encoding formats [e8a7564d]
    + Bump NQP/MoarVM to get utf16le and utf16be encode support [0bf909bb]

  + Removals:
    + …
  + Build system:
    + …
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
    + Streamlined quoted words handling [92951168] [ae739adf]
    + Simplified `Map.kv` iterator [6977973d]
    + Moved some iterators from Range to R::Iterator [fcd45ff8]

    + Set true_value and false_value in hllconfig [672196cd]
    + Move up initialization of hllconfig to have hllbool available [20feda70]
    + Replace use of p6bool by hllbool and hllboolfor [170ffd40]
    + Remove p6bool extop [7e69c640]
    + Remove obsolete p6settypes extop [de4e8225]
    + Fix native array generator script for p6bool -> hllbool [f1f6825b]
    + Remove EmptySeq, in response to R#2281 [a4db33e7]


<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Rework Range.iterator [a949a161]
    + Restore the "AAS" .. "ABS" behaviour [c1e62f08]
    + Further remove chromatic's participation in Perl 6 [607ac154]
    + Remove unneeded .substr() candidates [fa4d3963]
    + Revert "Remove chromatic as release manager of 2009.12 release" [1937fe29]
    + Revert "Further remove chromatic's participation in Perl 6" [39db408a]
    + Merge pull request #2225 from ribbon-otter/issue2094 [6a6b0afb]
    + Merge branch 'master' into release-2018.08 [df2783ca]
    + Merge branch 'post-release-2018.08' [8593a0e0]
    + Unbreak the JVM build [82755848]
    + Merge pull request #2240 from jstuder-gh/native_array_throw_on_lazy [d08a4145]
    + Merge pull request #2232 from ryn1x/master [5af3c501]
    + Remove chromatic as release manager of 2009.12 release [656b0730]
    + Merge pull request #2253 from Kaiepi/bootstrap [9b297074]
    + Add APPENDICES/A02-some-day-maybe/concreteness.t to test files [741ae6f4]
    + Add APPENDICES/A01-limits/misc.t to list of test files [bd8e50b4]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [be07f300]
    + Add S32-io/other-stress.t to list of test files [53e82c9a]
    + At least document the methods that should be supplied [85da7b20]
    + Merge pull request #2277 from tbrowder/numalias [d5960313]
    + [v6.d REVIEW] Move IO::Handle.perl.EVAL test to rakudo suite [b1a07f09]
    + Add APPENDICES/A03-older-specs/01-misc.t to list of test files [0a45ffbc]
    + Updated `Iterator` documentation [3b61d4f2]


    + Don't close over anonymous classes in Rakudo::Iterator, part 2 [fa4fccb1]
    + Don't close over anonymous classes in Rakudo::Iterator, part 3 [76c1f22a]
    + Don't close over anonymous classes in BagHash [1f44d169]
    + Don't close over anonymous classes in C::U::Installation [970fafc5]
    + Prevent confusion with Iterator role [0f05d27c]
    + Don't close over anonymous classes in native shaped arrays [174e728c]
    + Don't close over anonymous classes in native 1dimensional shaped arrays [0a416dad]
    + Do away with the awaiterator [1c3b7248]

    + Bump NQP to get the latest goodies [fc23b197]
    + Bump NQP to get new MoarVM template compiler [2f85fa37]
    + Bump NQP to get the latest MoarVM goodies [5b34f696]
    + Bump NQP to get latest MoarVM goodies [ca1124c8]
    + Bump NQP to get the fix for Inline::Perl5 [da0a81e3]
    + [NQP Bump] Brings 11 commits [3272207a]
    + Bump NQP to fix build on MacOS [18a6968b]
    + [NQP Bump] Brings 2 commits [0a2d8321]
    + Bump NQP to get the latest MoarVM goodies [213e3282]
