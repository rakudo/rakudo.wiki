**⚠ Feel free to edit this page.**

New in 2018.10:

  + SPECIAL NOTES:
    + …
  + Security:
    + …
  + Deprecations:
    + …
  + Fixes:
    + Use uppercase hex for Blob.gist [cc2fcc9a]
    + Fixed/improved divide-by-zero errors in Rational.floor/.ceiling/.Str [6d70346c][a639fa9c]
    + Fixed trailing whitespace in usage message [9894eda5][7d02b949]
    + Generate more meaningful usage message if there is nothing to tell [243a2f01]
    + Fix LTA error on some auto-vivification error [bf10f4c5]
    + Allow `Nil` in initialization and assignment of hashes [7e86d4e3][605bcb39][f61ba41a]
    + Create Hash with correct descriptor when doing `Hash[Int].new` [9acbf000]
    + Actually perform a typecheck when binding to a type-constrained Hash [ea710414]
    + Make error on binding to a type-constrained Hash a bit less LTA [560e94ef]
    + Fixed issue with custom `bless` method [64137bd2]
    + Fix semantics of `[Nil]` [88e6de22]
  + Additions:
    + Pluggable MAIN interface refactored, documented and tested [2c43d2bf][24413b5f][341190e2][fbfccfa2][8c3a4131][33c24153][7c9b2955][35f3d83d][f234b9af]
    + Usage message limits itself to partially matching candidates [0d1be77e]
    + Zero-Denominator Rationals are now normalized on creation [671c4115]
    + Make `my @a is List = 1,2,3,4` DWIM [2bdf2b35]
    + Allow `is Type` on `@` and `%` attributes [b537ce2e]
    + [6.d] `start` in sink context now automatically attaches exception handler [6ee5f757]
    + [6.d] DefiniteHOWs' (type smileys) default default is now the base type [38b198c9]
    + [6.d] Constructs `$()`/`@()`/`%()` no longer have any `$/`-related magic [bb88a032]
  + Removals:
    + …
  + Build system:
    + …
  + Efficiency:
    + Optimize many cases of `for (range-like things)` upto 150x [89787028][49baea70][dfd6450d][645eeb52][2dd02751]
    + Make `==` with Rationals up to 1.55x as fast [c5a2eb81]
    + Make Rational `===` Rational 2.47x as fast [97e8413b]
    + Make `.isa` about 2x as fast [4e8740c8]
    + Make `Array.List` coercion 1.5x as fast [3d405e89]
    + Make `[@a]` and `[1,2,3]` about 1.4x as fast [e430813f]
    + Make `[42]` not allocate anything anymore [8c4546bb]
    + Micro-optimized basic object building assigning default values [8cc3d5d7]
    + Micro-optimized initialization of native attributes in objects [ab83b9d8]
    + Added a native candidate for infix:<%%> [3d161a5]
    + Optimize more ops on native attributes [b107cda]
  + Internal:
    + Passing of initialization flag to `.STORE` is now leading [00cb3315]
    + $*INSIDE-EVAL to mark that we're inside an `EVAL` [73b7c6039]
    + Make sure `.STORE` only works on instances [9daac683]
    + Fix potential for JITting error [c7245c4c]
    + Remove unnecessary tests now Hashes *always* have a descriptor [1d412136][39086fed]
    + Don't go through `.new` if we can `nqp::create` [84311b77]
    + Introduce `IterationBuffer.List` and use throughout setting [8c10da6a]
    + Simplify initialization of `CompUnit::RepositoryRegistry` [0425d927][8e1cd01a]
    + Initialize more at setting compile time [92735770][688cbac1][06dfbf02]

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Add missing `js` condition in #?if [0fb95aef]
    + Fix QAST crash in `for …` opt with Rats [2af789d7]\
    + Cover new `for` opts [996742e5]
    + Check `for ^10 .reverse {}` opt is done [60d64e10]
    + Cover more `for` opts [bab9a8d7]
    + [v6.d REVIEW] De-roast hyper perf test [7d99bf1b]
    + [v6.d REVIEW] Move traits spec from roast [24ccf084]
    + [v6.d REVIEW] Move questionable parametarization test from roast [00799be0]
    + [v6.d REVIEW] Unspec postfix->prefix non-optimization [b231a963]
    + [v6.d REVIEW] De-spec where regex block tests [7efecee1]
    + Fix wrong type of result in `for 1.5 … 2.5 {}` [f8d91b9e]
    + Fix SEGV test [0d986070]
    + MVM_JIT_LOG has been removed [2d7724f8]
    + Move sum perf test from roast [f1ee08dc]
    + Cover profiler crash [5ff64514]
    + Document purpose of non-normalizing rat routine [4a968059]
    + Teach DIVIDE_NUMBERS helper to normalize ZDRs [70ea8830]
    + Remove trailing whitespace [d2f9b6fc]
    + Add S32-io/mkdir_rmdir.t to list of test files to run [d3ba449f]
    + Use actual value in `constant` typecheck error [1ff9fa32]
    + [5f91e71b][f30b6470][e48e7500][de277920][8bb34ff0][687a3cbb][acd8325c][bda8c1ea][5f3579eb][5a974cb9][02fbbc0c][43919c6b]