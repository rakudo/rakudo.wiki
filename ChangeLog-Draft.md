**⚠ Feel free to edit this page.**

New in 2019.07:

  + SPECIAL NOTES:
    + …
  + Security:
    + …
  + Deprecations:
    + `--profile-filename` will be deprecated in the future. Instead, there is a `--profile-kind` option that
      accepts the `instrumented` (default) or `heap` arguments, and `--profile(-compile)` accept a filename
      as an argument. [31e534cf]
  + Fixes:
    + Fix parsing of Unicode brackets in string interpolation [ba07a62f]
    + Deleting values from `(Set|Bag|Mix)Hash` while iterating no longer crashes [a6a60705][1f066d96][63657986][c5664301][787d5bf6]
    + Unsmart USAGE message creation wrt mentioning only matching candidates [bea51993][dd1c8059][2b991664]
    + Improve USAGE message for `@` sigilled parameters [d5faa02b]
    + Named parameters in `MAIN` now will accept a single parameter for a `@` sigilled parameter [87d219ee]
    + Fix issue with `Dateish.daycount` on the JVM backend [e84f7270]
    + Improved error messages [2e8f326d][e3529622]
    + Fix reproducible builds by preventing ENV hash from being precompiled in [0990ecc4]
    + Fix lots more reproducibility issues in rakudo and precompiled modules
    + Fix issue with multiple dimensioned indexes throwing rather than failing [7bbbebc0][9ce87eeb]
    + Make sure the REPL creates a history file if it doesn't exist [cb691da5]
    + Make sure that `.head`/`.tail` can take `Cool` values [74c8f044]
    + Make sure classes doing the `QuantHash` role should have `.hash` and `.Hash` [650bbc1d]
    + Fix `ThreadPoolScheduler.cue` when called with a `times` named parameter [48a12551]
    + Fix `List.perl` for lazy lists [ec978780]
    + Fix assigning a native array from an `Array` with deleted elements [ef766010]
    + Fix number of elements when `Slip`ping an `Array` [f5f41901]
    + Fix multi-dimensional `EXISTS-POS` for out of bounds dimensions [ca7408e9][c9a78928]
    + Fix for type matching of parameterized roles [0023f64c]
    + Fix for type matching of roles against their "parent" classes [6c023546]
    + Fix for role exports [163f0a03]
    + Improve error reporting on missing dependencies [aeba161c]
    + Make sure sorting a 2-element list with a mapper, is stable [ab56324d]
    + Make sure calling `push`/`append`/`unshift`/`prepend` as a sub with named parameters dies [b20ccbae]
    + Make some methods return `Bool`s instead of 0|1 [6f8442ad]
    + For roles with long-named signatures (see `;;`) passing less parameters than required is now a error [6c023546]
    + `require` made to do the right thing when importing sigilless symbols [63b9e1fe]
    + Make sure `Channel.fail` will update status of `Promise.closed` [ef1ea42c]
    + Make sure formatter information is kept when using operators on `Date`/`DateTime` [34c0e892][5bdeedcb][f05b1b08]
    + Make sure `Junction`s used in a `grep` are interpreted in `Bool` context [86523869]
    + Fix signatures on several multi methods in core [66d92c62][8969399b][9b639961]
    + Make wording in `Test` more direct [a362fac5]
    + Make colon parsing for adverbs more according to originally specced [76e5ee1b][91359141][c227693a][a26e95ba]
    + Fixed the bug #2688 (wrong values for asinh of negative argument) [5281c23a]
    + Fixed type checking on curried roles [86290889][5f07a394][9b65b33b][9c6fa1e7]
    + Fixed roles inheriting from a class failing to type check against that class [90d81c7f][41f6f9ea]
    + Fixed laziness check on `[\+]` [8f424c9d]

    + …

    + Various improvements to produced messages [6563f1ab]
  + Additions:
    + Add the given value to sprint bad-directive-type errors [54a89b6b]
    + Warn when reading from keyboard in MAIN-powered script when using slurp/lines/words [ad8b5a64][3060d1d0]
    + Telemetry's `snap` now also accepts an optional "checkpoint" message [afc9f849]
    + `CompUnit::Repository::FileSystem` objects can now also be created from an `IO::Path` [e9bbefd3][b2e72d6d]
    + Support for `use v6.e.PREVIEW` [d4afd480]
    + `EVAL` now supports a `:check` flag to just text syntax (like `perl6 -c`) [d41f162d][5b3a8ce0]
    + Added the `CachedIterator` role for creating iterators on cached lists [94ba19f7][a4d38539]
    + By default a parametric role group would now choose non-signatured candidate for introspection; if there is no such candidate then the first one would be chosen [6c023546]
    + …
  + Removals:
    + Removed several internal functions from CORE:: and SETTING:: namespaces [45eb1c5f][ed074cd1][80185031][bf57f762]
    + Removed wrappers for no longer existing internal function from RESTRICTED setting [47832fe1]
  + Testing:
    + Test against a accidental addition to CORE:: and SETTING:: namespaces [4825f31e]
    + Add extensive testing of sprintf formats [dbf3638e][91218bcc][873de2da][448f525c][7ee08bb1][bdf6f151][d87aec38][298c313c]
  + Build system:
    + Correct some wording and improve support for the JavaScript backend [83286e29]
    + Shell runner scripts replaced by native executables [11c55fb8][bb7e6094][4459364e][5bc62699][7846144e][787596d0][9e63da47][1853eb91][637ba57d][e0f84e05][2c9c823c][4b461bf7][5366c4fa][7ab19817][ed9b963d][34162e96][ef0bc23f][c63c06e7][40cc12ac]
    + Rakudo is now relocatable on most platforms [d3d4b2e8][1d538977][1add622d][efb35b00][4a7c487b][090f1c96][a542ec94][ffaf3fc3][27adb553][52b80c44][4ec400be][e00c9ea8][f0915e92][ab96f1a6][98a0df6e][f20a2b6e][aed29234][d76fe0ae][a11e9ab5][171bb6eb][efa9f54e][e27c1ec3][b989882d][99176243][249c730e][340f692b][65217aaa][5a07a7fd][109ce1f4][8809b9ce][de42e719][cac95fbb][0c8f269f][96e8d4f4][3fffe283][83f6256a][65ed8249][3f0dfcd7][f8ced498][3a4ebf34][75e234a2][6c5be5e0]
    + Introduce PERL6_HOME and NQP_HOME which allow to control where Perl 6 and NQP look for their installation [472c8c90][2633aad6][9196db5c][f76db01b][8055fc1b]
    + Clarify build files a bit [bafa5239][c1c108fd][db5becfb]
    + Fix default target on nmake [44e0386a]
    + Debugging commandline arguments now work on perl6 directly [8b9297de][9ce17929][2d3a7fbf][e26cd449]
    + Rakudo NQP libs are now installed into /share/perl6/lib instead of /share/nqp/lib [34476c3a]
    + The "perl6" Perl 6 CompUnit repo was renamed to "core" and is now installed in it's own folder [80dff595][4d5b254e]
    + Largely refactor the build system for better maintainance [7fc38d55][bf1bf73c][02e78700][50034d15][2f8a4d78]
    + …
  + Efficiency:
    + Make internal `to-json` functionality about 3x as fast on MoarVM, 60% faster on JVM [667c75d3][8540c94d][a6a2ba90][e22aeafb][ee2f2d2d][dc782575][1d4bcac3]
    + Made `Iterable (<=) Map` 2x to 3x as fast [44a6468f]
    + Save 2 allocations per set operator call [0b66e011][e316c1a1][7db3a06d][b559512a][25fe9b0b][3cde10a7][6df735b2][bb2c3f3a][3556f270]
    + Make `Match` object construction cheaper [36fa16bb][95a7866c]
    + Make checking for `Inline::Perl5` faster [5b7870bf]
    + Don't use `.?` dispatch where possible [ffc47aae][2b0ac401][7b10a428]
    + Make chained calls of `.reverse` much less memory hungry and a bit faster [2683b3d0][e118d4ef][719eefde][8ddc2ad5]
    + Replaced internal json parser with JSON::Fast code [ce24f604][43ff9f1c][a8cd286a]
    + Made `say(\x)` about 8% faster [9770c1aa]
    + …
    + Many small internal optimizations [f0915624]
  + Work in progress:
    + Re-implementation of `sprintf` [8fc53ec2][12a094ad][7201d89e][29107b17][972a242f][1cad10b7][4ae023c7][af7b833f][74505389][d000a125][dc02335d][e6cbbcc8][0f3bdfb8][e84845ad][7931fc25]
    + Providing an API to spesh logs [84144c79][4e677f04][f91de3e2]
    + Providing an API to the MoarVM profiler logic [c4fdb642][e421e638][f7bcbb70][b51acee6][3910042a][28ce83a0][a70a82ea][51c6e585][19c74bd0][9e8da747][ef7f0408][8e49a86b][4b8eb734][6e3a4b93][ac698cd4][26a309b2][9203ef2e][a32ad594][29966a1a][e623265e][13d3f0d4][161d7eef]
  + Code Esthetics:
    + Remove superstitious parentheses [1db7e4b1][4a576aa9][5a3745b0]
  + Internal:
    + [76b6416d][6599998c]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + [411a415c][888cf8cd][89b44677][0d47db86][2a83be78][c99ae9b3][5598ddfc][634c5de0][b7562d3b][cec0839f][e11d0d54][6a60a99f][e0076423][923af0b9][b4812913][fb174bcb][2fe3afae][45bcff80][7af0fb1c][94ba19f7][a4d38539][0c8f960e][f1512e9f][b5d529c7][358d59fd][0b976264][090f3f1b]
    + Merge commits [7a3f468d][6ba54fb9][b5843b0e][f4c23223][728ed87b][7af60cef][ca322cf4][6e2dc965][235f14cd][f7bcbd25][3b710ade][ba6f3820][3c5a5322][2ff4a88b][1f89b12e][e50771e7][ca36c65b][9ca90cd7][2566db7b][fd1d626c][5620c63b][79a1d22c][a643b8be][af4e55a0][bd89d51e][3ff0d820][b3cceac9][e5b4c4de][370c866c][84fc6593][c416b15e][ed3db12c][e35180dc][fd492d28]
    + Revert "First try on fixing the build on Mac." [f9aebab5]
    + Decontainerize non-scalar symbols upon import [3af3bde7]
    + Revert "Decontainerize non-scalar symbols upon import" [8b9c7f70]
    + Fix for SHORT-GIST dying with a non-Any inheriting parameter type [d4411c9a]
    + Merge pull request #2728 from vrurg/SHORT-GIST-fix [b34ec3a6]
    + Merge pull request #2726 from MasterDuke17/add_given_value_to_sprintf_error [595614fc]
    + Merge pull request #2689 from ramillies/master [3be705f2]
    + Make sure we don't actually show really large values [f99d64d8]
    + Merge pull request #2168 from manwar/propose-fix-for-issue-1866 [b92afb0b]
    + Added proto to plan multi as suggested. [fa91b780][4eecb3c8]
    + Remove proto: it breaks stuff [cd318fb8]
    + Tidify sources [15bbd1b9]
    + Rebind submodule [8699455a]
    + Update submodule [274e9c2d]
    + Submodule update [abe7d5a9]
    + Submodule update [1385bd26]
    + Submodule update [287bbbe9]
    + Submodule update [3a0a577c]
    + Submodule update [19fbda4e]
    + Submodule update [2f997ca4]
    + Submodule update [1680fbec]
    + Submodule update [a3703710]
    + Submodule update [3a4435d8]
    + Submodule update [8bd1372c]
    + Submodule update [46787dac]
    + Submodule update [77fa8a65]
    + Submodule update [e506c8c2]
    + Submodule update [a12004f3]
    + Submodule update [0e95399b]
    + Submodule update [db664da0]
    + nqp-configure submodule update [475a21a9]
    + nqp-configure submodule update [5624bcaf]
    + Added myself to CREDITS [ab64aaaf]
    + Fixed mistype in name [ed29caab]
    + Merge branch 'release-2019.03.1' [cc261f62]
    + Merge branch 'release-2019.03.1' [23d215dc]
    + Typo [6d8077ce]
    + Update CREDITS [67594c0b]
    + Add releasable Sakefile [0cc563c8]
    + claim the next rakudo release [4189e20c]
    + Merge branch 'identify-mixin-types' [7b863b72]
    + New roast test [387534d3]
    + Merge pull request #2784 from vrurg/issue_2772 [c26ca6b0]
    + Merge branch 'master' into release-2019.somewhen [c4c32ab4]