**⚠ Feel free to edit this page.**

New in 2024.12:

+ Improvements:
    + Re-imagine .polymod as an iterator [c81d9cfe]
    + Simplify Cool.substr-eq candidates [da291b55]
    + Allow *-x (aka a Callable) for position in .substr-eq [c32cb4f6]
    + Re-imagine .substr-rw handling [6182ed58][ba526e30]
    + when starting a Thread, also set its thread name [34cd4c58]
    + Allow a value of 0 with :vent-at [c972df68]
    + Fail gracefully when REPL is initialized without TTY [6c088c8c]
    + Make .trans only assign to $/ if it's assignable [097d6680]
    + Check positional .trans args earlier [59bfd7f6]
    + Some .trans optimizations (upto 50% faster in some cases)
      [de79080d][f5322142][e0c25da2]
    + Make $*USER / $*GROUP provide some string values on Windows [0911eca2]
    + Issue a warning for .trans(abc => ...) [03e2ee74]
    + Make .trans(Regex => Str) about 3 as fast [8365a5de]

+ Additions:
    + Add VM.remote-debugging method [4a93b413]

+ Fixes:
    + Fix using Iterables as indices in multidim array slice [0ff3efff]
    + Re-imagine IO::CatHandle internals [00a09d92]
    + Fix t/04-nativecall/25-embedded.c [76f62fe7]
    + Make "AAS" .. "ABS" use standard .succ semantics in 6.e [7c412a11]
    + Remove the auto-wrapping rlwrap hack [dc034250]
    + Don't use ANSI color in error messages always [a917cf03]
    + Restore old logic in find_best_dispatchee [65a98ce2]
    + [JVM] Remove workarounds for broken deserialization of nqp::null
      [3470f838]
    + [JVM] Unbreak usage of "hash" with named args [d3d08962]
    + Make sure Map.new has an NQP hash always [ba3b24cf]
    + Fix `dir` to give "." and ".." again [b1c40624]
    + Restore error message on Junction sub-sig binding error [5ff3eafe]
    + Have to make sure scalars don't make it into nativecallcast. [8765d617]
    + Fix .Str / .gist / .raku on self-referencing QuantHashes [1340c2b0]
    + Don't use Match::chomp on string [ca7933b8]
    + Type second param of proto for Stash::ASSIGN-KEY [ef46c8e9]
    + Handle classes that don't have a find_method also [e7945cf9]
    + Make (almost) any Failure in a slice throw immediately [a4b87c91]
    + Fix stringification of self referential Hashes [a047a8f7]
    + Decont Routine object when looking for attribute (#5708) [JVM]
      [e4e22694]
    + Fix issues with slices with N..* ranges [65ec7f30]
    + Fix issue with .polymod and fixed number of divisors [c6872fb0]
    + Fix remaining issue with polymod [818a543a]
    + Fix support for .substr-rw(Callable, x) [0ceb4be2]

+ Deprecations:

+ Internal:
    + Some minor tweaks in Main [c697cf04]
    + Remove most of NQP in Range.iterator [f1e2ad94]
    + Internally document the REPL.ctxsave method better [55e40088]
    + Add test for successful use of adverbs on hashes with infixes [d00d8497]
    + Azure run rakuast tests [ad3e9c57][cfa5115c]
    + Assorted test related fixes on Windows [f2c70c7f][686a65d1][65451f83]
      [c772ad8e][82dd2f6d][3820a9ba]
    + Fix tests on Win/cl/debug, make runner resilient to long paths [3b2fb62a]
      [61ee2fdf]
    + Reimagine Azure CI [2208db21][81f2dbe4][e7928e83]
    + don't call nqp::rebless on every statement [38e655f4]
    + Update release guide and Akefile to align with current practice.
      [aa385bb9]

+ RakuAST Development:
    + 3 commits, 142/153 (make test), and 1158/1355 (make spectest)
      [3f0f974e][485474df][d1c99054]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Merge pull request #5672 from rakudo/release-2024.10 [e8efeccd]
    + Bump NQP for timo++ inline recursion fixes on MoarVM [450d5486]
    + Bump NQP to get libuv bump in MoarVM [50345ec8]
    + Bump NQP to get libuv bump, dogbert++ [f2e5f2c4]
    + Bump NQP to fix some MoarVM compiler warnings [02910e43]
    + Remove some dead code [2053ea98]
    + Remove some more (now) dead code [93baf309]
    + Bump NQP to get Timo's latest fixes [4e051c5b]
    + Bump NQP to get latest MasterDuke's fixes [fd29555b]
    + Use Raku-friendy TPRF Alias [48d3e2ce]
    + Use skip-rest instead of skipping all tests [JVM] [df2ae397]
    + Bump NQP to get patrickb's longjmp Windows fixes [b6a72ac4]
    + Make sure test compiles without RakuAST [fa72e6be]
    + Fix docu typos [0db7149f]
    + Bump NQP to get bartolin's JVM fixes [ba84cd99]
    + Bump NQP to get new REPL mode settings ab5tract++ [167d1dd9]
    + Fix typo in help [238e313e]
    + Bump NQP to get bartolin++ attrinited fixes [JVM] [b1f741f3]
    + Bump NQP to get latest bartolin++ JVM fixes [7d29c62a]
    + Bump NQP to get MasterDuke++ UBSAN fixes on MoarVM [2147e6b8]
    + Merge pull request #5699 from patrickbkr/azure-run-rakuast-tests [24a1cdbb]
    + Merge pull request #5700 from patrickbkr/fix-win-is-run [1ff7f085]
    + Bump NQP to get Windows long path fixes [c632dd77]
    + Merge pull request #5702 from patrickbkr/win-long-paths [461b81f7]
    + Bump NQP to get run failure exit code fixes [JVM] [530e2059]
    + Merge pull request #5706 from rakudo/azure_improvements_squashed [dd45859f]
    + Bump NQP to get MasterDuke++ fast path comparison fix [936c3569]
    + Merge pull request #5684 from rakudo/missing_decont_in_typedpointer_at-pos [10397f16]
    + Bump NQP to get Timo++ "is-debugserver-running" syscall [998fccfb]
    + .trans(Pair:D) in which key / value not defined, is a noop [42675f13]
    + Bump NQP to get MoarVM debugserver fixes [9bf3be4d]
    + Fix stupid typo [a01021a9]
    + Fix issue introduced with 8365a5deb4 [4082d2c7]
    + Revert "Fix issue introduced with 8365a5deb4" [7e5e210f]
    + Fix copy-pasto, spotted by bartolin++ [22a5b0ec]
