**⚠ Feel free to edit this page.**

**⚠ TODO rephrase**

New in 2019.02:
  + Fixes:
    + Fixed uncaught processor floating point exception on
        `Rat.round` [11da0fb4]
    + Fixed `$a=~$a` if `use isms <Perl5>` active [df748ea7][af868f84]
    + Made `X::TypeCheck::Assignment` more resilient against strange
        values [a6d8858e]
    + Made `X::Trait::Unknown` more resilient against strange
        values [54fe8a1a]
    + Fixed `.^compose` calls on type stored in a scalar [ab8052dd]
    + Fixed `.^add_attribute` calls with `Attribute` object stored in
        a scalar [bf0dbbe6]
    + Fixed `Parameter.perl` for slurpy parameters [d8b7fabe]
    + Fixed thread safety of some state variables [a5b9fc2d]
    + Fixed `$*EXECUTABLE` path construction after a chdir [5c14916b]
    + Fixed `$*PROGRAM` path construction after a chdir [cebf0cb7]
    + Allow parameterization of parent class in `class` specification
        [35ecfc8e]
    + `IO::Path.dir` throws rather than returns `Failure` to prevent
        silent stuffing [38f4b7b4]
    + Many `.WHICH` methods did not return `ObjAt` types [e50f4f2e]
        [6b401dad][67cbd993][9df09621][0d29768a]
    + Fixed missing redeclaration of bound outer error [23663609]
        [ca8d8afc][4b91610e][537621e4]
    + Fixed a cluster of 'No concretiztion found' errors.
    + Fixed use of a role by its short name in some cases [b3eb3826]
        [9d6e508d]
    + Made sure that `CArray` can be `STORE`d into `Buf`/`Blob`
        [ada116ef][5e5c909d][30fc5146][84ed8548][bfadefaa][05b9aa0d]
        [b394b63c]
    + Made `Baggy`.ACCEPTS signature the same as
        `Setty`.ACCEPTS [37ce147c]
    + Fixed problem with adding to / subtracting negative values from
        `Date` [91ca8275]
    + Fix hang in Channel subscribe/close/drain [9b77459b]
    + Fix Inline::Perl5 failing to load when installed through the
        Staging repository [1c101a04]
    + Fixed line number accuracy [5b231e09]
    + Don't mark $_ container with `is dynamic` in 6.d [33f79fef]
        [3d581c8d][c2e272ef]
    + Made regex literals capture `$/` and `$!` [8ef7c15e][ee2238f7]
        [4a2124a6]
    + Make sure we nqp::create on type objects only [df96fa0f]
    + Fixed "No concretization found" on role-qualified method call with
        inheritance [a6c8180f]
    + Tweak Range.ACCEPTS [46409c07][f3f7c5cb][d904b704]
    + Made CUR uninstall `.bat` wrapper scripts [121ca5fd]
    + Made sure hash slice auto-vivifies using infix metaop [616b757a]
        [e68e38e0]
    + Many improvements to the JS backend [634633be][8f2d9ed0][fc39f5ff]
        [9b20c476][822962da][e233f287][52de9657][6dd723a9][7b053d54]
        [17a2bcca][f7ba400e][ada01420]
    + Various improvements to produced messages [7133b81e][6a8f08b9]
        [89ca56af][8095cead][d499bd4b][f7704267]
  + Additions:
    + Added a candidates method to `CompUnit::Repository::FileSystem`
        and `CompUnit::Repository::Installation`, which acts as the api
        for module lookup. Internals were refactored to use this api for
        module lookup, which fixes some issues as a side effect (i.e.
        old bin scripts being invoked instead of a newer version)
        [2d007bf4][07f62c60][bed3bbd0][a25d5fa4][29d74709][b378a157]
        [d0a3fec9][d533d450][877e7dc0][270b355e][085fa19c][683df8bf]
        [78de05eb][e1ef571e][077f88a5][22021fdd][603010be][27e141cc]
        [ddb6abd0][c868ca9c][339ea850][3999d753][bfff01a5][d998c1ea]
        [83f0fd6c][d39e2fc4][74ccb4c8][67cf829f][92ebc333]
    + Added `$?DISTRIBUTION` to give introspection and IO capabilities
        to the current `Distribution` [32d480ab]
    + Allowed `is Type` trait to handle parameterization like
        `is Set[Int]` [2ed2f398]
    + Make `QuantHashes` parameterizable to limit the type of value that
        can be put in them [0d9e9f34][4bb5c33c][e87b7afb][fe38bdba]
        [bcc8054a][87b71c27][836c18ae][71a19c61]
    + Add `buf8`/`blob8` read-(u)bits / write-(u)bits methods for
        reading/writing any number of **bits** [45a945b5]
    + Provide HLL interface for creating `Signature` and `Parameter`
        objects [f329d6c6][3d3578b6][c4723cba][e116f3ad][3b9fd81d]
        [e4635189][9cd42b1f][86557cfd][d6b1bd2a][9485dd2b][7be075eb]
        [081b15ee][eb50d8ce]
    + Added nqp::const(BINARY_) constants and use them [32c10e3c][420abcb9]
    + Can now specify an `addendum` with `X::Method::NotFound`
        [04dd52f9][b6c8f5ed]
    + Improve error message for adding two `Instant`s [e48712a3][59bafb83]
    + Made `does X::Control` imply throwing to CONTROL [ca177e58]
    + Added a `dynamic-scope` lexical pragma [871cbefc][88c46676][9517c377]
  + Removals:
    + Removed `ComptUnit::Repository::Installation` and `Distribution`
        compatibility shims for old versions of panda and zef [f430518f]
    + Renamed Block/WhateverCode.pos to .POSITIONS [ccf350e4]
  + Build system:
    + Cleaned up Configure.pl (removed Parrot mention, added JavaScript) [efa9f7a9]
    + Added create and remove JavaScript wrappers in
        `ComptUnit::Repository::Installation` [83286e29]
    + Add a `m-spectest5_precompile` to run tests in precompilation
        mode [89fee86a][ec289a6c][bb36f04a]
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
    + Several other `Rat`/`FatRat` optimizations [29d7f709][6dad5caf]
        [395d633d][e29554f5][91f67494]
    + Several improvements with `Date`/`DateTime`/`Instant`/`Duration`
        handling [467394b8][de933656][9f28a423][92956164][3488a65e]
    + Add return type signatures for more optimizing opportunities
        [ef565b2b][66f8ee0f][fb517b29][6af22bc3][30a534d1][2ce79561]
        [7a68df2b][5cf65b57][01d2e11c][26c0e620][0368fe95][e0cd1d99]
        [0797f93e][cbc3e72e][c45d2b82][bb84b66d][50f0bb2b][e58e3764]
    + Fixed a memory leak when a Callable has a definite return
        signature but the actual returned value was Nil [7aa796a9]
    + Made `postcircumfix:<[]>` for `CArray` more than 3x as fast
        [f009cb4a]
    + Made `Rational.floor/ceiling/Int` about 1.1x as fast [cf0a6eaa]
    + Made `Rational.Num` about 1.05x as fast [236351ad]
    + More aggressive lexical lowering and block flattening [e73853a1]
        [c28a0924][685f6cc3][b41e9f57][b0e7e375][5bbaabb9][42024539]
        [2468dea7][cf9e1f59][053f929f][852a593d][871b6f54][401a3547]
        [f741374c][64d08ad6][2a33bb1a][83c2070e][ab7f07db][91a4b3b1]
        [6b44c581][eb3917c2][a4c994f5][31c8fda2][17bf7415][8aa73306]
        [11884e03][87fcda81][19e4ace6][d2df5b80][fcfd51be][541a4f16]
        [6b078a05][7fb098d7][c0f83788][623450d8][08d87f70][f71ca0de]
        [c6053e6a]
    + Many small internal optimizations [6392634f][5540212c][2d704af4]
        [1611795d][cf0a6eaa][236351ad][a904d25a][87698317[93b5e2ef]
        [f2ed3db7][485dec4d][64c88f91][839f28e7][b4d114a3][225d2f96]
        [7dea20ab][df8c5780][50e1ec33][3eeb7276][6392634f][5540212c]
        [7d3b7e11][2d704af4][1611795d][501231ee][a904d25a][87698317]
        [5d707977][eb8561ba][f56e0756]
  + Internal:
    + Added `Rakudo::Internals::ImplementationDetail` role, use to mark
        internal functionality [d248d47e][588037f0]
    + Use `nqp::decodelocaltime` instead of `nqp::p6decodelocaltime`
        [f010ef57]
    + Workaround for strange `when Failure` error [4fd8e873]
    + Moved some constant return values in Num methods to their
        signature [f02bceb7]





<br><br><br><br><br><br>
  + IGNORE&DELETE: [495ac7c0][afccc2c0][daeb7f26][5625ebc1][c47d95f2][4a152da5][3f8fea9b][f976c85e][b20ff803][2b948fc3][05cc8cd5][8591fd28][626a99b1][7674b666][c9e2c63b][335f32ff][08851be1][3a68cc96][d41bc6dd][09c88430][a7620cef][9f956aff][bdc63f0a][35a81d54][0d2658b8]
    + Merge branch 'master' into release-2018.12 [fb4e4f0d]
    + Claim next release [c07cfe7a]
    + Also run blob8.read-(u)bits / buf8.write-(u)bits tests [4fc7bef2]
    + Remove dead code [c869a6ed]
    + Merge branch 'more-local-lowering' [d836ca4d]
    + Merge branch 'lower-topic' [483bb59e]
    + Add tests for R#2143 [f39be10c]
    + Adds README.md to avoid deletion [b0d5d818][1cd7a51b]
    + Merge pull request #2590 from JJ/master [307ae381]
    + Remove Unused p6reprname Ext-Op For MoarVM [7229c674]
    + Merge branch 'more-block-flattening' [4d7cdc0f]
    + Tweak ISSUE_TEMPLATE [095d216a]
    + Change to actual variable name [66f74692]
    + Fix typo in comment [5fcba5b3]
    + Limit is Type[OtherType] parameterization to QuantHashes [8ad750ab]
    + Run S02-names/dynamic-scope.t [8e002618]
    + Remove unneeded line in bare_complex_number [b6030d37]
    + Merge pull request #2630 from MasterDuke17/remove_unneeded_line_in_bare_complex_number [5555bbf0]
    + Fix typo in test description [94995d60]
    + Change to .gitignore [2cd96705]
    + Merge pull request #2654 from JJ/patch-4 [88b35173]
    + Skip 2019.01 [edc39a46]
    + Update copyright years [6e6c288c]
    + Remove commented out code, it's in version control so we can restore it when we need it [a7d7587b]
    + [NQP Bump] 73a1c59fd [MoarVM Bump] Brings 22 c […] [99d30be2]
    + Move some Num constant rvs to their signature [f02bceb7]
    + [NQP Bump] Brings 2 commits [21ae9f3e]
    + Add .^composed meta method to classes [b8a3f9f8]
    + Oops, we already have an "is_composed" method, jnthn++ [963e5d70]
    + Bump to NQP/MoarVM with local debug name support [ba782712]
    + Use new local symbol debug name support [6fe53775]
    + Merge pull request #2660 from ugexe/path-spec-in-error [82fde768]
    + Adjusted for travis build [1f004dce]
    + Merge pull request #2675 from vrurg/issue_2657 [1ff9b14e]
    + Merge pull request #2679 from vrurg/issue_2613 [0e4a10d0]
    + Run S14-roles/typecheck.t [5be7555f]
    + [NQP Bump] Brings 2 commits [db0e3d64]
    + Cleanup Configure.pl [efa9f7a9]
    + Bump NQP to get the latest goodies [51f035c4]
    + [NQP Bump] 19abefc15 [MoarVM Bump] 04982f6e9 F […] [5b62bb1b]
    + Merge pull request #2701 from MasterDuke17/cleanup_Configure.pl_etc [d6563816]
    + Bump NQP revision for NativeCall fixes [f98a70ca]
    + Revert "Add return signatures to Cool where appropriate" [2ce79561][010587db]
    + Add CircleCI config [b27a7381]
    + Add CircleCI badge [176127fe]
    + Remove wasteful build combinations [e223ee05]
    + Run basic `use isms` tests [c9fe9463]
    + Fix build on JVM / JS backend [debe6b6e]