** ⚠ TODO rephrase, add missing **

New in 2019.10:
  + SPECIAL NOTES:
    + …
  + Security:
    + …
  + Deprecations:
    + …
  + Fixes:
    + Fixed loading of `CORE`s allowing for defining new symbols for new language releases [56af07bf] [dbc871c0]
    + `die` and `fail` now use $! from the calling lexical scope if called without arguments [56af07bf] [dbc871c0]
    + Fixed a bug in `require` with incorrect installation of imported submodules [56af07bf] [dbc871c0]
    + Fix passing of formatter in operations on `Date` objects [971d4bf6]
    + Fix for #2166 [58c2d649]
    + Fix for rakudo/rakudo#2178 [da65fb5b]
    + Fixed a bug when a wrapped method is called first [2e915d74]
    + Make socket family handling portable [16607d3f][17f66039][39b04dc9]
    + Fix for R#3035 [eb88e64e][fcf1f761][a46c414f]
    + Propagate laziness in KeyValue/Pair Iterators [abbd1285]
    + …
  + Changes:
    + [6.e] Pseudo-packages now return `Failure` for a missing symbol (was `Nil`) [56af07bf] [dbc871c0]
    + `EVAL` doesn't wrap evaluated code into own `CORE` context but shares the one used by the calling scope. It also means that `use v6.X` statement is not effective inside `EVAL`s anymore [56af07bf] [dbc871c0]
    + …
  + Additions:
    + [6.e] `LEXICAL::` pseudo-package includes all symbols visible in the lexical scope, including dynamic symbols from caller chain [56af07bf] [dbc871c0]
    + [6.e] `SETTING::` pseudo-package includes all symbols from all available `CORE`s [56af07bf] [dbc871c0]
    + [6.e] `UNIT::` pseudo-package includes all lexicals visible at unit level [56af07bf] [dbc871c0]
    + [6.e] Symbol binding is now possible for all pseudo-packages [56af07bf] [dbc871c0]
    + Individual language-release `CORE`s are now accessible via `CORE::v6<rev>` namespaces. [6a885908]
    + Added `nqp::p6client*` family of ops for finding first Perl 6 caller from different package and determining its language version. [86525a3b]
    + Individual language-release `CORE`s are now accessible via `CORE::v6<rev>` namespaces. [6a885908]
    + Added `nqp::p6client*` family of ops for finding first Perl 6 caller from different package and determining its language version. [86525a3b]
    + …
  + Removals:
    + …
  + Build system:
    + Don't throw errors when building from a release archive [78c05c12]
    + Fix installation to `/usr` [1e0220ff]
    + Replace build runner script with a native executable [93669907][f1170895][0365662e][f7f9b1fc][ceb457e1][12d9e34a]
    + Replace nqp script with a native executable [abc072cd]
    + Set up process for binary releases [34273916][1c764404][f7b4d71f]
    + Add `--nqp-home` and `--perl6-home` configure options to set custom home dirs [e16e61a8]
    + Remove `--libdir` configure option [cdd57cd0]
    + Don't create folders outside the build directory during the build [cbd1dc27]
    + Minor build system fixes [165f3fbf][3d5c5517][579ac66e][d487cd85][c2808b32][cfb0a267]
    + General build system cleanup [90de22f8][983c3985][4ce5b7c5][ff9272b1][608c6cdc][9fefa336]
  + Efficiency:
    + NativeCall: no need to create lots of Int/Num to "CArray.allocate" [f44c14c3]
    + NativeCall: turns out CArray nulls itself out when resizing [82fc4e57]
    + Many small internal optimizations [af108863]
    + …
  + Internal:
    + Reduce .moarvm size by replacing `die X::Foo.new` by `X::Foo.new.throw` [6d8f4050][88dfe55c]
    + Add `Sprintf.pm6` stub for development convenience [4bd25bf5]
    + Bump NQP for default-int [290cd792][5876d38a][62e2555e][1e4d3ac4][cf6f6d92]
    + Optimizer: Don't use Int*Ref in first arg of if/unless/while/until [84ee0c8c]
    + …

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Merges [99e60a22][085ed2f5][8728730e][cde40557][ee584d29][0eee9a95][84b3e9fd][c4e80486][1fef7838][26696e49]
    + More merges [6e24ad57][21655061][6fff0c03][a830b15c][82405159][7a0bfd4f][93d3b3f6][b58b3b91][9b214033][7d8cba1c][d6985fd6][669a3b9f][db5214c5][aba44e23][20e74837][4357739a][3f610d16][357e1c49][4eb4c0c7][152d3c5b][9b0432d8][c112ac12][f66c238f][9b183ccd][d1f9d284][9457aeeb][1d526835][8abd2aaf][bc45af3b][f1bcf98c][22702ea3][38aa128c][ad51a3a2][678372e0][a7302f0a][040354f5][15d9c937][ef9d1354][0fbf92ca][1463ce02][2a5b642d][ac707d2a][d1c1afd5][6051e129][7a8bb0be][aa43bd55][d549e7e7][71646ead][bba92c02][db7af3e7][e5142619][10ded7c9][2b52e0f5][636888c6][f98045b2][3f699e26][9ea523dd][84b8b9b9][8e8868a2][7a8c5ebe][f53c8288][497c9e07][0455f42e][c757ada6][0f3c59c7][a222a7a2][34519db5][6b2739a8][480271eb][66e0561f][7cf2481d][59e683f6][fce96423][b6bbc364][ef2ee791][827aa6ee][7dede2d3][2bc3ac4b][7e5bd319][ebf5ff1f][6960e7d6][d00674b3][168c9c2f][d420f300][8ea57163][c70b0d77][186dc027][6a1f6818][df657a35][bfaec974][29f1b803][9e75874b][db849a65][2058cfbb][b45d99d4][cfc0f46c][afbe64a4][4b2a45ff]
    + NQP bumps [50cf6779][7466d3fa][dcf8c16d][960e3b26][b0c2a117]
    + Reverts:
    + Optimizer: Direct assignment between native vars don't need refs [80bf3d00]
    + Revert "Optimizer: Direct assignment between native vars don't need refs" [d7829b77]
    + Protect List from freezing on self-recursion [edbcd759]
    + Revert "Protect List from freezing on self-recursion" [bfe46137]
    + Fix another MOP-related StrLexRef serialization bug [9b181a70]
    + Revert "Fix another MOP-related StrLexRef serialization bug" [c1ccff82]
    + .samemark: Support emoji, flags and Prepend [91cd4011]
    + Revert ".samemark: Support emoji, flags and Prepend" [efd7146c]
    + Further refine test for showing message [7668301d]

    + Other stuff:
    + Removed extra spaces before signatures [f5e40b2f]
    + Intermidate results, hit multi-dispatch proto choosing bug [e297418e]
    + Intermidiate commit [b959ec9b]
    + Got working model for the new subset behavior [09242aa7]
    + Remove debug leftovers [631a5e98]
    + Activate nominalization for 6.e [bc093fab]
    + Nearly final implementation for 6.e [995c6424]
    + Clean up [51f2f13b]
    + Intermediate state commit [f753efe1]
    + Cleanup up test [630995c7]
    + Update CREDITS [9632dc21]