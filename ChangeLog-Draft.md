**⚠ Feel free to edit this page.**

New in 2022.12:

+ Changes:
    + Improve flow of calling set-env.sh from a script [57337212]
    + Make the "needle (elem) list" message more clear [cafc5e41]
    + Make List:D.iterator a multi [5ad2c0c6]
    + Make X::TypeCheck::Assignment message better [e3ca177c]

+ Additions:
    + Allow for --no-foo as alternative to --/foo [61617b12]
    + Allow for .skip(produce,skip,produce,skip,...) in 6.e [2a1ace84]
    + Introduce "nano" term [10feda11][d2cb3da6]
    + Add IO::Path.created returning the Instant a path was created [dbf035d8]
    + Introduce // as a definedness prefix operator in 6.e [d05f7eed]
    + Add method Any.snitch in 6.e [10066021]
    + Introduce Dateish.days-in-year method [3d181c89][4d43bbf9][67513cb8]
    + Introduce `%SUB-MAIN-OPTS<numeric-suffix-as-value>` [388924d6]
    + Add rotor-like capability to Str.comb [84abeb52]
    + Make sure Type.are also works [983cf3ec]
    + Implement IO::Path.chown and chown() [1e02f566]
    + Add words method to Allomorph [59a34853]

+ Removals:
    + Revert "Add CUR::Staging.candidates method" [9360c650][6937da17]
      [454752e3]
    + Remove nqp::p6client* ops [126aa804]

+ Efficiency:
    + Add a lot of uint candidates for a lot of ops [47f9b286]
    + Add proper support for uint comparisons [25c76aed]

+ Fixes:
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
    + Fix issue with steps / partial for NGrams [d12461b0]
    + Fix NEXT / LEAVE phaser interaction on JVM [ce1af0fa]
    + Fix definite type parameterization [07164fec] [8a7d84c5]
    + Fix a regression introduced by new 'dispatch' path related to
      smartmatch [35b180b8]
    + Make sure that Array.raku doesn't die on a lazy iterator [2037ffba]
    + Make sure .elems don't mention the class [3859d6cb]
    + Fix smartmatch in EVAL regression [0a9e2014][2702b001]
    + Avoid loss in precision on FatRat .Str conversion [441e71a5]
    + Simplify X::TypeCheck::Assignment for containers [e802999f]
    + Make two WhateverCodes non-equivalent if different [6cded78e]

+ Internal:
    + Tune Java in response to nqp's (de)serialization rewrite [018e549b]
      [5a57f84e][18122e02][a78033f1]
    + Reuse $v-how instead of calling HOW again [191964c5]
    + Change internal API of RI:Snip [feb04dbe]
    + Move the iterator logic of Str.comb(N) to RI::Ngrams [e826dbdc]
    + Revert "Simplify setting up standard handles" [64f552f3]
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