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
    + …
  + Internal:
    + Reduce .moarvm size by replacing `die X::Foo.new` by `X::Foo.new.throw` [6d8f4050][88dfe55c]
    + Add `Sprintf.pm6` stub for development convenience [4bd25bf5]
    + …

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Merges [99e60a22][085ed2f5][8728730e][cde40557][ee584d29][0eee9a95][84b3e9fd][c4e80486][1fef7838][26696e49]
    + NQP bumps [50cf6779][7466d3fa][dcf8c16d][960e3b26][b0c2a117]