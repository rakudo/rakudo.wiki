**⚠ Feel free to edit this page.**

New in 2021.03:

  + Additions:
    + The `Pod::To::Text` module's output supports rendering of multi-level lists now [76dab72f]
  + Changes:
    + Make `printf` directive error more descriptive [171d3c42]
  + Efficiency:
    + Make sorting and related infix operators about 2x as fast [70a8e366][d61d9836][b2ae599a][0ad991e4][599b6ea5][afab11e6][9ad47170][7f2dba7a]
    + Make `>>.` construct slightly faster by skipping one level of indirection [3d2940af]
    + Make `BagHash.add` a few percent faster [7c0a556e]
    + Make `xx` on a constant value about 5% faster [bf67b1f7]
  + Fixes:
    + Fix single item assignment at `List` creation (`my @l is List = 'foo'` now produces a correct result) [d40c8cd1]
    + `Kernel.signals` no longer returns unwanted extraneous data [d3aab833]
    + Fixed `.of` method on type objects [ee5244b2]
    + Set up proper precedence info for a number of infix operators [ceac5217][affdd058]
    + Fix hypering on `Map` [b21bb5ab]
    + Fix hypering when using `next` [d18653c4]
    + Fix containerization on hypering [722c2c97]
    + Various internal documentation updates / fixes [7f0ababc][6c1b02ec][9b071642][0e957a66][9b22e51b][09d27c32]
  + Internal:

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Other: [357a7f30][f0d64ea5][4fb9c19b] [d525dbe3] [be53b8ac] [21e5be64] 
    + Minor: [8d331ec0]
    + Bumps: [7c37d922][b3367e95][8d480e3e][9894af71][0a25b126][291cc5f3]
    + Merge Commits: [37403199][3beb71cc][4b6b2e07][86fd7f67][1ac6eb5f][5df809e2][94d685d9][f8986324][a13ea269][34312495][81c5f0ca][927fa332][e7a46bc0][00ecefb8][9152a0cc][583ce30c][5a389c72]
    + Reverts: [754b2850][eb1eabf6][9e13ace8][97172607][b3bdae1d][6e697c07][f627ccb9][0f5272cd]