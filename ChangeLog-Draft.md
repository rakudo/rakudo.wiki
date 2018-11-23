**⚠ Feel free to edit this page.**

New in 2018.11:

  + SPECIAL NOTES:
    + …
  + Security:
    + …
  + Deprecations:
    + …
  + Fixes:
    + Provide a stable `.WHICH` for `Map` [4e0a1c24][052067fd]
    + Make sure `DEPRECATED` reports location correctly when using `:up` [8561d0ae]
    + Improved immutable assign error [e6758492]
    + Properly test for compile time error [2eb43ab9]
    + Object hashes and `QuantHash`es can now be used with metaops [Hyper refactor]
    + Re-initialization on some types of arrays was incomplete [f1fa5adf][7262b4e8][49f07abe]
    + The `.values` method can now be used to change values in object hashes [a728bb2d]
    + Metaops indicated by `&[+=]` syntax did not fast path in hyper ops [e7ce194a]
    + …
  + Additions:
    + Dynamic variable `$*FOLDING` is set to when running code at compile time for constant folding [cec1f511]
    + `QuantHash`es now properly report `.of` and `.keyof`, so they can be recognized as object hashes [8b93ec9f]
    + …
  + Removals:
    + Set operators `(<+)`, `≼`, `(>+)`, `≽` now die when used [951303f9][7a1a1868][81474bf9][5598f37d]
    + `Associative` >>op<< `Iterable` now dies, as the results are indeterminate due to random hash key order [Hyper refactor]
    + …
  + Build system:
    + …
  + Efficiency:
    + Hyper operator refactor makes many things like `%h >>+>> 1` 1.3x to 8x as fast [bfe2ad63][130cc817][0bc72e05][75c9456a][ec2848c4][f06e8582][73eb297f][194daab7][a575effe][c50cf82a][1a2b39dc][307a98bd][843118ea][6208c266][9221c08d][c03e71d5][78f64203][fa5215b6][d5a751d9][674a0837][8fa72681][80edefcf][cf5c8a09][534d8f65][7fad12b0][800d8fbb][c3f03e67][1ed2b098][21434dda][234e298b][e8285c01][32ab0d30][90ac0940][f7007ac0][dc67ee75][cae9847e][481dbf92][c4445649]
[19f0c842][86ce4f4e][50f2207b][2e5be5b8][1b7253df][64a47d87][005261a4][10693d16]
    + Make `Hash`/`Map` slices about 5x as fast [6fe2789][b83179f0][c4da4c7e][9a2c4b44]
    + Optimize various operations on `Date` and `DateTime` making them up to 3x as fast [11cb4fac][b6292fe9][08fac045][98d07cf6][b463746d][bf3eb8ec][a11d599f]
    + Make `Int` `eqv` `Int` 3x and `int` `eqv` `int` 5x as fast [fb9a0454][94dd0a41]
    + Make `ObjAt` `eqv` `ObjAt` also faster [5120d3d2]
    + …
  + Internal:
    + Make sure we don't add object to serialization context more than once [3995e423]
    + Use signature to return constant value [5f1a81e0]
    + Various internal optimizations [1766435a][8e858c8d][00eb7b85][0fa6988c][bf3575cc][18ded174]
    + …

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + …