**⚠ Feel free to edit this page.**

New in 2021.10:

  + SPECIAL NOTES:
    + Introduce a new dispatch mechanism, including more general
      and efficient handling of various language constructs.
      For more info see  [The new MoarVM dispatch mechanism is here!](https://6guts.wordpress.com/2021/09/29/the-new-moarvm-dispatch-mechanism-is-here/)
      [d557f72b][3e086599][1f359956][959eaeab][dc456a1a][a114255c]
      [055ca78b][4e5e5329][41de71cf][4ecb1995][83f66c59][482f2561]
      [5c72c7b0][1023c381][8bd88c2e][d9b75e82][7d5f251c][10e5e32b]
      [54c085e9][e20ee30f][54f2d5ec][34d48682][69d8d938][734ecd2f]
      [b6359402][68aaeb1e][75a9cb65][52587136][38407083][d28a8aff]
      [3c5193d1][db03d022][e598691a][39cc4ee7][2b189a51][074c5fc7]
      [03b524dc][a42047fe][42b52ec9][997af70f][66dc358b][4302f94d]
      [f146f705][306a9e02][b4bb83c2][0d2db69c][b42f34e9][8ba49228]
      [868c05ff][90410697][753d269a][4f9ac059][8cc60acc][8845d57a]
      [71086d4f][c58d69eb][1360ffe1][3dd4314d][4956784e][db543fc6]
      [3aeb8e31][1ca8b728][417d17c5][8fc8a7f8][fba37c5b][85d4aaee]
      [dda0ea03][2baa490b][50fcef71][419d21a6][6e4a5420][21680e1f]
      [ccf7fa59][ca4d3f76][5973a1c6][5b4ee2e5][533978d0][192821f8]
      [c34964b3][7f15f505][39eb6778][049d1300][6bd5a86b][7055e93c]
      [df9c3939][26ee39e1][258610e8][fd9d62be][cff8e98f][9b39ae14]
      [269d9394][610a6c81][5d93c2ea][8b52034d][7e9aa39b][ce7e94e6]
      [29973253][13cae29b][b21bf9a8][7816de91][1c2b7149][c6342f8d]
      [de24aac1][ddcaf413][67501437][1355f036][3ebee705][1ab7674b]
      [8e760be0][4c14af68][25f0ef88][fa5b82af][dafb08cf][daa954fa]
      [652079e7][7afa7bf6][dc070055][11e73132][4e0ceea0][cf46a3c6]
      [8e20ea60][d17f00b5][5ba7cf0a][885f4ab5][84da856a][f8fa8844]
      [25d2f634][5d07d600][1f172ecb][5dedf062][20a3ed03][79e5919b]
      [605cd8e5][61f6984b][96e15cf5][439fc5bd][7583f21e][fa4efbf1]
      [52338a0c][b8183107][84b1820c][f496be1d][edf17b3d][9d7d164c]
      
  + Additions:
      
  + Changes:
    + De-unicodify `Raku` and `Rakudo` in the welcome message [ba15173f]
  + Efficiency:

  + Fixes:
    + Fix displaying a warning when using `is` routine from the `Test` module
      when comparing objects where calling `.Str` is impossible [69aaa424]
    + Prevent heredocs from improperly using block variables when continuing after the block [a78c9f0d]
  + Internal:



<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Other: 
    + Minor: [c99ffc51fe897bd6943f4dfd89b8d53476c87625]
    + Bumps: 
    + Merge Commits: [28303d0c][b2bfa4de]
    + Reverts: 