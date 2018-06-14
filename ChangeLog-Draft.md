**⚠ Feel free to edit this page.**

**⚠ Very rough draft, feel free to edit. Go crazy with it!**

New in 2018.06:

  + SPECIAL NOTES:
    + …
  + Security:
    + …
  + Deprecations:
    + …
  + Fixes:
    + Fixed Signal enum [aa622a95][852c1bd3][774ec5a0][189c5a8a][b19cc4bd][c661c03c]
    + Fix premature .perl chopping in X::TypeCheck [a79de429]
    + Fix for GH #1852: pod converts non-breaking space into normal space [75430ac9]
    + clean up code, expand space chars considered when normalizing text [cb66dfcc][6f1b1cb6][e1e7e4c6][cc28ce37][e776ded7]
    + Execute code in elided duplicate argument pair values [fc57f9f0][73297600]
    + Make sure "use isms <Perl5>" also works for "rand" [d1d31fd5]
    + Look up DEPRECATED at the *end* of compilation 
    + We don't need HLL Bools here [154d9855]
    + Move &DEPRECATED to Rakudo::Deprecations.DEPRECATED [472f6e48][89a4cf0d][afbbf8f8][2fa08d5e]
    + Reinstate &DEPRECATED as a shim to fix ecosystem fallout [874ead51]
    + Make "is DEPRECATED" work on attributes with auto-generated accessors (previously a NYI) [7e3aa2f2]
    + [JVM] Implement canStore in RakudoContainerSpec [704b893c]
    + [JVM] Run some more test files (all tests pass) [0666f6a8]
    + [JVM] Run some more test files for Proc::Async [ee48f191]
    + Fix arg type in X::Str::Sprintf::Directives::Count [4b28f2cd]

  + Additions:
    + Allow for :api<something> in preparation for full zef / ecosystem support [affc218f]
    + Add .perl method to Distributions [18f9de61]
  + Removals:
    + Revert "Fix backwards compatibility with installers using the old Distribution class" [2acbe7fc]
    + Move pack/unpack support to lib/experimental.pm6 (no functional change) [9472fdfd][edc6ac6b]
    + Rename 'use p5isms' to more general 'use isms <Perl5>' [4109ce36][c80ea2f2][56dbd735][148d7c56][95aa77c9]
  + Build system:
    + …
  + Efficiency:
    + Bump NQP/MoarVM to get 2x speed improv. for .lines [6663a6d4]
    + Bump NQP/MoarVM for .words speedup and string bitop fixes [74067127]
    + Streamline creation of HyperWorkBatchIterator a bit [20bf96f9]
    + Make .minpairs/.maxpairs about 25% faster [788cda94]
  + Internal:
    + Turn BIND-KEY into multis [1c1acbc2]
    + Support hllization of Perl 6 hashes -> NQP hashes [e4ecf5e5]
    + Use a MoarVM spesh plugin for private method calls [51ff83c7]
    + Use a spesh plugin for $foo.Qual::Ified::meth() [f6f43d58]
    + Use a spesh plugin to optimize .? [c6a61f56]
    + Bump NQP_REVISION for spesh plugin support [192083f6]
    + Initialize attributes of meta model roles when used from Perl 6 [23af3491]
    + Cope with ^method_table and ^submethod_table written in Perl 6 [7bc6e46f]
    + Cope with containerized type objects in REPRComposeProtocol [cbb5ee5f]
    + Privatized a lot of methods for (now) better performance [c940a0ed][ec5e51c8][7284a30f][c49bbc93][0ac5c4ff][09a9bbc0][caafcb38][0c265d49][48864774][0e835805][5621b262]
    + [NQP Bump] Brings 11 commits [c10b1eec]
    + Prepare for Pod slang [54aa17c6]
    + Fix code-gen bug in .? spesh plugin call [bdbfee55]
    + [NQP Bump] Brings 10 commits [f2b50378]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Remove pre-Distribution CURI shim [38a9204a]
    + Revert "Remove Distribution and CURI.install compat shims" [c23ee248]
    + Attempt to find out why Travis fails on some version of Ubuntu [16d3d6f6]
    + Revert "Attempt to find out why Travis fails on some version of Ubuntu" [b0890f21]

    + Merge branch 'post-release-2018.05' [26f00334]
    + Merge pull request #1856 from skids/elided_pairs [4bbb87f5]
    + Merge pull request #1857 from tbrowder/nbsp-improv [27e8dab9]
    + Merge pull request #1859 from tbrowder/fix-nbsp-probs [8a62e5e0]
    + Merge branch 'master' into release/2018.05 [91ae5efc]
    + Merge pull request #1869 from MasterDuke17/add_BIND-KEY_multi [caf0f568]
    + Merge pull request #1874 from tbrowder/reduce-spaces-regex [01a37364]
    + Merge pull request #1601 from jstuder-gh/sig_hash_2 [b0a54f92]
    + Merge pull request #1885 from tbrowder/nbsp-clean [7183ac10]
    + Merge pull request #1820 from ugexe/remove-dist-and-cur-compat-shims [af645c9f]
    + Merge pull request #1895 from rakudo/revert-1820-remove-dist-and-cur-compat-shims [2234b61d]
    + Merge pull request #1896 from jstuder-gh/sig_emit_enum [398c270e]
    + Merge branch 'spesh-plugins' [c5d14062]
    + Merge pull request #1911 from MasterDuke17/fix_arg_type_in_sprintf_directive_exception [fbdfe8c8]
    + Merge pull request #1914 from tbrowder/grammar-concat [61ca55d8]
    + Merge pull request #1897 from jstuder-gh/sig_hash_to_arr [6648e0d6]

    + Bump NQP to get the latest NQP / Moar / JVM goodies [0180dfa6]

    + Fix comment copy-pasto [847d3d60]