**⚠ Feel free to edit this page.**

New in 2019.12:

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
    + …
  + Additions:
    + Make an improperly typed default for an attribute a compile time error [d8e859d0][05b5f81b][a8bb85a0][b6fa5f5d][13c9da97][4c0761a5][c592b80e]
    + The `IterationBuffer` class now has a `Seq` method [c87f5df9]
    + Added `SetHash.set` and `SetHash.unset` methods [6df78ca3]
    + Added `BagHash.add` and `BagHash.remove` methods [c1b8ff60]
    + Added `Version.Version` null-coercion, so that `Version` objects can coerce themselves [4b64338a]
    + `Str.contains` now also can take a `Regex` [c3c5dae1]
    + …
  + Removals:
    + …
  + Build system:
    + Implement an automated pipeline to create precompiled releases [6504be7b][d01d4b26][aaf9a93e][8c995feb]
    + Implement `--git-cache-dir` Configure.pl option. It can save time and bandwidth when doing more than one build. [322b095e][ac6c4379]
  + Efficiency:
    + Simplify exception throwing in bootstrap [d18c69b2]
    + Make `Str.comb(Regex) about 1.8x as fast [9e8adb65][4df7472d]
    + Make `Str.split(Regex) about 15% faster [931f5ae0][ba2c58a3]
    + Make `Supply.unique` a few percent faster [32bd4ed83]
    + Make internal `Match` stringification a few percent faster [495ddcc1]
    + Make various aspects of `Date` and `DateTime` faster [076ef98b][ced67b83][b086a9f2][99b67a4b][e979f173][af8cca77][65d0422b]
    + Make `Date.new(Str)` about 9.8x as fast [0408d6e4][497afdad]
    + Make `Date.new(Instant) about 12.5x as fast [f91a1616]
    + Make `Date.today` about 3x as fast [1d7a9168]
    + Make `Date.earlier/later` between 1.5x and 5.5x as fast [4ebbddfb][5943cbfe]
    + Make `DateTime.new(Str)` about 30% faster [578935e6]
    + Make `Instant.new` a few percent faster [5b97ddef][bd948ba3]
    + …
  + Internal:
    + Simplify leap date updating logic [25c84b3a][bdb00749]
    + Removed perlcritic config file [5ac792ac]
    + Add support for `use BUILDPLAN class` [8fdce75]
    + Correctly set up values for `$*DISTRO` initialization [22d5ffc3]
    + Change file extensions to Raku format [61821ffa][8c242d5e][582c14a8]
    + …

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Minor: [8099d64e]
    + Bumps: [4ffd8df9][44377232]
    + Merge Commits: [6c5615ec][2b04eea7][1cc43c89]