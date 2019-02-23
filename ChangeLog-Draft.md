**⚠ Feel free to edit this page.**

New in 2019.02:

  + SPECIAL NOTES:
    + …
  + Security:
    + …
  + Deprecations:
    + …
  + Fixes:
    + Fixed uncaught processor floating point exception on `Rat.round` [11da0fb4]
    + Fixed `$a=~$a` if `use isms <Perl5>` active [df748ea7][af868f84]
    + Made `X::TypeCheck::Assignment` more resilient against strange values [a6d8858e]
    + Made `X::Trait::Unknown` more resilient against strange values [54fe8a1a]
    + Fixed `.^compose` calls on type stored in a scalar [ab8052dd]
    + Fixed `.^add_attribute` calls with `Attribute` object stored in a scalar [bf0dbbe6]
    + Fixed `Parameter.perl` for slurpy parameters [d8b7fabe]
    + Fixed thread safety of some state variables [a5b9fc2d]
    + Fixed `$*EXECUTABLE` path construction after a chdir [5c14916b]
    + Fixed `$*PROGRAM` path construction after a chdir [cebf0cb7]
    + Make error for incorrectly parameterizing `Blob`/`Buf` less LTA [7133b81e]
    + Allow parameterization of parent class in `class` specification [35ecfc8e]
    + `IO::Path.dir` throws rather than returns `Failure` to prevent silent stuffing [38f4b7b4]
    + Many `.WHICH` methods did not return `ObjAt` types [e50f4f2e][6b401dad][67cbd993][9df09621][0d29768a]
[ca8d8afc]
      [4b91610e][537621e4]
    + Fixed a cluster of 'No concretiztion found' errors.
    + Fixed use of a role by its short name in some cases [b3eb3826][9d6e508d]
    + Made sure that `CArray` can be `STORE`d into `Buf`/`Blob` [ada116ef][5e5c909d][30fc5146][84ed8548][bfadefaa]
[05b9aa0d][b394b63c]
    + Made `Baggy`.ACCEPTS signature the same as `Setty`.ACCEPTS [37ce147c]
    + Fixed problem with adding to / subtracting negative values from `Date` [91ca8275]
    + …
  + Additions:
    + Add a candidates method to `CompUnit::Repository::FileSystem` and `CompUnit::Repository::Installation`, which acts as the api for module lookup. Internals were refactored to use this api for module lookup, which fixes some issues as a side effect (i.e. old bin scripts being invoked instead of a newer version) [2d007bf4][07f62c60][bed3bbd0][a25d5fa4][29d74709][b378a157][d0a3fec9][d533d450][877e7dc0][270b355e][085fa19c][683df8bf][78de05eb][e1ef571e][077f88a5][22021fdd][603010be][27e141cc][ddb6abd0][c868ca9c][339ea850][3999d753][bfff01a5][d998c1ea][83f0fd6c][d39e2fc4][74ccb4c8][67cf829f][92ebc333]
    + Add `$?DISTRIBUTION` to give introspection and IO capabilities to the current `Distribution` [32d480ab]
    + Allow `is Type` trait to handle parameterization like `is Set[Int]` [2ed2f398]
    + Make `QuantHashes` parameterizable to limit the type of value that can be put in them [0d9e9f34][4bb5c33c][e87b7afb][fe38bdba][bcc8054a][87b71c27][836c18ae]
    + Add `buf8`/`blob8` read-(u)bits / write-(u)bits methods for reading/writing any number of **bits** [45a945b5]
    + Provide HLL interface for creating `Signature` and `Parameter` objects [f329d6c6][3d3578b6][c4723cba][e116f3ad][3b9fd81d][e4635189][9cd42b1f][86557cfd][d6b1bd2a][9485dd2b][7be075eb][081b15ee][eb50d8ce]
    + Added nqp::const(BINARY_) constants and use them [32c10e3c][420abcb9]
    + Can now specify an `addendum` with `X::Method::NotFound` [04dd52f9][b6c8f5ed]
    + Improve error message for adding two `Instant`s [e48712a3][59bafb83]
    + …
  + Removals:
    + Remove `ComptUnit::Repository::Installation` and `Distribution` compatibility shims for old versions of panda and zef [f430518f]
  + Build system:
    + Cleanup Configure.pl (remove Parrot mention, add JavaScript) [efa9f7a]
    + Create and remove JavaScript wrappers in `ComptUnit::Repository::Installation` [83286e2]
    + …
  + Efficiency:
    + Make comparisons with `Rat`s 1.4x to 15x as fast [c11e7e6b][4fecb72a]
    + Make `Map`/`Hash.sort` about 11x faster [8ae4310e][edb53081]
    + Coercion of `Int` to `Rat`/`FatRat` 4x as fast [92321beb]
    + Make negation of `Rat`/`FatRat` about 3x as fast [d195e146]
    + Make `Buf`/`Blob.gist` about 2.5x as fast [6d58e0b0]
    + Stringification of `Rat`/`FatRat` 1.2x to 2.2x as fast [5c0ac4db]
    + Make `unival()` about 2x as fast [08ae9bfc][27332f04]
    + Make constraint check on `UInt` 15% faster [922d41b3]
    + Make `Str.trim-trailing` about 10% faster [304feae9]
    + Several other `Rat`/`FatRat` optimizations [29d7f709][6dad5caf][395d633d][e29554f5][91f67494]
    + Several improvements with `Date`/`DateTime`/`Instant`/`Duration` handling [467394b8][de933656][9f28a423][92956164][3488a65e]
    + Add return type signatures for more optimizing opportunities [ef565b2b][66f8ee0f][fb517b29][6af22bc3][30a534d1][2ce79561][7a68df2b][5cf65b57][01d2e11c][26c0e620][0368fe95][e0cd1d99][0797f93e][cbc3e72e][c45d2b82][bb84b66d][50f0bb2b][e58e3764]
    + Many small internal optimizations [6392634f][5540212c][2d704af4][1611795d][cf0a6eaa][236351ad][a904d25a][87698317[93b5e2ef][f2ed3db7][485dec4d][64c88f91][839f28e7][b4d114a3][225d2f96][7dea20ab][df8c5780][50e1ec33][3eeb7276]
    + Fix a memory leak when a Callable has a definite return signature but the actual returned value was Nil [7aa796a9]
    + …
  + Internal:
    + Added `Rakudo::Internals::ImplementationDetail` role, use to mark internal functionality [d248d47e][588037f0]
    + Run basic `use isms` tests [c9fe9463]
    + Use `nqp::decodelocaltime` instead of `nqp::p6decodelocaltime` [f010ef57]
    + Fix build on JVM / JS backend [debe6b6e]
    + Workaround for strange `when Failure` error [4fd8e873]
    + Move some constant return values in Num methods to their signature [f02bceb]
    + …

<br><br><br><br><br><br>
  + IGNORE&DELETE: [495ac7c0][afccc2c0][daeb7f26][5625ebc1][c47d95f2][4a152da5][3f8fea9b][f976c85e][b20ff803][2b948fc3][05cc8cd5][8591fd28][626a99b1][7674b666][c9e2c63b][335f32ff][08851be1][3a68cc96][d41bc6dd][09c88430][a7620cef][9f956aff][bdc63f0a][35a81d54][0d2658b8]
    + …