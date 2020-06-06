**⚠ Feel free to edit this page.**

New in 2020.06:

This release features... (5-10 line highlights text, add a sentence or two for every larger change)

SPECIAL NOTES:
  + …

Detailed list of individual changes:

  + Changes:
    + Signatures of `slurp` and `spurt` subroutines not accepting redundant arguments is now compile time error rather than run-time one [22f43444]
    + The `desc` method of `Distro` now states codename for MacOS [b4b2a5ec]
    + The `gist` method output for multi-dimensional arrays is truncated now [cfc3e57f][4bfe5bd5]
    + Parametrization a variable type in form `my $foo is Type[Foo, Bar]` works for all types now [de43f193]
    + The `rotate` method now returns `Seq` instead of `List` [4b501bd4]
    + Add CACHEDIR.TAG to mark cache dirs as cache [37646b86][c3bdb617][ef90599e]
    + Improve GNU C++ name mangling [4f672c27]
    + Make Instant.perl input simpler [c0b5fb28]
    + Improve smartmatching against `Mu`/`Any`/`Junction` types (`Mu.new ~~ Mu` does not die anymore, `any(Mu, Any) ~~ Mu` returns `True` now) [3b4794f4][840d3e81]
  + Fixes:
    + Fix JVM backend build on Windows [8e5b610a][2b81f978][12f8f1eb]
    + Fix BEGIN time `EVAL` accidentally running CHECK phasers of the outer comp unit [eeb4f43f][b874c68e]
    + Fix "١٢٣".Numeric and "١٢٣".Int [c2e8b22f]
    + Fix race in `PIO` method of `IO::Handle` 
    + Fix `Date(now)` call [9dcbc5ff]
    + Fix .comb(Str) to ensure non-overlapping results [8d5a0f70]
    + Fix `Instant.raku` for Rational values [f506cc03]
    + Improve error message for method calls placed after white space [4278e4c2]
    + Improve `X::Syntax::Variable::MissingInitializer` exception's error message [ee005d8b]
    + Improve `X::Method::NotFound` exception's error message to only suggest a submethod if correct [b02a7413]
    + Improve  “malformed loop spec” range of errors [d3c3e534]
    + Improve error message for too many directives in routine `sprintf` [c988f832]
  + Additions:
    + Add `do-not-close-automatically` method for `IO::Handle` [61046d76]
    + Add support for `printf($format, Junction)` [110324d3]
    + Add `rotate` method for `Supply` [9f7c9278]
    + Add `EXIST-POS` method for `Capture` [6a4f79ec][b55ecdf0][3372352e]
  + Removals:

  + Efficiency:
    + Made IO::Path's "is-absolute" handling a bit faster [fc88b9c2]
    + Make so() and not() faster [d8c26500]
    + Make `IO::Path.spurt` up to 35% faster [7571f65a]
    + Make `IO::Path.slurp` up to 4.7x as fast [d03fa4b0]
    + Make `slurp` subroutine up to 40% faster [f3baa389][fc3e1aea]
    + Make `spurt` subroutine a few % faster [da5825e6]
    + Make `"42".Numeric` about 4.3x as fast [a0e58412]
    + Make .IO / IO::Path.new about 2x as fast [2a88990b]
    + Make IO::Spec.curupdir about 25% faster [6a0eaabd][16d93e26]
    + Make `"42".Int` about 4.3x faster [3ee1777a]
    + Made IO::Path's "is-absolute" handling a bit faster [fc88b9c2]
    + Reduce overhead of Code.ACCEPTS(value) by 20% [2eec62fe]
    + Make so() and not() faster [d8c26500][8a3c36f8][5c93ddac][cb69cfce]
    + Optimize symbol lookup [c5f5d7ee][dc6594d6][5d61b3d0]
    + Prevent `$*OUT` lookup for each eigenstate of Junction when calling `print` or `put` [4297cb05]
    + Make printf up to 5% faster [e46d4590]
    + Streamline variable "is" / "of" handling [5561669b]
    + Various small optimizations [a9074977][b50fd8b5][65e17c40]
  + Internal:[adfa192b][8bb0235b]
    + Set up CI with Azure Pipelines [ae07d685][43213e49][55529de1][78fe25b8][42c37997][4085cfdc][5b4faed3]
    + Fix `main-version.nqp` dependencies [b71cb3ae]
    + Improve `say`, `put`, `print`, `note` methods on `IO::Handle` [7a902b5e][88d98225][627b39b8][438c1d2f][483cac3a][2b38666f]
    + Simplify Shaped1Array.reverse [de173a18]
    + Simplify `Kernel`'s `signals` method using `Signal` values [5644c709]
    + Allow debuggers for Rakudo to be specified by environment variables [48e073e2]
    + Default to using egdb when possible in rakudo-gdb-m which covers OpenBSD developer environments [b01b0120]
    + Various small improvements to the code base [ef0c457b][e71d3cb0][37533ee6][b3d933b4][4afaab73][3796405b][17bf5d5f][d9defb6c][2aac854f][799d627a][a56e62de][c1decf2a][a69465a7][26d88b9e][44b27019][95f7d34e][b5bf1bf4]
    + Update `INSTALL.txt` for the latest changes [8bb0235b][e1db95e8][bd5e19e4]
    + Various small improvements to compiler user-facing documentation [dac68b27][302bc8ed][736ce715][10a8f6a2][627ffd42][3d6756b3][eab17e7a][18ecb604][2cff6dd9][77b2f2a5][197bba98]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Other: [46648b9b][fe14bcb7][0d238d89][40fdfee1][002acb1b][25f8395c]
    + Minor: [dac68b27][2b6a5829][3d2522ee][43c1f50f][5965cc31][4a3f29db][d7ce52bf][0ca0f587][649ef238][9a583dcb]
    + Bumps:
    + Merge Commits: [c2dc0e57][cc10570d][9a0aa988][0a3f4f95][2c9168b9][4e758ac3][9f770020]d6576888][ee22c2ef][1a536ca9][87ee57b2][8989eb91][b39bbc71][a601e7f3][6a79e18f][85fa569c][b5f23aa0][c75d25c5][1464310b][a4ea2c78][f0594084][846dee32][3e487cb7][81c0e145]
    + Reverts: [8cbd4e47][a0efef5e][89e570c2][c362bd82][c3b12906][be36ec38][4bdc9d68][eab75110]
