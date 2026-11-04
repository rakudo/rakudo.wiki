New in 2026.11:

## Release Announcement

_any notes for release announcement_

## Commit listing

_Actual commits for changelog - combine where possible. Actual commit IDs will be removed in the announcement, will stay in the Changelog_
 
+ Improvements:
    + Make lists consisting of just Int/Str/Num up to 2.1x as fast [73c91568]
    + Make RakuAST::Name.is-identifier a bit faster [17827021]
    + Add support for Unicode 18.0 [21607b37][9f2f8a37]
    + Bump Żmij to v1.2 [7d98fe92]

+ Additions:

+ Fixes:
    + Fix line number annotations in the remote debugger [11ac8bea][61840cfd]
    + .clone with twiddles can now handle native unsigned integer attributes[9adc19cb]
    + Any.AT-POS(Int:D) wasn't returning a container when it should [cfb221c3]
    + Make `dd` properly report about the current scope [7373bf69]
    + Fix support for `shell` on Windows MSYS2 [c5d06d2e]
    + Don't fold a :U or :D smartmatch from a declared type [66ba2944][60ab773a][62bdf265][34f87ea8][55777664][5c2d3280]
    + RakuAST: don't reduce a smartmatch against a declaration, thunk, or mutable constant [533993a4][13cce58d][274b58ac][fe96ed2a][0601ad84]
    + RakuAST: make a bracketed infix behave as the infix it brackets (fixes Useless use warning) [3334454b][6eb744de][d6107d05]
    + Decide a literal smartmatch the way the literal's ACCEPTS does [33d0242d][357988ea][bc3d6430]
    + RakuAST: set declarator docs at BEGIN time [1f48abb1]
    + RakuAST: parse Int(Str:D) and Int(Array[Int]) as coercion types [a541fb6b]
    + Keep EVAL of a RakuAST node from running its MAIN [69f2b375]
    + RakuAST: only leave the scope for a heredoc body after a closing brace [a0433344]
    + RakuAST: treat a WhateverCode operand of a short circuit as a value [fdb0d563][20096c92][3a872128][1c25287e][9d806754][5c20512f][0f43d902][1c970ff0][df0de9ae][feb3b4f8][6ab77a19][a63762da][1ec70229]
    + Refuse a hash shape that is not a single type [5246e200][2a2afaf4][f20534cb][a3cd3e49][5c6e8b53]
    + RakuAST: instantiate a generic array or hash where it is declared [a61b582d]
    + RakuAST: prime a Whatever under a meta-operator as any operator does [31d48fde]

+ Internal:

    + Various RakuAST speed/maintainability improvements [83baac0d][2191a57a][6611063c][9c778647][aff385f3][c62dc64d][9bb53f07][fdab3016][c4f48ce9][d985b897][6f5479cb][59eafee5][d898bc6d][5ffa9075][a3e36863][4872dd89][8d60a827][fba5df08][72076fa9][db8e2b41][d9a5d7dd][1ca0a100][8bc8f978][bb691c09][0138d1dd][dfebad8a][88211044][dc339a5d][aa1262d2][f8134ffb][b0bdeead][0b9326d7][83fad92f][c1920c09][2982e56e]
    + Other core speed/maintainability improvements [e98da4e0]
    + Fix named argument in helper script [a7cbac9e]
    + Optimized accesses to $?CLASS in NQP [e77aaaef][50379ea2]

+ IGNORE&DELETE:
    [c6fff750][71f679eb][629bd7e6][8531d41b][5136581f][5ffa9075][25984bbe][afee7d8d][549c2223]



