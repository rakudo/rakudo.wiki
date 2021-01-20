**⚠ Feel free to edit this page.**

New in 2021.01:

Detailed list of individual changes:

  + Removals:
    + 
  + Additions:
    + 
  + Changes:
    + Move to CentOS 7 in binary release linux build [38e69d87]
    + Conversion of a `Str` object to Enum now returns a
      `Failure` object wrapping an `X::Enum::NoValue` instead
      of returning the enum's type object
      [e3a0c32d][28b95813][184079c9][5bc394f6][bcb9a2c9][e44b524e]
  + Efficiency:
    + 
  + Fixes:
    + Fix an obscure error in `&Perl6::Actions::lower_signature` [bef6b4f6]
    + Fix calling programs with spaces in their path on Windows [570372f1][c3d3027d]
  + Internal:
    + Add support for native BOOT arrays for the `dd` routine [4e645ee5]
    + Fix individual running of some test files [74e5212f]
    + Various cleanup and micro-optimization changes

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Other: [357a7f30][f0d64ea5]
    + Minor: 
    + Bumps: [7c37d922][b3367e95][8d480e3e]
    + Merge Commits: [37403199][3beb71cc][4b6b2e07][86fd7f67][1ac6eb5f]
    + Reverts: 