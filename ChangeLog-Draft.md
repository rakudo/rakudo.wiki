**⚠ Feel free to edit this page.**



lizmat:
    the entry "+ Also handle type.Int(type) in 6.e [c021e688]"
    looks like its for 6.c, not 6.e, to me.  Please fixup if
    necessary and integrate it below.



New in 2024.05:

+ Improvements:
    + Provide the host:port that compose the address in use [ecd2dd46]
    + Improve .IO.open.lock failure messages [774cc864]
    + Make (^Inf).reverse fail rather than infiniloop [26f1c494]
    + Provide deeper context into `run` failures [aca5e4c1]

+ Additions:
    + Add rakudo flavor [6e55b118][c888a116][f253d68b][69a33564]
    + Add worry for WhateverCode on LHS of smartmatch [d9863e9a]
    + Add Cool.nomark in 6.e [5eb1da8c]
    + Introduce Any.are(type --> Bool:D) [23b94de6]
    + Add :invocant option to Parameter.new [f17cd58f]

+ Fixes:
    + Return '' instead of 0 when a uniprop is not found [aee3d259][05dcd081]
    * Fix various unicode property bugs [22492982]
    + Provide conditional exit status for USAGE [a4c7d5d1]
    + Supply an Any.match method candidate for Any:D [d6dc3610][51b0ef25]
      [881c1e87]
    + Fix mysterious failures when class construction process order changes
      [2cba37f5]
    + Make sure type objects without MRO don't break .are [e227a4f2]
    + Fix memory leaking in infinity-bound ... [99bfab8c]
    + Allow the use of enum values in MAIN that shadow core types [e3ad75a6]
      [f5218834][5fbda71d][45966a8c]
    + Clarify Range.rand failure cases, fix infinite loop, and optimize
      [06e45d89][f233458e]
    + Z<> is a comment - do not render it as text. [c1cc007f]
    + Allow reduce to return containers as generated [ecd75809]

+ Deprecations:

+ Internal:
    + Streamline NativeCall [40c7b77f][30410664][bf81c62f][4a64b3af][d5eb39f7]
      [0c9e990d][4de8e84a][d374dbb2][89407558][14bde025][9ef2df5b][586c7832]
      [73776552][8dd91896][3ec47540][9d297a3d][335a0b0c][46a8f324][967d1a5a]
    + Streamline NativeCall::Dispatcher [8a7ed37c][2182fee5][9b078a12]
      [ed4db102][c9a0de80]
    + Move sub map_return_type logic to NativeCall::Types [b6cc74b5]
    + Streamline NativeCall::Types [3861b8f8][89d4d42b][75fa3da4][d0cbe4ae]
      [b36cceb3][b6028f9d]
    + Streamline NativeCall::Compiler::GNU [bd426162][92da00a9]
    + Only ignore last arg in a Method if '%_' (NativeCall) [f25dcacc]
    + Streamline NativeCall::Compiler::MSVC [cb6e5080][92113fe4][7766fbbd]
      [ca4bd66c]
    + Use HLL::SysConfig to obtain path-sep [c8855956]
    + Make dd be more verbose about hash/array elements [e1bd3ffd][2b2e896b]
      [184c2ec2]
    + Make dd handle Failures better [0a0435d7]
    + Refactor t/packages to follow idiomatic distribution file structure
      [d25af712]
    + Use NQP for open mode detection in IO::Handle.lock [cf87ccf9]
    + Micro-optimize basic iterators [2e4bc48a][72b46fe2][6846c49e]

+ RakuAST Development:
    + 40 commits, 143/152 (make test), and 1063/1356 (make spectest) [fe579a3b]
      [d890d89e][cd197264][5485db22][ee525814][fcbd5303][622f58ad][b50fb0c4]
      [1278c5bb][c0c5e9ed][4e547d17][5a1e0161][a3907c3a][80ae959a][4988fb37]
      [331f0192][1d5cd34f][24f3a168][eee426ea][66c4acad][5748ac20][aec7a49d]
      [22a7a897][ddde58be][2c3602de][39705b00][3ce05fa0][3a928a56][5a122c60]
      [22932c27][097b50cd][a26b756a][a1f98bf1][13f5a744][b08810e4][a690eecc]
      [53eebb7c][cd74aa79][de12a755][5fb665ba]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Merge pull request #5556 from rakudo/release-2024.04 [735fc4f3]
    + Return '' instead of 0 when a uniprop is not found [aee3d259]
    + Actually return '' (not Nil) from uniprop [05dcd081]
    + Revert "Return '' instead of 0 when a uniprop is not found" [741e6eaf]
    + Revert "Actually return '' (not Nil) from uniprop" [cdf127b1]
    + Bump MQP_REVISION [f2a7e7d4]
    + Make dd more lenient towards non-of classes [10ee220a]
    + Revert "Make dd more lenient towards non-of classes" [48ef5c3e]
    + Bump NQP to get MasterDuke17++ itoa fixes [539e4d26]
    + Bump NQP to get unsigned int fix, MasterDuke17++ [b2684c07]
    + Bump NQP to unbreak JVM build on Windows [0b3d180d]
    + Allow sep => ":" as arg in .yyyy-mm-dd and friends [35c6c21b]
    + Revert "Allow sep => ":" as arg in .yyyy-mm-dd and friends" [dc172ab5]
    + Replace outdated references to another language [2e05fe4d]
    + Bump NQP to get MasterDuke17++ bigint ops error fixes [5d6a7dfc]
    + Merge pull request #5573 from rakudo/ugexe/restructure-t-packages [1fc67b1f]
    + Bump NQP revision for open mode functionality [fa3c633d]
    + Bump nqp-configure [cbc4f085]
    + Bump NQP to bump MoarVM [1ace350e]
