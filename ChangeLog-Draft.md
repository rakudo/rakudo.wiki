**⚠ Feel free to edit this page.**

New in 2025.05:

+ Improvements:
    + Some attribute access consistency changes (#5844) [b527cefc]
    + Allow MAIN args to reference imported names [28a1cdca][3e15093f]
    + Immortal threads now gist as such [3b4a3358]

+ Additions:
    + Initial stab at implementing IO::Path::readlink [f17a2dee]

+ Fixes:
    + Bump NQP to get MoarVM GC bugfix for special unwinds [8d8f7316]
    + Remove type specification by name in Parameter constructor [11be008b]

+ Internal:
    + Release Engineering improvements in docs, tooling [298fed53][cd4c360a]

+ RakuAST Development:
   + RakuAST: Interned int, str and num [2236c802][56d327d0]
   + Testing that a submethod can access an attribute [f453670f]
   + RakuAST: simplify interning of Nums [1758c96f]
   + RakuAST: re-imagine interning of strings [60803fae]

<hr>

+ IGNORE&DELETE:
    + Merge pull request #5861 from rakudo/release-2025.04 [9090fa77]
    + Remove merge-related oopsie from NQP_REVISION [293fa5bc]
    + Track next release [dc8db4f0]
    + fix comment typo [e5c74d0a]
    + jdv taking 2025.05 release [bb0857c8]
    + Merge pull request #5877 from rakudo/remove-types-specification-by-name-in-parameter-constructor [a82696a1]
    + Test and fix that Instant.from-posix-nanos and Instant.from-posix  match [cd45f4d9]
    + Revert "Test and fix that Instant.from-posix-nanos and Instant.from-posix  match" [9437aab0]


