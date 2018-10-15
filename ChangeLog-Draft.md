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
  + Additions:
    + Zero-Denominator Rationals are now normalized on creation [671c4115]
    + [6.d] `start` in sink context now automatically attaches exception handler [6ee5f757]
    + [6.d] DefiniteHOWs' (type smileys) default default is now the base type [38b198c9]
    + [6.d] Constructs `$()`/`@()`/`%()` no longer have any `$/`-related magic [bb88a032]
  + Removals:
    + …
  + Build system:
    + …
  + Efficiency:
    + Make `==` with Rationals up to 1.55x as fast [c5a2eb81]
    + Make Rational `===` Rational 2.47x as fast [97e8413b]
  + Internal:
    + …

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