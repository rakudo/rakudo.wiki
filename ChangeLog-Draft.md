New in 2026.10:

## Release Announcement

_any notes for release announcement_

## Commit listing

_Actual commits for changelog - combine where possible. Actual commit IDs will be removed in the announcement, will stay in the Changelog_
 
+ Improvements:

+ Additions:

+ Fixes:
    + Don't fold a :U or :D smartmatch from a declared type [66ba2944][60ab773a][62bdf265][34f87ea8][55777664][5c2d3280]
    + RakuAST: don't reduce a smartmatch against a declaration, thunk, or mutable constant [533993a4][13cce58d][274b58ac][fe96ed2a][0601ad84]
    + RakuAST: make a bracketed infix behave as the infix it brackets (fixes Useless use warning) [3334454b][6eb744de][d6107d05]
    + Decide a literal smartmatch the way the literal's ACCEPTS does [33d0242d][357988ea][bc3d6430]
    + RakuAST: set declarator docs at BEGIN time [1f48abb1]
    + RakuAST: parse Int(Str:D) and Int(Array[Int]) as coercion types [a541fb6b]
    + Keep EVAL of a RakuAST node from running its MAIN [69f2b375]

+ Internal:

+ IGNORE&DELETE:
    [c6fff750][71f679eb]


