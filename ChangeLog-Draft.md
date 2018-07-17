**⚠ Feel free to edit this page.**

Deliberately not logged:
fadc256 0a32c62 ecbf44f f8f4ae3 c2db40b 9dce633 db5cc06 032c6c0 321306a 4b0f398
587cd4f 2177ee2 23045bc 4dcf592 b36f54b 4854c05 dd0cea3 1ad3432 9abc102 7848cdb
5a9168e f830bf3 5a4c95e ea16138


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
  + Additions:
    + Type constraints on constants are now fully enforced [1dea303]
    + Improved auto-coercion of values to `@`- and `%`-sigilled constants
      (the `%`- one requires use of `v6.d.PREVIEW` pragma) [1dea303]
    + Added `X::ParametricConstant` exception [b6cd612]
  + Removals:
    + Use of syntax for parametarized constants now throws (such
      constrains were never enforced) [1dea303]
  + Build system:
    + …
  + Efficiency:
    + Made nested meta assign operators 3.9x as fast [b9b0838]
  + Internal:
    + Implemented `Perl6::World.lang-ver-before` for easier language version check [4dcf592]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + …