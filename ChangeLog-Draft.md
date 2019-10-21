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
    + …
  + Efficiency:
    + …
  + Internal:
    + Reduce .moarvm size by replacing `die X::Foo.new` by `X::Foo.new.throw` [6d8f4050][88dfe55c]
    + Add `Sprintf.pm6` stub for development convenience [4bd25bf5]
    + …

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + …