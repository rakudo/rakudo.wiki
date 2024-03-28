**⚠ Feel free to edit this page.**

New in 2024.03:

+ Improvements:

+ Additions:

+ Fixes:
    + Add Parameter.of method [586f32cf]
    + Unbreak the JVM build [612dd255][fa853abc][55518662]
    + Unbreak t/harness [9395af5d]

+ Deprecations:

+ Internal:
    * Streamline "core" (bootstrap, core, metamodel) [50fc7284][eea99c2b]
      [704fda60][96c0a5d5][485fc866][a4ac1720][97a0eeab][18989a66][fb7e44fc]
      [bef608a8][4b124a98][1491f822][8e863c81][7dee0530][375393fa][4ee064dc]
      [ec11e06b][8f9ad9a3][8b00ff5b][0b65e78b][3a66dc10][c9ecbda2][48509e00]
      [70b8b229][591792d7][99f52bcd][70be8a09][4581555c][bc8f695e][c283942f]
      [b4a21078][2a3a1f35][b107962c][76030573][14be2dab][3e476241][e294a3e0]
      [3eed834c][43017b21][4d91de6d][01077ad7][1f56f1c6][f73b4ccf][0852efe9]
      [8ee1919d][28a51cfe][008cd24e][1f073f84][9d7a4c26][b83e6fa5][aa1f2274]
      [d8afa16e][08d9ebf6][85e07ec8][b73ed690][d8e9c1cd][c183d282][cf474c92]
      [ae526254][57c92969][a55e7fd0][dce688d4][7ab1bba3][68628fe3][cf46bd5e]
      [20fbb0f1][67c3b662][be990a2e][efeb9d77][b110ebb7][c49e05d8][20376f07]
      [98ca8eb9][6945637f][85b65a9c][fc7c3f47][ccf48ad2][79ad42c7][18abe8c3]
      [adff147e][bafa92a6][72c491f8][2b6cfaa9][e583fa08][ca2f0d1c][621b2c75]
      [53649d4f][8dffcd30][4cdb8a3c][6312d5da]

+ RakuAST Development:
    + Fix INIT blorsts running in wrong scope [237469d2]
    + Treat =place as a directive [b82fa83d]
    + ignore =finish if there is no code [f997c36c]
    + fix declaration after bind in ExpressionThunk [b1b4329b]
    + Replace fallback resolver with compile time lookups in BEGIN time code
      [639f20a2]
    + Fix QAST::Var type of captures [9a983ff4]
    + Add a few missing set_braid_from_self calls to Grammar [4152833b]
    + Support CORE:: compile time lookups [62b89107]
    + Support CORE::v6<[cde]> compile time lookups [8467b84a]
    + fix accessing 6.e PseudoStash at compile time [196fbee6]
    + fix look up of our scoped subs in my scoped packages at compile time
      [3853a0f8]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Merge pull request #5535 from rakudo/release-2024.02 [bbc1c948]
    + Bum NQP to get new nqp::const values [2f674328]
    + Bump NQP for nqp::const::DEFCON_(DEFINED|UNDEFINED|MASK) [193b3b0b]
    + Bump NQP for nqp::const::TYPE_NATIVE_(INT|NUM|STR|UINT|MASK) [769705ac]
    + Bump NQP to unbreak its JVM build, also unbreak Rakudo's JVM build [69b227dd]
    + Bump NQP to get nqp::const::BIND_(RESULT|VAL)_xxx constants [b4b895d7]
    + Create the ProtoInfo class [4751e6fe]
    + Revert "Create the ProtoInfo class" [2ce4b655]
    + Bump NQP to get nqp::const::TYPE_CHECK_xxx constants [9b140351]
    + Bump NQP for JVM fix [dc72fb76]
    + Bump NQP to undo JVM fix [d6f73ed3]
    + Bump NQP to get more lenient NQPAttribute.compose [b9727ca9]
    + Streamline Metamodel::CurriedRoleHOW [72a4802d]
    + Revert "Streamline Metamodel::CurriedRoleHOW" [538d091a]
    + Don't bother checking natives if no typecheck requested [fda0d132]
    + Fix sourcery [5ba60aca]
    + Don't bother HLLizing Routine.is_dispatcher [fc480c27]
    + Revert "Don't bother HLLizing Routine.is_dispatcher" [79e547ed]
    + Bump NQP for P5QREGEX (re)compile fixes. [96194dc3]
