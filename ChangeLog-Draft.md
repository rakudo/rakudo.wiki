**⚠ Feel free to edit this page.**

New in 2018.08:
  + SPECIAL NOTES:
    + …
  + Security:
    + …
  + Deprecations:
    + …
  + Fixes:
    + Made `Map.list` return a `List` instead of a `Seq` [60447c62]
    + Improved auto-printing of low-level (non-`Mu`) objects in REPL [9ea427a3]
    + Made `Proc.command` return an immutable `List` instead of `Array` [925c1134]
    + Fixed failure to set up encoder/decoder in IO::Handle via `.encoding` call
      in certain cases/encodings [86846ac5]
    + Fixed several crashes and bugs involving meta assign operator [b9b0838d]
    + Fixed `is required($reason)` [7c349b7e]
    + Errors thrown from generated `BUILDALL` no longer shown in backtrace [7a7e5e96]
    + Swapped `QuantHash`.hash/Hash return values [76298204]
    + `Map.WHICH` would not reflect subclasses correctly [199d276b]
    + Improved LTA error with `class A is B{` missing whitespace [1956df25][21eb168c]
    + Improved LTA error with `Array[42]` and other parameterization errors [08b449e]
    + It shouldn't be possible to re-initialize a `Map`, this is now enforced [e2bbe3f0][35fec8e0]
    + Fixed problem in concatenation of 2 `Junction`s [4ef8433a]
    + `Test`'s `diag` no longer dies on `Junction`s [5ec2c96e]
    + Fixed `.comb` on allomorphs with leading 0's [f8d6a3f4][72ccd432]
    + Fixed spelling mistake in error [e2e42181]
    + Fixed roundtrippability of `QuantHash`es [ddf496c7][84f60ada]
    + Fixed sanity check in `BagHash` wrt to assignment of big int values [fd779109]
    + Fixed `Range.roll(*)`/`roll(N)`/`pick(N)` with regards to big ints [b30800c8]
    + Also mention "export" as a valid `Variable` `is` trait on failure [e9e8cd55]
    + Make sure that onlystar Routines cannot be optimized away when wrapped [434ede4][1188f80]
    + Improved error on `!%h<a>:exists`, now suggests using `%h<a>:!exists` [9a45b2b]
    + Improved error on `sub infix:{"foo"}` [d60be5e]
  + Additions:
    + Type constraints on constants are now fully enforced [1dea3034]
    + Improved auto-coercion of values to `@`- and `%`-sigilled constants
      (the `%`- one requires use of `v6.d.PREVIEW` pragma) [1dea3034]
    + Added `X::ParametricConstant` exception [b6cd6122]
    + Warn on definition of anonymous sub in `sink` context [d6c05395][08a54212]
    + Make `Routine.perl` more verbose / precise [d6c161ba]
    + Expose host and port of IO::Async::Socket.listen via the Tap [cb2ea932]
    + Can now also mixin roles on attributes, aka `has %.a does Foo` [3158ae7]
    + Mention `-V` as a valid command line parameter [b5e92a5]
  + Removals:
    + Use of syntax for parameterized constants now throws (such
      constrains were never enforced) [1dea3034]
  + Build system:
    + …
  + Efficiency:
    + Made nested meta assign operators 3.9x as fast [b9b0838d]
    + Refactor `Map` initialization logic, 1.5x to 4x as fast [6850a64f][ae6058ce][9f524d0a][8f090821][ee800ada]
    + Made `Map.WHICH` about 8x as fast [ac2fa03b]
    + Made initialization of native `int` array from a `Range` about 1.7x as fast [5682ee1f]
    + Made native `int` array `.sum` between 1.2x and 35x faster [88e913b6]
    + Made `Int != Int` about 4x as fast [b236faec]
    + Mark `set()`, `bag()` and `mix()` as `is pure` [c37c3b59]
    + Made `.first()` and `:first(:end)` (without other parameters) about 2x as fast [e6e9daf1]
    + Also optimize `for N..M {` where `N` or `M` are `my constant \foo = 42` [c603340]
    + Speed up subbuf by using the new nqp::slice op [4e56ce9]
  + Internal:
    + Implemented `Perl6::World.lang-ver-before` for easier language version check [4dcf5929]
    + `PseudoStash` "pseudoers" hash is now a native hash [8a8ce95e]
    + Simplify `Hash` -> `Map` coercion [c567af73]
    + Add "in sink context" only once [6c62be62]
    + Merge two `CREDITS` entries for "cognominal" [e93032a9]
    + Removed `Set`, `Bag`, `Mix` `.clone` special casing [7865bfa6]
    + Various `Range` internal changes [6ad096c8][806752fb]
    + Made `infix:<!=>` for `Ints` consistent with the other infix operators [46e7640f]
    + Tighten up some `trait_mod:<is>` signatures [f6209d73]
    + Need 3G to build on JVM [8feb13c]
    + Convert nqp::getstrfromname to nqp::strfromname [4522132]
<br><br><br><br><br><br>
  + Deliberately not logged (IGNORE&DELETE):
    + … [fadc2563][0a32c621][ecbf44fb][f8f4ae31][c2db40b7][9dce6331][db5cc063][032c6c0b][321306a2][4b0f3985]
[587cd4f9][2177ee23][23045bc8][4dcf5929][b36f54b4][4854c05c][dd0cea31][1ad34320][9abc1021][7848cdb4]
[5a9168e7][f830bf34][5a4c95e7][ea161384][e4e753b0][2a414aee][105f4db3][e0e221d4][b5a74398][3cbf25e0]
[ee44d4b4][72c8cf68]