**⚠ Feel free to edit this page.**

New in 2023.11:

+ Improvements:
    + Don't open handles when calling Distribution.content [9db25993]
    + Use new stat-time-nanos syscall (in IO::Path) [cc15340f]

+ Additions:
    + Add :slang argument to Cool.AST [4707dc5a]
    + Add L10N::PT [d1812ff1]
    + Add "Sonoma" as known MacOS description (for v14 in Distro) [08b35312]
    + Add Raku.legacy implementation-detail class method [a9da976e]

+ Fixes:
    + Check if requested backtrace is null (fixes jvm bug) [76bfebf5]
    + (Re-)align backtraces on JVM with MoarVM [53a79941]
    + Fix handling of dynamic containers on 6.e PseudoStash [0479e2fd]
    + Make sure that "no actions" really means it (in grammars) [bd2c719e]
    + Replace incorrect CoC report link [2846ea59]
    + Fix some aspects of using "is default" [8b800e02][c0b19bec][4b7a9bf6]
      [d32b729a][c34d60b6]
    + Fix X::Hash::Store::OddNumber message with undefined last element [f29cecfa]
    + Fix a regression where exception is thrown for a generic type [49ddf5fe]

+ Removals:
    + Remove largely unknown flags from installed raku script shims [bdd77290]

+ Internal:
    + Make sure t/13-localization tests are actually run [f3a7c045]
    + Add test for Unicode 15.1 [bd53ad25]

+ RakuAST Development:
    + A lot of work was done on RakuAST development (over 100 commits), raising
      the number of passing spectest files from 975 to 981 (out of 1358).

       [86458273][ed97a478][5567dd45][8b659b55][47585807][711032b0][9b6c660d]
       [b5c9c9b3][fe8123d0][92ed414c][f712bdf8][c0eb6b6f][45b1a26b][bd5a28c9]
       [05a2c26e][d8d79a32][36844606][2b365ac9][9a115ba4][7fcbfd65][60f4b8b9]
       [f1de73e9][790c7ac9][7a3b2bec][3a44581f][090e6f51][6a991a02][06d9773e]
       [f6e7475b][efe05847][63fd90ac][fcde2745][ec8628c5][5e3f8f33][4ef932fd]
       [57ea28d1][e008984a][30b944e7][d6b33aef][a992d305][94caf95a][464ffab3]
       [98f71865][7049370f][f6c41fcc][42f402c9][70b477ba][4b5333bf][33a6bccf]
       [3fea4738][18551ef9][a186dd05][a3baa9df][688b625a][c727c2ae][4a5e0181]
       [9ca11986][0fb3d809][1623e67e][1d626078][6d64ee39][95973945][974c48bb]
       [24fdf40c][d6de1390][89f58733][b689ae07][4d4e2a8a][8e096c24][721906f6]
       [ec57a59f][aff290da][cf3feb58][3d91a34c][b468d243][30697fea][fd99f6dc]
       [12a13c48][92522e89][50b8e191][dc85a994][37fbee11][f53c6505][e8b49542]
       [2f59eeeb][37e8d29f][9438ef1a][ad87284a][d7c64bdb][349ee9c2][d47c8feb]
       [98da5961][d15cec91][356faf99][f2c39412][a3bbb380][b224a091][f20f7eee]
       [41b4a971][16526185][50bd91f0]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Merge pull request #5431 from rakudo/ugexe-patch-1 [e40266f2]
    + Merge pull request #5434 from rakudo/ugexe-patch-1 [7efb6219]
    + Merge pull request #5439 from vrurg/fix-pseudostash-container-handling [663da63a]
    + Bump NQP to get new nano-based stat times [8eee6c39]
    + Merge pull request #5467 from rakudo/fix-CoC-link [6d90c923]
    + Bump NQP for libuv update [c5622ff9]
    + Bump NQP for minimum Windows support bump [af4d0b8e]
    + Update SIL.rakumod (because consistency) [d9be3a2a]
    + Merge pull request #5465 from vrurg/some-about-is-default [5e53e029]
    + Merge pull request #5474 from vrurg/rakudo-5472 [a2b6e34e]
    + Pretty big refactor of Match class internals [b64e683c][7eafdc04]
    + Bump MoarVM for msvc toolchain c11 atomics preps [5c5a037e]
    + Revert step 1 of Match refactor [7a8ffa9d]
