**⚠ Feel free to edit this page.**

New in 2020.11:

Detailed list of individual changes:

  + Additions:
    + Implement the `prefix:<||>` operator in postcircumfixes for 6.e and later,
      originally described in Synopsis 09 [e6787d77][48b1b20f][7a2264b4]
    + Give `dd` (an internal Rakudo-specific routine for debugging purposes)
      support for `BOOTThread` objects [59d140bf]
    + Add a flag to `symlink` allowing creation of relative symlinks [089bd590]
    + Implement binding of array-slices (e.g. `@A[1,2,3] := <a b c>`) [051e0361]
    + Implement binding of hash-slices (e.g. `%h<a b c> := 1,2,3`) [87ef76ae]
    + Give `raku -v` a pure ASCII version [329e47f4]
    + Introduce `is test-assertion` trait for routines, improving behaving of
      test assertions written by the user [585db59c]
  + Changes:
    + Unicode support is updated to match with 13.0, 13.1 versions [bd803d5e]
  + Efficiency:
    + Create common Version objects at setting compile time [18882bf6][7f9f9e96]
    + Make `Str.raku` about 35% faster [97d473b9]
  + Fixes:
    + Fix a rare issue with precompilation [dd0a2a15]
    + Improvements of `postcircumfix[;]` in 6.e language version [39c51595][03e1ba72][316902dd]
    + Make auto-generated mixin role be of language revision `c`.
      This fixes `$a but $b` under `use v6.e` pragma [6b87d3e5]
  + Internal:
    + Replace all simple `nqp::if(42,foo,bar)` with ternaries [b1912d9f]
    + Strip excessive escaping in an internal script [857fbfd5]
    + Update `docs/running.pod` [39eedacf]
    + Make `sigils2bit` mapper a setting compiler time thing [a541aed8][0a4eaf31]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Other: 
    + Minor: [f4b38a17]
    + Bumps: 
    + Merge Commits: [746c5998][41d8956c][084b92a3][9be9a5cf]
    + Reverts: 
