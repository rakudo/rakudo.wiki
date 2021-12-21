**⚠ Feel free to edit this page.**

New in 2021.12:

+ Deprecations:

+ Additions:
    + [99bc766e] Add is-wrapped method to Routine (#4579)
    + [d88d1cc0] Introducing RAKUDO_PRECOMPILATION_PROGRESS
    + [dba8dbb0] Add In Memoriam stub for David H. Adler
    + [ad145b4c] Add a IterationBuffer.new(iterable) candidate (#4599)
    + [259d29b3] Add IterationBuffer.unshift/prepend methods (#4641)
    + [1fc8cce3] Add knowledge about MacOS Monterey

+ Changes:
    + [a8c579b6] Remove tai-offset-nanos from CORE::.keys
    + [d619e026] Make .subst-mutate faster by simplifying proto
    + [2204c7cb] Make .match faster by simplifying proto
    + [0dae67a6] Make .subst upto 1.9x as fast
    + [8fd65670] Remove redundant multi method list(QuantHash:U:)
    + [82a9ca4f] Replace some empty TWEAKs by "is built"s
    + [85df0ba1][3229ef12][2df1d01a][091005f3][9ad99eb9][441e103f]
      [0d84699c][5de7faf4][e4b0ddf9][1fbeb4c6][f9aa1d65] Better cope with
      megamorphic callsites after new-disp
    + [5db6a344][138aca10][694f648b][7b188795][15a13ffc] Support
      Terminal::LineEditor in the Raku REPL
    + [65987460] Change SetHash.values() from `is rw` to `is raw`
    + [57387455] Very simple ACCEPTS for Int:D vs Int:D (#4625)
    + [641a86d5][832a8476][bf2a07fb][856f1af0] Get either parametric or
      concrete roles in MRO when requested
    + [8cb674ac] Create checksums for release files
    + [a31db709] Clean up list of people to ask for rakudo.org access
    + [92c490ee] Micro-optiize IterationBuffer.append(IterationBuffer:D)
    + [eb837dee] Remove support for use experimental :collation (#4616)
    + [f67fb4ab][30a7e94e][889754d5][d46a826f][ad5cc86f][f20d448e]
      [452781f3][624f3a7a][02539e96][3e3b5ca8][01470de8][a6633242]
      [d5b98cf7] New disp nativecall (#4629)
    + [b3b4ca21] Update Release Guide to have actual information (#4639)
    + [74c8c861] Make Date.new(year,month,day) about 40% faster
    + [ad1fddbb] Make Telemetry::snap(:head) return the filename
    + [afc56429] Make the max number of threads depend on number of cores
      (#4652)
    + [4e23452c] Make Inline::Perl5 installation suggestion complete
    + [4985f8a6][8642808e] Speedup Instant.Num by manual inlining
    + [57adbb1e] Add "ceiling" as a suggestion for "ceil"
    + [c7e456d3] Reduce number of nqp::cpucores calls (#4659)

+ Fixes:
    + [42738187] Make enums and Bool throw on .new
    + [7ab396a0] Use distribution specific comp unit ids in CURFS
    + [1ea47322][15ed1566] Fix X::Assignment::RO message when assignment to
      Nil is attempted
    + [1d0a903a] Make sure return value of Str.match is threadsafe
    + [62c04646] Fix gisting Buf or Blob parameterized with an unsized type
    + [e99e2742] Use better default for nativesize in Buf/Blob gist
    + [1fec0ef2] Clarify let and temp operators
    + [3ef09a72] Make StrDistance.ACCEPTS also a multi
    + [ce0d31fb] Make sure IO::Path.slurp returns failures
    + [e98e17da] Make sure ParallelSequence is included in shas
    + [4329a995][c6e24eba][034768de][e6a68a94][088e0c4e] Fix handling of
      constrained Mu parameters in signature smartmatching
    + [ea42b3df][5e1f25d9][32e307b6][90307035][aeaf6f5e] Prevent rebinding
      for readonly parameters [PR #4536]
    + [db136bc5] Fix segfaults when multiple threads initialize dynamics
    + [4c238bdc] Make concurrent access to an enum by value safe (#4634)
    + [b994c6bb] Fix CATCH blocks setting $! leading to serialization errors
      with BEGIN time exceptions
    + [57801d59] Fix stupid copy-pasto, fixes #4660
    + [f029ac83] Minimal change for fix on MacOS Monterey
    + [27082897][58c3d950][d4914edd][af0153df][545f8d0e] Don't suggest
      method of the same name as "not found"
    + [1ef7019b] [JVM] Don't let signal(SIGINT) break the REPL
    + [d301860e] [JVM] Skip or todo failing tests for JVM
    + [7772b737] Restore larger limit for using string_to_int on 64bit systems

+ Internal:
    + [560ff8c6] Lift $!do reading out of `for` loop body
    + [6bd955e6] Fix unnecessary boxing by routines with native return types
    + [3127861c] Prepare extops for a MoarVM internals change
    + [380c7758] Reduce visibility of Str internal classes
    + [c50bc998] Only simplify protos on the MoarVM backend
    + [ab02205e] Add a missing MVMROOT in extops
    + [24333b11] Remove an unnecessary decont on a hot path

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + [f2e77293] Bump NQP to get all of the MoarVM fixes
    + [665adc06] Merge pull request #4591 from rakudo/megamorphic-handlers
    + [0412a81f] Fix typos
    + [a8329f6f] Bump NQP to get the latest MoarVM fixes
    + [6e5c17f1] Remove Exception class that was needed for a PR
    + [b258de0b] Bump Rakudo to get the latest MoarVM fixes
    + [ee67f07b] Bump NQP to get latst MoarVM fixes
    + [0a411e1f] Bump NQP to get latest NQP fixes
    + [00639099] Merge branch 'master' into dispatcher-replace-arg-syscall
    + [5e68d56a] Merge pull request #4604 from
      rakudo/dispatcher-replace-arg-syscall
    + [f3203207] Revert "Bump NQP to get latest NQP fixes"
    + [82bf10d6] use dispatcher-replace-arg in some dispatchers
    + [a507f7c0] Bring dispatchers into their previous state
    + [fca63e6c] Bump NQP to get MoarVM's simplified return handling
    + [3d80bec7] Bump NQP to get latest alloca MoarVM fixes
    + [b9611b63] Bump NQP to get the latest MoarVM fixes
    + [5c81e9fc] Bump NQP to JVM decoder fixes
    + [95164a76] Bump NQP to het MoarVM's JITted return fix
    + [505ffbfa] Bump NQP to get all of the NativeCall support
    + [0aba016c] Revert "Disallow cmp with a Junction (#4618)"
    + [5f844102] Disallow cmp with a Junction (#4618)
    + [5a6d1ee3] Bump NQP with a properly merged nativecall branch
    + [a1002b19] Revert "New disp nativecall (#4629)"
    + [6fce35ba] Bump NQP to get two of nine's MoarVM fixes
    + [974a381d] Update next release date
    + [d1bda7b5] Bump NQP for various MoarVM and NQP fixes
    + [106769ef] Update next release date again