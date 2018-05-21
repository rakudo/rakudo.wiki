**⚠ Feel free to edit this page.**

**⚠ TODO: proofreading**

New in 2018.05:
  + SPECIAL NOTES:
    + Corresponding MoarVM release introduces hash randomization to prevent
      DDoS attacks. Among other things, this may affect user tests that
      expect keys or values returned from a Hash object to be in the
      same order every run.
  + Fixes:
    + Made .assuming available in WhateverCodes [6e8dc6f1]
    + Fixed truncation of seconds in DateTime.later/.earlier [656ff77b]
    + Fixed spurious unhandled Failures caused by require [666eb3ab]
    + Made IO::Handle.seek to always return True [24a90774]
    + Made CallFrame skip over thunk-like things [0d216bef]
    + Fixed unwanted warnings in X::NYI when $.feature is omited [a7c03101]
    + Fixed WHICH of non-reduced Rats [8cd70d1e]
    + Fixed smartmach exception explosion [97d5d83e]
    + Made code detection in subsets more robust [ede507b7][febcb917]
    + Made build of BOOTSTRAP.moarvm reproducible [39227d54][56c03572][6ae0526f]
    + Simplified Signature.perl/gist for unnamed invocants [71159bed][f14dc6bd]
    + Made it possible to call .perl on uninitialized native strings [b12fba38]
    + Made .gist on native / non-native arrays similar [4e88fa15]
    + Fixed overzealous X::Syntax::NoSelf throwage [9b915f09]
    + Fixed smartmatching an Iterable type object [385308d3]
    + Fixed unexpected POD table failures [2cda7a19]
    + Made pass() and flunk() more consistent [82b3a894]
    + Fixed distribution path format on windows [4cacbf66]
    + Various fixes for the JVM backend [7d2940ee][cc57d06a][be35160d]
    + Various improvements to produced messages [7b336519][0de80523][b4973115][22d08069]
  + Additions:
    + Added shapes support for HAS scoped attributes [4c3807c5][7847768c]
    + Added NativeCall CArray.allocate method [a02131d5]
    + Added "use p5isms" pragma to stop complaints about Perl 5 traps [8ae82a55][8ccda189][7bde26fc]
  + Removals:
    + Removed some 5to6 error messages [3f350912][4ac9915e]
        [5ce24929][cf35764d][44538f50]
  + Build system:
    + Fixed Configure script to not assume gmake location [abd88a94]
  + Efficiency:
    + Made Int.lsb 2x faster [9e2dacd4]
    + Made Int.msb 2x faster [775a42ee]
    + Made Range slices on native arrays about 23x faster [67a31600][f038e12d][09cbe679][c69179cc]
    + Made .splice on native arrays up to 2x faster [ee1ba153][4ab2f2cd][da646aa2][e0ad668e]
    + Made Rat / FatRat stringification up to 200x faster [e0dca0cc]
    + Made creation of regexes up to 30% faster [32a78996]
    + Made @a.splice(offset) about 20% faster [8d12d5b4][a5d46b42][8bde96d2]
    + Made module loading 10ms faster by avoiding IO::relative [849ba56d]
    + Other minor optimizations [d53fe90a][aa18140e][776ff354][ac6e26e8][073a7f50][54e390f5]
  + Internal:
    + Introduced nqp::slice op [090432bb]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Condense three IO::Path.new multis down to one... [4120b226]
    + Revert "Condense three IO::Path.new multis down to one..." [50f76831]

    + Merge branch 'master' into post-release-2018.04 [df0b95df]
    + Merge pull request #1773 from rakudo/post-release-2018.04 [8c617cfa]
    + Merge branch 'better-sink-code-gen' [c40fc5d7]
    + Merge pull request #1766 from MasterDuke17/condense_IO_Path.new_multis [93baa290]

    + Bump MoarVM/nqp [6c1983a9]
    + Bump MoarVM/NQP and update Unicode name tests for changes [94b4783d]
    + Bump NQP to correct failing nqp test [a51112eb]
    + Bump NQP to get latest NFA fixes [29b092c9]
    + [NQP Bump] Brings 5 commits [3d6e25c6]
    + Bump nqp/moar for inlined fixed sized CArray support [dbc527d4]
    + Bump MoarVM/NQP [305c1d6c]
    + [NQP Bump] Brings 2 commits [086980d4]
    + Use new nqp::numify op for Num parsing [40d887c8]
    + Merge pull request #1784 from ufobat/patch-1 [ed740406]
    + Bump NQP [eac5ae1d]
    + Update the Unicode name test for the recent changes [a1aa1b62]
    + Merge branch 'release/2018.04.1+' [a957b712]
    + Merge pull request #1792 from jsimonet/master [1447f41e]
    + Bump NQP/Moar + jvm/js fixes [6ae0526f]
    + Bump NQP to get the latest bunch of jit fu [852464a6]
    + Proper spelling of Paweł Murias [df4de34a]
    + Merge pull request #1802 from MasterDuke17/micro-optimization_of_Rational.Str [f8c48450]
    + Merge pull request #1779 from Kaiepi/nativecall [e5b10f2b]
    + Remove some trailing whitespace [4264c9e5]
    + Add test for RT#123380 (REPL tests go in rakudo tree) [755627cb]
    + Merge pull request #1806 from skids/rt123380test [16bc0cce]
    + Bump NQP to get the latest JITted opcodes [a16eeac7]
    + Bump NQP to hopefully fix #1810 [c66a6f0e]
    + Merge pull request #1814 from gfldex/#1813 [284f16da]
    + Merge pull request #1823 from MasterDuke17/speed_up_MAKE_REGEX [79af50f6]
    + Merge pull request #1822 from thundergnat/fast-fatrats [f72a6a49]
    + Bump NQP to get the latest JIT improvements [fb86392c]
    + Bump NQP to get the latest MoarVM improvements [20e2f1d2]
    + Bump Moar to get the latest fixes / improvements [9aa6747f]
    + Merge pull request #1826 from tbrowder/fix-gh1821 [35afcc9c]
    + Set up framework for 2018.05 changelog logging [a36adb2e]
    + Document all of lizmat's changes for 2018.05 [b8318b8e]
    + Merge pull request #1839 from lucasbuchala/patch-2 [5c7f7295]
    + JSONException -> Rakudo::Internals::JSONException [1a425640]
    + Merge pull request #1841 from lucasbuchala/jsonx [b15af2c9]
    + Revert "JSONException -> Rakudo::Internals::JSONException" [60ee289a]
    + Merge pull request #1842 from rakudo/revert-1841-jsonx [ec0422e7]
    + Temporarily remove 2018.05 section [450663bc]
    + Revert "Make @a.splice(offset,length,...) about 20% faster" [3642a879]
    + Revert "Revert "Make @a.splice(offset,length,...) about 20% faster"" [fb0654cf]
    + Limit slice end index in splice implementation [f93ee2d1]
    + Merge pull request #1845 from jstuder-gh/splice_slice_end [4537a8e5]
    + Fix reentrance of array initialization [f98ea64d]
    + [NQP Bump] Brings 3 commits [faaa2f24]
    + Minor release_guide tweaks [791c3e35]