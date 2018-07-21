**⚠ Feel free to edit this page.**

New in 2018.07:

  + SPECIAL NOTES:
    + …
  + Security:
    + …
  + Deprecations:
    + …
  + Fixes:
    + Made `Map.list` return a `List` instead of a `Seq` [60447c6]
    + Improved auto-printing of low-level (non-`Mu`) objects in REPL [9ea427a]
    + Fixed premature `.perl` chopping of data in `X::TypeCheck` message [a79de42]
    + Made `Proc.command` return an immutable `List` instead of `Array` [925c113]
    + Fixed failure to set up encoder/decoder in IO::Handle via `.encoding` call
      in certain cases/encodings [86846ac]
    + Fixed several crashes and bugs involving meta assign operator [b9b0838]
    + Fixed `is required($reason)` [7c349b7]
    + Errors thrown from generated `BUILDALL` no longer shown in backtrace [7a7e5e9]
    + Swapped `QuantHash`.hash/Hash return values [7629820]
    + `Map.WHICH` would not reflect subclasses correctly [199d276]
    + Improved LTA error with `class A is B{` missing whitespace [1956df2][21eb168]
    + It shouldn't be possible to re-initialize a `Map`, this is now enforced [e2bbe3f][35fec8e]
    + Fixed problem in concatenation of 2 `Junction`s [4ef8433]
    + `Test`'s `diag` no longer dies on `Junction`s [5ec2c96]
    + Fixed `.comb` on allomorphs with leading 0's [f8d6a3f][72ccd43]
    + Fixed spelling mistake in error [e2e4218]
    + Fixed roundtrippability of `QuantHash`es [ddf496c 84f60ad]
    + Fixed `Pair.perl` to show containerness [3cbf25e]
    + Fixed sanity check in `BagHash` wrt to assignment of big int values [fd77910]
    + Fixed `Range.roll(*)`/`roll(N)`/`pick(N)` with regards to big ints [b30800c]
    + Also mention "export" as a valid `Variable` `is` trait on failure [e9e8cd5]
  + Additions:
    + Type constraints on constants are now fully enforced [1dea303]
    + Improved auto-coercion of values to `@`- and `%`-sigilled constants
      (the `%`- one requires use of `v6.d.PREVIEW` pragma) [1dea303]
    + Added `X::ParametricConstant` exception [b6cd612]
    + Warn on definition of anonymous sub in `sink` context [d6c0539][08a5421]
    + Make `Routine.perl` more verbose / precise [d6c161b]
    + Expose host and port of IO::Async::Socket.listen via the Tap [cb2ea9328a]
  + Removals:
    + Use of syntax for parameterized constants now throws (such
      constrains were never enforced) [1dea303]
  + Build system:
    + …
  + Efficiency:
    + Made nested meta assign operators 3.9x as fast [b9b0838]
    + Refactor `Map` initialization logic, 1.5x to 4x as fast [6850a64][ae6058c][9f524d0][8f09082][ee800ad]
    + Made `Map.WHICH` about 8x as fast [ac2fa03]
    + Made initialization of native `int` array from a `Range` about 1.7x as fast [5682ee1]
    + Made native `int` array `.sum` between 1.2x and 35x faster [88e913b]
    + Made `Int != Int` about 4x as fast [b236fae]
    + Mark `set()`, `bag()` and `mix()` as `is pure` [c37c3b5]
    + Made `.first()` and `:first(:end)` (without other parameters) about 2x as fast [e6e9daf]
  + Internal:
    + Implemented `Perl6::World.lang-ver-before` for easier language version check [4dcf592]
    + `PseudoStash` "pseudoers" hash is now a native hash [8a8ce95]
    + Simplify `Hash` -> `Map` coercion [c567af7]
    + Add "in sink context" only once [6c62be6]
    + Merge two `CREDITS` entries for "cognominal" [e93032a]
    + Removed `Set`, `Bag`, `Mix` `.clone` special casing [7865bfa]
    + Various `Range` internal changes [6ad096c 806752f]
    + Made `infix:<!=>` for `Ints` consistent with the other infix operators [46e7640]
    + Tighten up some `trait_mod:<is>` signatures [f6209d7]

<br><br><br><br><br><br>
  + Deliberately not logged (IGNORE&DELETE):
    + … [fadc256][0a32c62][ecbf44f][f8f4ae3][c2db40b][9dce633][db5cc06][032c6c0][321306a][4b0f398]
[587cd4f][2177ee2][23045bc][4dcf592][b36f54b][4854c05][dd0cea3][1ad3432][9abc102][7848cdb]
[5a9168e][f830bf3][5a4c95e][ea16138][e4e753b][2a414ae][105f4db][e0e221d]