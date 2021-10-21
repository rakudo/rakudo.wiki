**⚠ Feel free to edit this page.**

New in 2021.10:

  + Additions:
    + Introduce a new dispatch mechanism, including more general
      and efficient handling of 
      see https://6guts.wordpress.com/2021/09/29/the-new-moarvm-dispatch-mechanism-is-here/
      
  + Changes:
    + De-unicodify `Raku` and `Rakudo` in the welcome message [ba15173f]
  + Efficiency:

  + Fixes:
    + Fix displaying a warning when using `is` routine from the `Test` module
      when comparing objects where calling `.Str` is impossible [69aaa424]
    + Prevent heredocs from improperly using block variables when continuing after the block [308d685](https://github.com/rakudo/rakudo/pull/4567)
  + Internal:



<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Other: 
    + Minor: [c99ffc51fe897bd6943f4dfd89b8d53476c87625]
    + Bumps: 
    + Merge Commits: [28303d0c][b2bfa4de]
    + Reverts: 