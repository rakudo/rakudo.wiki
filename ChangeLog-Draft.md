**⚠ Feel free to edit this page.**

New in 2022.07:

+ Changes:
    + Re-imagine DateTime.new(Str) / Str.DateTime [aa462b41]
    + Make sort() a runtime error [0c9169dc]
    + Implement coercion via new-disp and re-consider return typechecking
      dispatcher [7774c331][4ab61720][efd610cb][b4a26fbe][3e45f709][6c3cb859]
      [f448ac47][a9606b29]
    + Make Iterable.hyper|race take Any as a default for :batch and :degree
      [d73d035e]

+ Additions:
    + Implement fallback support for MRO [1128d5cf][83197e34][9710a85e]
    + Add IO::Path inode, dev, and devtype methods [5c4970c5][599a6362]
      [6dc2f92c]
    + Add sub version of .head / .skip / .tail [af31b1df]
    + Implement Haskell's "span" as "snip" in 6.e [16ccb573]

+ Removals:

+ Efficiency:
    + Add native sub versions for .elems and .end (up to 4x speedup) [4fedb6f0]
    + Make coercions up to 1.6x as fast [5a8aa66b]
    + Add candidates for sub substr(str,int,int) for up to 2.8x speedup
      [09ead96e]

+ Fixes:
    + Fix cases where we try calling methods on BOOTCode [4130846b]
    + Make PostionalBindFailover.iterator die [dd7f3eb9]
    + Fix subclasses of .Date(Time) coercion [1a7b4b1b]
    + Revert relaxation of positional bind failover binding [bb944723]
    + Fix an LTA error message on passing Seq to a List parameter [db13e402]
    + Fix copy-pasto in error message for native unsigned ints [ffdeecd1]
    + Add missing private error handling method in Buf[32a40791]
    + Consider Positional/Associative type parameters in optional defaults
      [7148da1c]
    + Fix a deep recursion issue in return typecheck dispatcher [9fa76ec6]
      [808b0768]
    + Fix a regression where coercing into a role didn't work [0e09a287]
    + Implement lazy 'handles' trait application for methods [6430d41d]
    + Get around a problem where a module duplicates method objects [324adc5a]
    + Fix lone "-" in MAIN handling with :named-anywhere [3d3966b0]
    + Add ACCEPTS method for DateTime [31779f47][621d69e0]
    + Fix some cases of coercion over containerized values [fbe3acd0]
      [02f32d51]
    + Make code object based delegation 6.e feature [c6c8dfee]

+ Internal:
    + Micro-opt on CoercionHOW.typecheck [41e07ab9]
    + Make coercion more easily inlineable [eceea95c]
    + Simplify $has_varname setting [378a89e6]
    + Simplify native value / container check in binder [750487c6]
    + Further simplify native binding check [fc149e22]
    + Streamline native match check [a2f92b2b]
    + Ternearize lexpad binding of natives [f2546b44]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Merge pull request #4943 from rakudo/release-2022.06 [5d46c27f]
    + Merge pull request #4944 from vrurg/fix-optimizer-over-bootcode
      [d4e8b671]
    + Merge pull request #4951 from vrurg/rakudo-4864-1 [b5a82d28]
    + Make sure a bare "sort" is a compile-time error [6584775c]
    + Bump NQP and implement Code.bytecode-size [d253dc79]
    + Merge pull request #4966 from vrurg/fallback-with-MRO [7cf26457]
    + Merge pull request #4648 from Kaiepi/optional-collections [5496cacf]
    + Merge pull request #4974 from vrurg/io-path-inode [153e56a6]
    + Merge pull request #4977 from vrurg/coerce-dispatcher [6c328f10]
    + Merge pull request #4977 from vrurg/coerce-dispatcher [6c328f10]
    + Make unsuccessful connect fail rather than die [d7d8e9d0]
    + Revert "Make unsuccessful connect fail rather than die" [28fe6b86]
    + Merge pull request #4979 from
      rakudo/revert-4957-lizmat-fail-io-socket-inet [934f9895]
    + Revert "Make unsuccessful connect fail rather than die" [28fe6b86]
    + Merge pull request #4981 from vrurg/rakudo-4980 [e7acf493]
    + Merge pull request #4982 from vrurg/fix-nominalizable-coercion-regression
      [7e300e61]
    + Todo failing test on Solaris (#4959) [7ec4b10d]
    + Add "tail" as a suggestion for List.last [14fb6a5c]
    + Merge pull request #4994 from vrurg/rakudo-4983 [af114429]
    + Merge pull request #4997 from vrurg/rakudo-4983-fix-order [a7e9b193]
    + Revert "Add CUR::Staging.candidates method" [4fc3d455]
    + Merge pull request #5003 from vrurg/rakudo-5002 [aa5e6800]
    + Merge pull request #5007 from vrurg/rakudo-5006-handles [99bafe65]
    + Revert "Revert "Add CUR::Staging.candidates method"" [75fa35e4]
    + Bump NQP to get the latest MoarVM fixes [b9c90bc7]