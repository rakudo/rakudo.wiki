**⚠ Feel free to edit this page.**

New in 2020.02:

This release features... (5-10 line highlights text, add a sentence or two for every larger change)

SPECIAL NOTES:
  + …

Detailed list of individual changes:

  + Security:
    + …
  + Deprecations:
    + …
  + Fixes:
    + Fix rakudo when being located in a path with unicode characters in it on Windows (again). [4c6cd035]
    + Smart matching a `Regex` no longer breaks if `$/` is not a container [b777d6ff]
    + `raku -v` now mentions `Raku` as the languages [15621b8e]
    + `Supply.repeated` now has `unique` rather than `squish` semantics [05213315]
    + Fix typecheck on bound attributes (`is built(:bind)`) [4b64338a][89203438][8a46fca4][d75a703f]
    + Fix location of REPL history and make the `RAKUDO_HIST` environment variable work [c5c98dea][94713af7]
    + Fix problem with `.rotor` when given a `Seq` [c7e0df64]
    + Restore exact stringification behaviour of `index`, `indices`, `contains` on `List` [21762929]
    + Improve invalid TypeSmiley error message [246f20db]
    + Assume 1 core is always available in case `nqp::cpucores` fails [1a7f16bc]
    + `Lock.protect` now allows return of a container [b90bebae]
    + Fix `Parameter.raku`'s handling of default values [21b80974][2aa4d095]
    + Work around spurious error in `Lock::Async` that crashes MoarVM [d18d6e9a][28541444]
    + Fix handle leak when chaining `Proc::Async` [cdbd60c1]
    + …
  + Additions:
    + Make an improperly typed default for an attribute a compile time error [d8e859d0][05b5f81b][a8bb85a0][b6fa5f5d][13c9da97][4c0761a5][c592b80e]
    + Added `SetHash.set` and `SetHash.unset` methods [6df78ca3]
    + Added `BagHash.add` and `BagHash.remove` methods [c1b8ff60]
    + Added `Version.Version` null-coercion, so that `Version` objects can coerce themselves [4b64338a]
    + `Str.contains` now also can take a `Regex` [c3c5dae1]
    + Add `:i(ignorecase)` and `:m(ignoremark)` support to `index`, `starts-with`, `ends-with`, `contains`, `substr-eq`, `indices` [b19c4eec][49aaa6ff][60b0d86a][84987742][0b2236a1][d91c773a][2e3c091c][46ef7f48][9f710029][19576d6c][90fc61bb][ec13c3d0][ea44c194][327c74a6][73c5a25e][d49a418e][5a716a39][7cb04813][0761a882][b140d7a9][c2e608b2][a6acfd0a][aefc851b][597288be][b32048df]
    + The `IterationBuffer` class now has a `Seq` method [c87f5df9]
    + The `Compiler` class now has a `backend` method [61b416ed]
    + The `Match` class now has a `replace-with` method [b43c839a][1ac3c5c0][7f3e852f][cd4ab4f3][930e5182]
[dfb563af][488feafc][b4e00120]
    + `Cool.subst` doesn't need a replacement string anymore [dfb563af]
    + `Supply.first` now also works without a matcher [57dbc358]
    + …
  + Removals:
    + …
  + Build system:
    + Implement an automated pipeline to create precompiled releases [6504be7b][d01d4b26][aaf9a93e][8c995feb]
    + Implement `--git-cache-dir` Configure.pl option. It can save time and bandwidth when doing more than one build. [322b095e][ac6c4379]
  + Efficiency:
    + Simplify exception throwing in bootstrap [d18c69b2]
    + Make `Str.comb(Regex)` about 1.8x as fast [9e8adb65][4df7472d]
    + Make `Str.split(Regex)` about 15% faster [931f5ae0][ba2c58a3]
    + Make `Supply.unique` a few percent faster [32bd4ed8]
    + Make internal `Match` stringification a few percent faster [495ddcc1]
    + Make various aspects of `Date` and `DateTime` faster [076ef98b][ced67b83][b086a9f2][99b67a4b][e979f173][af8cca77][65d0422b][b19c4eec][fa7d3bf7][16962c84][c0e8091e][0286904b]
    + Make `Date.new(Str)` about 9.8x as fast [0408d6e4][497afdad]
    + Make `Date.new(Instant)` about 12.5x as fast [f91a1616]
    + Make `Date.today` about 4.5x as fast [1d7a9168][7a2d68f8][13444198][8876e035]
    + Make `Date.earlier` / `Date.later` between 1.5x and 5.5x as fast [4ebbddfb][5943cbfe]
    + Make `Date.succ` / `Date.pred` (used in ++ and --) about 2.8x as fast [9707384c]
    + Make `Date` integer arithmetic about 2.3x as fast [cfe2cdc5]
    + Make `Date.Str` about 250x as fast with the default formatter [67022d4c]
    + Make `DateTime.new(Str)` about 30% faster [578935e6]
    + Make `DateTime.Str` about 90x as fast with the default formatter [a331ac4d][2b7d5ffe]
    + Make `Instant.new` a few percent faster [5b97ddef][bd948ba3]
    + Make creation of a `Junction` about 3.5x as fast [470f7fd0]
    + Make `Junction.defined` between 15% and 40% faster [7a561d63][423d9ad8][6844be9d]
    + `Hash.DELETE-KEY` does one less hash lookup [9217b1c7]
    + Make various aspects of `Proc::Async` faster [0c5a7075][ca49dcbd][1db41618][356bf3f7][05916efa]
    + …
  + Internal:
    + Simplify leap date updating logic [25c84b3a][bdb00749]
    + Removed perlcritic config file [5ac792ac]
    + Add support for `use BUILDPLAN class` [8fdce756]
    + Add support for nqp arrays to `dd` [255318ec]
    + Correctly set up values for `$*DISTRO` initialization [22d5ffc3]
    + Change file extensions to Raku format [61821ffa][8c242d5e][582c14a8][5e9d98c2][ea1cb407][3b8104ec][4677f741][ac652c0e][e5723208][deac4407][7b679604][416fd513][ca99c7ca][54375179][82ea3292][4ec31e2c]
    + Other internal changes related to Perl 6 -> Raku migration [10e5390b][8fd7172c][af292586][81014e78][925e73df][dd7b4ce5]
    + Implement use of environment variable RAKULIB to replace deprecated PERL6LIB [88f04b6]
    + Tests added [21320191][ffabf8d5]
    + Remove unused `nqp::p6decodelocaltime`, NQP already has `nqp::decodelocaltime` [e2ba546f][663c427e]
    + Rename the `Junction` `$!storage` attribute to `$!eigenstates` [1a6f83c6][911cac4e]
    + Simplify fetching of the kept `Promise` sentinel in `Lock::Async` [e81e5162]
    + …

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Minor: [8099d64e]
    + Bumps: [4ffd8df9][44377232]
    + Merge Commits: [6c5615ec][2b04eea7][1cc43c89]
    + Removing extra info from `$?FILE` [2e69d7a8][4829711a][4e12365b][5629cdff][58e8fb15]