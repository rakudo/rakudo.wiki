**⚠ Feel free to edit this page.**

New in 2019.04:

  + SPECIAL NOTES:
    + …
  + Security:
    + …
  + Deprecations:
    + …
  + Fixes:
    + Fix parsing of Unicode brackets in string interpolation [ba07a62]
    + Deleting values from `(Set|Bag|Mix)Hash` while iterating no longer crashes [a6a60705][1f066d96][63657986][c5664301][787d5bf6]
    + Unsmart USAGE message creation wrt mentioning only matching candidates [bea51993][dd1c8059][2b991664]
    + Improve USAGE message for `@` sigilled parameters [d5faa02b]
    + Named parameters in `MAIN` now will accept a single parameter for a `@` sigilled parameter [87d219ee]
    + Fix issue with `Dateish.daycount` on the JVM backend [e84f7270]
    + Improved error messages [2e8f326d][e3529622]
    + Fix reproducible builds by preventing ENV hash from being precompiled in [0990ecc4]
    + Fix issue with multiple dimensioned indexes throwing rather than failing [7bbbebc0][9ce87eeb] 
    + …
  + Additions:
    + Add the given value to sprint bad-directive-type errors [54a89b6]
    + Warn when reading from keyboard in MAIN-powered script when using slurp/lines/words [ad8b5a64][3060d1d0]
    + Telemetry's `snap` now also accepts an optional "checkpoint" message [afc9f849]
    + …
  + Removals:
    + Removed several internal functions from CORE:: and SETTING:: namespaces [45eb1c5f][ed074cd1][80185031][bf57f762]
    + Removed wrappers for no longer existing internal function from RESTRICTED setting [47832fe1]
    + WIP re-implementation of `sprintf` [8fc53ec2][12a094ad][7201d89e][29107b17][972a242f][1cad10b7][4ae023c7][af7b833f][74505389][d000a125][dc02335d][e6cbbcc8][0f3bdfb8][e84845ad][7931fc25]
  + Testing:
    + Test against a accidental addition to CORE:: and SETTING:: namespaces [4825f31e]
    + Add extensive testing of sprintf formats [dbf3638e][91218bcc][873de2da][448f525c][7ee08bb1][bdf6f151][d87aec38][298c313c]
  + Build system:
    + Correct some wording and improve support for the JavaScript backend [efa9f7a][83286e2]
    + Shell runner scripts replaced by native executables [11c55fb88][bb7e60941][4459364ee][5bc626999][7846144e6][787596d00][9e63da478][1853eb91a][637ba57d5][e0f84e05b][2c9c823c9][4b461bf75][5366c4fac][7ab19817f][ed9b963d7]
    + Rakudo is now relocatable on most platforms [d3d4b2e8b][1d538977e][1add622dc][efb35b003][4a7c487b8][090f1c96f][a542ec941][ffaf3fc3f][27adb5536][52b80c44d][4ec400be0][e00c9ea85][f0915e923][ab96f1a67][98a0df6ef][f20a2b6ee][aed292346][d76fe0ae1][a11e9ab50][171bb6eb5][efa9f54ee][e27c1ec3a][b989882db]
    + Introduce PERL6_HOME and NQP_HOME which allow to control where Perl 6 and NQP look for their installation [472c8c90c][2633aad63][9196db5c3][f76db01b5][8055fc1b5]
    + Clarify build files a bit [bafa52392][c1c108fdb][db5becfb1]
    + Fix default target on nmake [44e0386af]
    + …
  + Efficiency:
    + …
  + Internal:
    + [76b6416d][6599998c]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + [411a415c][888cf8cd][89b44677][0d47db86][2a83be78][c99ae9b3][5598ddfc][634c5de0][b7562d3b][cec0839f][e11d0d54]