**⚠ Feel free to edit this page.**

New in 2025.04:

+ Improvements:

+ Additions:

+ Fixes:

+ Internal:

+ RakuAST Development:
    + X commits, Y/153 (make test), and 1303/1355 (make spectest)
      [37c301ea]

<hr>

+ IGNORE&DELETE:

+ NOT YET PROCESSED:
+ Merge pull request #5831 from rakudo/release-2025.03 [f796a996]
    + RakuAST: fix inlined containers in CStructs [4f5f4cde]
    + RakuAST: replace $*W access by Compiler [e71451db]
    + RakuAST: replace Perl6::Metamodel with just Metamodel in the setting [4cc7a280]
    + RakuAST: fix reliance on missing hllize in generated POPULATE [28d1f61d]
    + RakuAST: fix access to QRegex and QAST::Regex in the setting [5cec77ba]
    + RakuAST: fix "Could not find symbol '&Compiler' in 'Grammar::HLL'" [4c990d4e]
    + RakuAST: make CORE.c setting classes have version 6.c [3f91ad25]
    + RakuAST: cope with Parameter not yet composed in early bootstrap [7c2561e3]
    + update next release date [184d3257]
    + actually claim next release [bc5b2673]
    + next release [9c9d822e]
    + Bump NQP to get 32/64bit writing to file working [606e4eb0]
    + RakuAST: fix initializer type check to avoid subsets [c92b798d]
    + RakuAST: support declarator type on subsets [083f0fb2]
    + RakuAST: support where clauses in signature declarations [3359acdc]
    + RakuAST: support where clauses on terms in signature definitions [6e6a7855]
    + RakuAST: support sigilless where literals in signature declarations [060f462f]
    + remove literal YYYY.MM.dd typo [dd0b647d]
    + RakuAST: fix doc-declarator tests after Subset API change [0d2ab245]
    + RakuAST: avoid compile time type comparisons with subsets [dfa806e6]
    + RakuAST: fix mis-parse of colonpairs in type parameters [8946ca02]
    + RakuAST: make values of colonpairs available at compile time [f0244a90]
    + RakuAST: fix parameter default type check failing on container types [62c9b872]
    + RakuAST: parameters don't have compile time values [927118ca]
    + Make the :{ } object hash syntax be like my %h{Mu} [8f8b9586]
    + Make QuantHashes return proper object hash for .Hash [998cde58]
    + Make .classify/.categorize return proper object hashes [bcdbbdd8]
    + Slight clarification to RELENG [8a393381]
    + RakuAST: fix role parameters not found in where clause in role signature [eb5620f2]
    + RakuAST: fix declarations from role signatures getting lost [727b7281]
    + RakuAST: support is-traits with types and parameters [921be1d8]
    + Actually add Changelog for 2025.03 [4c2fa940]