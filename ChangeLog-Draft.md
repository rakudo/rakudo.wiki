**⚠ Feel free to edit this page.**

New in 2019.09:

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
    + …
  + Removals:
    + …
  + Build system:
    + …
  + Efficiency:
    + …
  + Internal:
    + …

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + …
