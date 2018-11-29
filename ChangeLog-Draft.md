**⚠ Feel free to edit this page.**

**⚠ TODO reword & reorder**

New in 2018.11:
  + SPECIAL NOTES:
    + `use v6.d` is now the default [46ef0ea0]
  + Deprecations:
    + Deprecated `.path`/`.args` in Proc::Async, use `.command` instead [45bbc946]
  + Fixes:
    + Fixed `$*PERL.version` to always report the right version [c9ecfb7a]
    + Provided a stable `.WHICH` for `Map` [4e0a1c24][052067fd]
    + Made sure `DEPRECATED` reports location correctly when using `:up` [8561d0ae]
    + Object hashes and `QuantHash`es can now be used with metaops [Hyper refactor]
    + Re-initialization on some types of arrays was incomplete [f1fa5adf][7262b4e8][49f07abe]
    + The `.values` method can now be used to change values in object hashes [a728bb2d]
    + Metaops indicated by `&[+=]` syntax did not fast path in hyper ops [e7ce194a]
    + Consistify :U.pairup with :D one by returning a Seq [d73272e4]
    + Added type constraints to port numbers in IO::Socket::Async [547f28ba]
    + Fixed literal `\` in `tr///` [85107ec0]
    + Fixed an add/remove race in `Supplier::Preserving` [68d79e70]
    + Fixed tap add/remove race in `Supplier` [7ee1f3c5]
    + Check if a class can .STORE before .newing it [63ae9dcc]
    + Fixed `Match.^roles` [becbdeb9]
    + Fixed missing path volume after `..` is resolved [8854bbd3]
    + Fixed shaped dynamic var (my %*a{Int}) [bcdf87a6]
    + Made `my @a is Blob / Buf = ...` work [762c708f]
    + Gave 6.d correct `is rw` Proxy semantics [7d37f9aa]
    + Many improvements to the JS backend [32b7c089][f35dd301][9457f7e5]
        [ea69c0a0][0e4969fe][9df074ba][78389aa2][1ef62aca][f460ad1a][cbbe16ed]
    + Improve error message when using placeholders with methods [deae5bcd]
        [0896c301][48093d0d][0bda7dc1][90103f6d][68b44e33][8549c4c1]
    + Various improvements to produced messages [e6758492][15c16e35]
  + Additions:
    + Implemented `X::Language::TooLate` [3365094f]
    + `$*COLLATION.set` is no longer experimental [20c41ca5]
    + Dynamic variable `$*FOLDING` is set to when running code at compile time for constant folding [cec1f511]
    + `QuantHash`es now properly report `.of` and `.keyof`, so they can be recognized as object hashes [8b93ec9f]
  + Removals:
    + Removed unspecced `.allowed` attribute in `Pod::Block::Code` [5aba3e96]
    + Set operators `(<+)`, `≼`, `(>+)`, `≽` now die when used [951303f9][7a1a1868][81474bf9][5598f37d]
    + `Associative >>op<< Iterable` now dies, as the results are indeterminate due to random hash key order [Hyper refactor]
  + Build system:
    + Fixed make install target for JVM [f81146ae]
    + Fixed `t/*/*.t` rule in generated Makefile [d2c7e327]
    + Made running timing based tests optional [72b896c8]
  + Efficiency:
    + Hyper operator refactor makes many things like
        `%h >>+>> 1` 1.3x to 8x as fast [bfe2ad63][130cc817][0bc72e05]
          [75c9456a][ec2848c4][f06e8582][73eb297f][194daab7][a575effe]
          [c50cf82a][1a2b39dc][307a98bd][843118ea][6208c266][9221c08d]
          [c03e71d5][78f64203][fa5215b6][d5a751d9][674a0837][8fa72681]
          [80edefcf][cf5c8a09][534d8f65][7fad12b0][800d8fbb][c3f03e67]
          [1ed2b098][21434dda][234e298b][e8285c01][32ab0d30][90ac0940]
          [f7007ac0][dc67ee75][cae9847e][481dbf92][c4445649][19f0c842]
          [86ce4f4e][50f2207b][2e5be5b8][1b7253df][64a47d87][005261a4]
          [10693d16]
    + Made `Hash`/`Map` slices about 5x as fast [6fe27894][b83179f0]
        [c4da4c7e][9a2c4b44]
    + Optimized various operations on `Date` and `DateTime` making
        them up to 3x as fast [11cb4fac][b6292fe9][08fac045][98d07cf6]
        [b463746d][bf3eb8ec][a11d599f]
    + Made `Int eqv Int` 3x and `int eqv int` 5x as fast [fb9a0454][94dd0a41]
    + Made `ObjAt` `eqv` `ObjAt` also faster [5120d3d2]
  + Internal:
    + Mod CORE.d setting compilation to propagate indicator flags [4a6d9108]
    + Made sure we don't add object to serialization context more than once [3995e423]
    + Use signature to return constant value [5f1a81e0]
    + Various internal optimizations [1766435a][8e858c8d][00eb7b85][0fa6988c][bf3575cc][18ded174]

    + Get rid of MAST [edc4c054]
    + Take the list ouf of MAST::InstructionList [6aafe18d]
    + Get rid of push_ilist [f8be2fa0]
    + Get rid of all unused @ops lists [656a8045]
    + Bump NQP version to get new mbc backend [bb43acdb]

    + Add Hash.STORE(\keys,\values) [faa19ab9]
    + Introducing R:I.AssociativeIterableKeys [6fe27894]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + [4af55fb6][4c05a0b1][8a6c38bf][f04c6c34][adc96837][20d50e07][c04d5b77]
      [7dc152ec][20412b06][d28545d6][3416f23b][dd3db782][549f53e4][0bdf5180][d5c3c495][09cceb98][bf2e2792][b0a2ce76][76d2fde4][044517e9][43ac3277]
      [84039f96][1c1df2be][b46e335d][a4e7e8ed][f1c03c65][b685036b][1c1527f4][125789ae][8a260257][316ad525][d3f0286c][7a85985d][5a932f36][3a412be2][92aa4a52][8ea13823][71ba9668][b0992669][7b9e1beb][23596540][7d4b57de][5522ee90][5720ef22][d964e8ea][2eb43ab9][b9ff63ca][b2a976c0]
      [b8176dc5][9ac581bc][4d8d897b][21f11a3f][0d5a8132][50f0fce9][21b0a3a6][0dc6efd6][8e27d5f5][3b460ae9][7a82deb6][0d317f27]