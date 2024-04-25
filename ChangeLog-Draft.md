**⚠ Feel free to edit this page.**

New in 2024.04:

+ Improvements:
    + Make X::Syntax::Number::LiteralType a subclass of
      X::TypeCheck::Assignment [5b7cf94c]
    + Make Rakudo up to 2x as fast on the JVM backend by using fastutil [05aae712][23a9fdbe]
      [955bc856]

+ Additions:
    + Add Allomorph.narrow [e6a28e1c]
    + Add dispatch disambiguation via 'is item' parameter trait [70f16f63]
      [3b42de18][36901bb0][0ce55752][c02bd131]

+ Fixes:
    + Fix "No exception handler located for catch" trying to report
      method-not-found [b61de7a9]
    + Fix naming of anonymous classes [ad12f2a9]
    + Increase JVM max heap [2d76783a]
    + Fix reporting of X::Role::Initialization errors [0eb99b8a]
    + Fix race condition in lazy deserialization on MoarVM backend [d6320eaf]
    + Fix obscure pattern bug in regex engine on MoarVM backend [f56a3973]

+ Deprecations:

+ Internal:
    * Streamline "core" (bootstrap, core, metamodel) [169b28f3][b37302cb]
      [010d6fe5][b5f3b474][67f662a4][8a628aa2][9c71fae0][73e1c716][fd6ffe33]
      [aa02c8b8][b411252a][d1a5b479][3b736e56][c7d24b3d][d1fbc0d7][ef942c5c]
      [00256ffb][189ce4f7][6c663f78][dc243d12][dab45fa3][1af29151][5ed668d4]
      [1b5c0820][039dbe49][c48fc1e3][9ecfb483][54a4c8cf][4d33d371][45dfb1bd]
      [ab1784b8][5cd846b2][758500f4][802e8140][e35ac0b4][555f4b00][406ad16b]
      [392213dd][037fab6c][502a6a15][a4423566][9f0b8689][5256102d][a153c729]
      [87feb40a][4cec36b7][56970893][b8330182][8753b0d9][b1167851][57498126]
      [df5fc0e3][e57d8233][ece58501][d442a5ba][4fa4ca52][5c27242b][f4943c9b]
      [c6adc333][cee9f572][0f3c775f][8159ed44][c751668b][d29d3c11][0f8c0d7e]
      [35b87f36][48e87465][5cbd82d3][7235b599][f329c52d][2a233d52][e7d72619]
      [309686a8][f73683f7][0c2c8cf9][9fb5674a][4e79d6b7][5211345d][a15f9f41]
      [75e63ce6][b1aaf338][f6cc5d95][45491ef5][5b80043a][5287d7ea][22795931]
      [25573f0c][1ee6bc46]
    + Convert uses of `if nqp::getcomp('Raku').backend.name eq <...>` to
      `#?if <...>` [f43128bd]

+ RakuAST Development:
    + 91 commits, 142/151 (make test), and 1057/1356 (make spectest) [5c195f12]
      [b4f58fe3][821e056c][c467e04c][d31e99e4][1f02a800][3709aeb2][e5c35555]
      [cdaca915][43fe36fb][ab0a1e12][9d6f2842][33f41e6a][7ce8b6e5][0d1095a0]
      [6507e0cf][06381659][30ff12ec][1f458a0f][e066203d][7ae4c397][e2e7e583]
      [9b90a609][ea84171c][fe279b05][65f349a5][ea0aa21d][ca0d1708][e64145d2]
      [a4b6c401][54854d93][3a70c503][f0d5a942][c6fb210a][1d609daf][9b377fcd]
      [e75c4168][1ccb95d4][c9b75d73][ea0b0d15][aeccbb40][6be6f159][08d439b3]
      [d0ed8cd9][312a5d85][9ca35fb9][69883683][e52a456f][09abf820][3a836f23]
      [c1582285][830727e5][08b77e94][4adf9395][fce6e368][b6d8425d][90cbfde5]
      [f7e50318][cee25a7c][c0f0ad3c][151236e8][c053144a][b213dba7][8f568c66]
      [dd62a30b][1bd789e9][a219c9bc][35cc0d6a][171307e9][5f8c7bbe][de518e47]
      [6c0e2466][9624046c][b6e8f275][7d855c4b][d1cf55cb][54ff30e8][f3b9b8e0]
      [6cf9a5cb][541a9c7d][c9c2197d][d7ded459][76f0278c][326dc12b][dbe698c4]
      [abc1a5f5][604663a3][c118661d][b899592b][eb1069ac][7de82585]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Merge pull request #5541 from rakudo/release-2024.03 [2fa96cc9]
    + Bump NQP to get code_of_method/declares_method methods [de40bd11]
    + Bump NQP to get "code_of_method"/"declares_method" methods [d1acbe93]
    + Revert "Add multi positional scalar disambiguation to legacy dispatch" [3bbd35c5]
    + Add multi positional scalar disambiguation to legacy dispatch [da2d9069]
    + Revert "Add multi disambiguation for positional scalars" [7e5f77e7]
    + Add multi disambiguation for positional scalars [ff08bcde]
    + Revert "Streamline Metamodel::ClassHOW (Part 2/N)" [7f664044]
    + Streamline Metamodel::ClassHOW (Part 2/N) [ffc663d5]
    + Merge pull request #5544 from MasterDuke17/unbreak_jvm_build [a4587097]
    + Bump NQP to get more dd tweaks [e96af216]
    + Bump NQP for new JVM code with fastutil collections [3b8d5eb0]
    + Merge pull request #5548 from MasterDuke17/adapt_to_fastutil_change [861caed1]
    + Bump NQP to get the latest MoarVM optimizations [b4d7db18]
    + Bump NQP for the latest NQP fixes [d2f70be3]
    + Bump NQP to get REA crash trigger [3de8e110]
    + Bump NQP to get latest hint fix [36183f86]
    + Revert "Eradicate .publish_method_cache from MoarVM backend" [b88d1d0f]
    + Eradicate .publish_method_cache from MoarVM backend [67ed16b3]
    + Bump NQP for latest NQP tweaks [e415c080]
    + Fix syntax errors in tests obscuring the errors we're interested in [11e81cd8]
    + Remove unintended m: prefix from a test case [34cb94e0]
    + Revert "Make Metamodel::CurriedRoleHOW a client of ::Composing" [4e7e154a]
    + Make Metamodel::CurriedRoleHOW a client of ::Composing [46bcdc4d]