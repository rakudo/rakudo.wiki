**⚠ Feel free to edit this page.**

New in 2021.12:

+ Deprecations:

+ Additions:
    + Add is-wrapped method to Routine (#4579) [99bc766e]
    + Introducing RAKUDO_PRECOMPILATION_PROGRESS [d88d1cc0]
    + Add In Memoriam stub for David H. Adler [dba8dbb0]
    + Add a IterationBuffer.new(iterable) candidate (#4599) [ad145b4c]
    + Add IterationBuffer.unshift/prepend methods (#4641) [259d29b3]
    + Add knowledge about MacOS Monterey [1fc8cce3]
    + Add the ability to display any default values in sub MAIN to the default
      USAGE message [0b286ed2]

+ Changes:
    + Remove tai-offset-nanos from CORE::.keys [a8c579b6]
    + Make .subst-mutate faster by simplifying proto [d619e026]
    + Make .match faster by simplifying proto [2204c7cb]
    + Make .subst upto 1.9x as fast [0dae67a6]
    + Remove redundant multi method list(QuantHash:U:) [8fd65670]
    + Replace some empty TWEAKs by "is built"s [82a9ca4f]
    + Better cope with megamorphic callsites after new-disp [85df0ba1]
      [3229ef12][2df1d01a][091005f3][9ad99eb9][441e103f][0d84699c][5de7faf4]
      [e4b0ddf9][1fbeb4c6][f9aa1d65]
    + Support Terminal::LineEditor in the Raku REPL [5db6a344][138aca10]
      [694f648b][7b188795][15a13ffc]
    + Change SetHash.values() from `is rw` to `is raw` [65987460]
    + Very simple ACCEPTS for Int:D vs Int:D (#4625) [57387455]
    + Get either parametric or concrete roles in MRO when requested [641a86d5]
      [832a8476][bf2a07fb][856f1af0]
    + Create checksums for release files [8cb674ac]
    + Clean up list of people to ask for rakudo.org access [a31db709]
    + Micro-optiize IterationBuffer.append(IterationBuffer:D) [92c490ee]
    + Remove support for use experimental :collation (#4616) [eb837dee]
    + New disp nativecall (#4629) [f67fb4ab][30a7e94e][889754d5][d46a826f]
      [ad5cc86f][f20d448e][452781f3][624f3a7a][02539e96][3e3b5ca8][01470de8]
      [a6633242][d5b98cf7]
    + Update Release Guide to have actual information (#4639) [b3b4ca21]
    + Make Date.new(year,month,day) about 40% faster [74c8c861]
    + Make Telemetry::snap(:head) return the filename [ad1fddbb]
    + Make the max number of threads depend on number of cores (#4652)
      [afc56429]
    + Make Inline::Perl5 installation suggestion complete [4e23452c]
    + Speedup Instant.Num by manual inlining [4985f8a6][8642808e]
    + Add "ceiling" as a suggestion for "ceil" [57adbb1e]
    + Reduce number of nqp::cpucores calls (#4659) [c7e456d3]

+ Fixes:
    + Make enums and Bool throw on .new [42738187]
    + Use distribution specific comp unit ids in CURFS [7ab396a0]
    + Fix X::Assignment::RO message when assignment to Nil is attempted
      [1ea47322][15ed1566]
    + Make sure return value of Str.match is threadsafe [1d0a903a]
    + Fix gisting Buf or Blob parameterized with an unsized type [62c04646]
    + Use better default for nativesize in Buf/Blob gist [e99e2742]
    + Clarify let and temp operators [1fec0ef2]
    + Make StrDistance.ACCEPTS also a multi [3ef09a72]
    + Make sure IO::Path.slurp returns failures [ce0d31fb]
    + Make sure ParallelSequence is included in shas [e98e17da]
    + Fix handling of constrained Mu parameters in signature smartmatching
      [4329a995][c6e24eba][034768de][e6a68a94][088e0c4e]
    + Prevent rebinding for readonly parameters [PR #4536] [ea42b3df][5e1f25d9]
      [32e307b6][90307035][aeaf6f5e]
    + Fix segfaults when multiple threads initialize dynamics [db136bc5]
    + Make concurrent access to an enum by value safe (#4634) [4c238bdc]
    + Fix CATCH blocks setting $! leading to serialization errors with BEGIN
      time exceptions [b994c6bb]
    + Fix stupid copy-pasto, fixes #4660 [57801d59]
    + Minimal change for fix on MacOS Monterey [f029ac83]
    + Don't suggest method of the same name as "not found" [27082897][58c3d950]
      [d4914edd][af0153df][545f8d0e]
    + [JVM] Don't let signal(SIGINT) break the REPL [1ef7019b]
    + [JVM] Skip or todo failing tests for JVM [d301860e]
    + Restore larger limit for using string_to_int on 64bit systems [7772b737]
    + Fix segfaults due to concurrent hash access in parallel module loading
      [835d0f12]
    + Fix removing proxies in native calls [f0713c42][a6fad879]

+ Internal:
    + Lift $!do reading out of `for` loop body [560ff8c6]
    + Fix unnecessary boxing by routines with native return types [6bd955e6]
    + Prepare extops for a MoarVM internals change [3127861c]
    + Reduce visibility of Str internal classes [380c7758]
    + Only simplify protos on the MoarVM backend [c50bc998]
    + Add a missing MVMROOT in extops [ab02205e]
    + Remove an unnecessary decont on a hot path [24333b11]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Bump NQP to get all of the MoarVM fixes [f2e77293]
    + Merge pull request #4591 from rakudo/megamorphic-handlers [665adc06]
    + Fix typos [0412a81f]
    + Bump NQP to get the latest MoarVM fixes [a8329f6f]
    + Remove Exception class that was needed for a PR [6e5c17f1]
    + Bump Rakudo to get the latest MoarVM fixes [b258de0b]
    + Bump NQP to get latst MoarVM fixes [ee67f07b]
    + Bump NQP to get latest NQP fixes [0a411e1f]
    + Merge branch 'master' into dispatcher-replace-arg-syscall [00639099]
    + Merge pull request #4604 from rakudo/dispatcher-replace-arg-syscall
      [5e68d56a]
    + Revert "Bump NQP to get latest NQP fixes" [f3203207]
    + use dispatcher-replace-arg in some dispatchers [82bf10d6]
    + Bring dispatchers into their previous state [a507f7c0]
    + Bump NQP to get MoarVM's simplified return handling [fca63e6c]
    + Bump NQP to get latest alloca MoarVM fixes [3d80bec7]
    + Bump NQP to get the latest MoarVM fixes [b9611b63]
    + Bump NQP to JVM decoder fixes [5c81e9fc]
    + Bump NQP to het MoarVM's JITted return fix [95164a76]
    + Bump NQP to get all of the NativeCall support [505ffbfa]
    + Revert "Disallow cmp with a Junction (#4618)" [0aba016c]
    + Disallow cmp with a Junction (#4618) [5f844102]
    + Bump NQP with a properly merged nativecall branch [5a6d1ee3]
    + Revert "New disp nativecall (#4629)" [a1002b19]
    + Bump NQP to get two of nine's MoarVM fixes [6fce35ba]
    + Update next release date [974a381d]
    + Bump NQP for various MoarVM and NQP fixes [d1bda7b5]
    + Update next release date again [106769ef]
    + Update changelog + announcement [ea0f8067]
    + Revert "[release] Bump NQP revision to 2021.10" [6faaf389]
    + Revert "[release] Bump VERSION to 2021.10" [4a4481f4]
    + [release] Bump NQP revision to 2021.10 [d623d332]
    + [release] Bump VERSION to 2021.10 [b7d5acec]
    + Merge pull request #4585 from rakudo/release-2021.10 [6dc3a470]
    + Merge pull request #4584 from rakudo/no-tai-offset-nanos [736ffd22]
    + Merge pull request #4589 from rakudo/fix-native-result-dispatch
      [a3c68bdf]
    + Merge pull request #4580 from vrurg/disable-enum-instantiation [d37b1118]
    + Merge pull request #4597 from rakudo/fix-unneeded-reprecompilation
      [165a883d]
    + Merge pull request #4594 from vrurg/immutable-nil-error [4fece613]
    + Merge pull request #4600 from dumarchie/master [6278c4f7]
    + Merge pull request #4605 from
      MasterDuke17/fix_trying_to_gist_a_buf_parameterized_with_unsized_type
      [58f53663]
    + Merge pull request #4607 from
      MasterDuke17/use_better_default_for_nativesize_in_buf_gist [580b3ba7]
    + Merge pull request #4602 from vrurg/rakudo_1433 [8986875e]
    + Merge pull request #4573 from Kaiepi/subsignature-accepts [dc182f5d]
    + Prevent rebinding for readonly parameters [PR #4536] [e8a48286]
    + Merge pull request #4623 from japhb/support-terminal-lineeditor
      [49022999]
    + Merge pull request #4627 from MasterDuke17/consistently_use_is-raw_for
      (Mix|Bag|Set)Hash_.values [4ea2ca2d]
    + Merge pull request #4622 from rakudo/fix_stash_threading_issues
      [09f5069c]
    + Merge pull request #4635 from vrurg/rework-mro-roles [d3885262]
    + Add a hook for custom dispatchers on callables [6bea03b4]
    + API for asking whether the compiler supports a certain nqp op [f5c624cf]
    + Fix NativeCall performance regression on new-disp [1e746759]
    + Replace generic and specialized NativeCall code with boot-foreign-code
      dispatcher [988a1902]
    + Handle explicitly managed strings getting passed to native functions
      [4a7e83cd]
    + Support passing Proxy to native routines [10d86ff9]
    + Unbox Ints passed to native routines during dispatch [240fdb4c]
    + Ignore fallback methods when looking for CUSTOM-DISPATCHER in dispatch
      [246872cc]
    + Unbox CPointer objects when passed to native routines [100f63f2]
    + Unbox strings passed to native routines [f632575d]
    + Unbox nums for native calls [54803e82]
    + Remove obsolete runtime compilation of native function bodies [7199ea6b]
    + Merge pull request #4455 from patrickbkr/release-announcements [9794ca44]
    + Merge pull request #4640 from patrickbkr/update-people-to-ask-for-access
      [b0b97172]
    + Load raku-nativecall dispatcher code at BEGIN time [6093c054]
    + New disp nativecall (#4629) [ae8fec57]
    + Revert "New disp nativecall (#4629)" [1cf360db]
    + Merge pull request #4645 from rakudo/new-disp-nativecall [254a9cb3]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [cca98704]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [54649dd2]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [61ebf9a5]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [b06eae3c]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [c39660de]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [8ef34ad8]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [2b905605]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [d3a95f89]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [6380be95]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [8a48c140]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [925d0bef]
    + Merge pull request #4650 from
      MasterDuke17/do_not_suggest_method_of_same_name [3e050a86]
    + Merge pull request #4651 from MasterDuke17/speedup_Instant.Num [b405d417]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [559b2b31]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [b25b5840]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [19ce5806]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [343a7861]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [f4ba6187]
    + Merge pull request #4670 from
      MasterDuke17/restore_larger_limit_for_using_string_to_int_on_64bit_systems
      [0851a253]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [5873a8c5]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [efbf8ea4]
    + Bump NQP to get nine++'s MoarVM fixes [96919e52]
    + Merge pull request #4679 from rakudo/fix_concurrent_module_loading
      [f4d7c4f3]
    + Merge pull request #4676 from rakudo/fix_removing_proxies_in_native_calls
      [26dd2f48]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [2e544092]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [d34d4025]
    + Merge branch 'master' of https://github.com/rakudo/rakudo [0cb621ea]
