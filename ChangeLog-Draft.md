**⚠ Feel free to edit this page.**

New in 2022.12:

+ Improvements:
    + Improve flow of calling set-env.sh from a script [57337212]
    + Make the "needle (elem) list" message more clear [958537b1]
    + Make X::TypeCheck::Assignment message better [05d60e21]
    + Simplify X::TypeCheck::Assignment for containers [1e30b43c]

+ Additions:
    + Allow for --no-foo as alternative to --/foo when
      %SUB-MAIN-OPTS<allow-no> is set [61617b12]
    + Allow for -j2 as an alternative to --j=2 when
      %SUB-MAIN-OPTS<numeric-suffix-as-value> [388924d6]
    + Allow for .skip(produce,skip,produce,skip,...) in 6.e [2a1ace84]
    + Introduce "nano" term in 6.e [10feda11][feb97323]
    + Add IO::Path.created returning the Instant a path was created [dbf035d8]
    + Introduce // as a definedness prefix operator in 6.e [d05f7eed]
    + Add method Any.snitch in 6.e [10066021]
    + Introduce Dateish.days-in-year method [3d181c89][4d43bbf9][67513cb8]
    + Add rotor-like capability to Str.comb in 6.e [84abeb52]
    + Make sure Type.are also works [983cf3ec]
    + Implement IO::Path.chown and chown() [1e02f566]

+ Efficiency:
    + Add a lot of uint candidates for a lot of ops [47f9b286]
    + Add proper support for uint comparisons [25c76aed]

+ Fixes:
    + Make List:D.iterator a multi so that List:U.iterator works [5ad2c0c6]
    + Add missing Allomorph.words method [59a34853]
    + Revert "Add CUR::Staging.candidates method" to fix issue with
      precompiling modules for packaging [9360c650][6937da17][454752e3]
    + Implement nominalizable transparency for definites [71de2232][c915b07c]
    + Make World's `is_type` method more reliable [13f7416c]
    + Don't blindly make a Version object for vN [7ddb90ce]
    + Add missing $obj? to Perl6::Metamodel::JavaHOW.archetypes [d059921b]
    + Fix role parameterization over generics [94f3028e]
    + Get job done well for coercive nominalizeables [9e18b391]
    + Make generics work with return type in signature [a3021944][47c35cab]
      [4cdb5585]
    + Make (1,2,3,4,1,2).QuantHash>>-- work [63d03eb8][d0ec99a8]
    + Report deprecated subs/methods that are hidden-from-backtrace [43a6575b]
    + Feeds require .append to work, not .push [29eadbb2]
    + Make feed error message more comprehensible [2070ceeb]
    + Fix module installation writing precomp files into the wrong precomp
      store [cc7193d0]
    + Fix NEXT / LEAVE phaser interaction on JVM [ce1af0fa]
    + Fix definite type parameterization [07164fec] [8a7d84c5]
    + Fix a regression introduced by new 'dispatch' path related to
      smartmatch [35b180b8]
    + Make sure that Array.raku doesn't die on a lazy iterator [2037ffba]
    + Make sure .elems don't mention the class [3859d6cb]
    + Fix smartmatch in EVAL regression [0a9e2014][2702b001]
    + Avoid loss in precision on FatRat .Str conversion [441e71a5]
    + Revert "Simplify setting up standard handles" to fix seemingly
      unrelated issue with IO::Notifications not working [64f552f3]

+ Removals:
    + Remove nqp::p6client* ops [126aa804]

+ Internal:
    + Tune Java in response to nqp's (de)serialization rewrite [018e549b]
      [5a57f84e][18122e02][a78033f1]
    + Reuse $v-how instead of calling HOW again [191964c5]
    + Change internal API of RI:Snip [feb04dbe]
    + Move the iterator logic of Str.comb(N) to RI::Ngrams [e826dbdc][d12461b0]
    + Actions: Avoid repeated $<sym> eq 'S' [bc3b5824]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Bump NQP [683ddf47]
    + Update CREDITS [49e04c61]
    + Update all ranged copyrights from 2021 to 2022 (#5015) [36b0a635]
    + remove some forgotten ft=perl6 [8500d2a8]
    + Bump Ubuntu too [ff90a24d]
    + Bump macOS version to 12 [0953b4ac]
    + Fix typo in variable name [0ccbd889]
    + Un-todo now passing tests for pseudostash [90709d53]
    + Bump NQP for unsigned comparison ops [4a51b152]
    + Revert "Make Blob concatenation always return the left-hand type"
      [792418b0]
    + Make Blob concatenation always return the left-hand type [02a28de5]
    + Revert "Use uint comparisons in native infix:<cmp>" [f35759be]
    + Use uint comparisons in native infix:<cmp> [b75545d3]
    + Revert "Apply unsigned int comparisons on native arrays" [82d4c17c]
    + Apply unsigned int comparisons on native arrays [32af3dbe]
    + Fix some odd indenting, no functional change [d9059e3f]
    + Remove some trailing whitespace [ef835615]
    + Fix some spellos in comments (#5089) [a98f1cab]
    + Make sure spectest runs the new .are tests [fa2f35e4]
    + Bump NQP to get chown and JV backend fixes [bfc6f6db]
    + Bump NQP to get chown uint fix [f264784c]
    + Bump NQP to get the latest MoarVM fixes [83ffeca0]
    + Merge pull request #5010 from rakudo/release-2022.07 [556bf98d]
    + Merge pull request #4993 from vrurg/make-generics-better [9b13a55a]
    + Merge pull request #5013 from patrickbkr/set-env-quiet [dc180bd9]
    + Merge pull request #5030 from vrurg/rakudo-5027 [2c1e1bfd]
    + Merge pull request #5020 from rakudo/lizmat-v-check [6c948e00]
    + Bump NQP to get uniprop race condition fix [4f519c2e]
    + Merge pull request #5045 from vrurg/bump-CI-macos-version [f66d576c]
    + Merge pull request #5044 from vrurg/generic-parameterization-lookup [0432dbdd]
    + Merge pull request #5046 from vrurg/subset-over-coercion [5a6344fc]
    + Merge pull request #5048 from vrurg/generics-in-return [71f5c50b]
    + Bump NQP to get the latest MoarVM fixes [7342d9dc]
    + Merge pull request #5016 from Kaiepi/jvm-necromancy [30a9d3a4]
    + Merge pull request #5075 from usev6/CurriedRoleHow_small_fix [3b36d554]
    + Merge pull request #5084 from rakudo/lizmat-days-in-year [8cd57685]
    + Merge pull request #5083 from vrurg/fix-definite-parameterization [f403fef5]
    + Merge pull request #5092 from salortiz/patch-1 [c704d977]
    + Merge pull request #5101 from vrurg/fix-sm-EVAL-regression [5e1f092f]
    + Merge pull request #5113 from salortiz/patch-1 [a9d9c136]
    + Merge pull request #5103 from vrurg/remove-lang-rev-ops [17062c32]
    + Make two WhateverCodes non-equivalent if different [6cded78e]
    + Revert "Make two WhateverCodes non-equivalent if different" [15ce612c]
