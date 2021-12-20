**⚠ Feel free to edit this page.**

New in 2021.12:

+ Deprecations:

+ Additions:
    + [99bc766e2] Add is-wrapped method to Routine (#4579)
    + [d88d1cc0e] Introducing RAKUDO_PRECOMPILATION_PROGRESS
    + [dba8dbb04] Add In Memoriam stub for David H. Adler
    + [ad145b4c5] Add a IterationBuffer.new(iterable) candidate (#4599)
    + [259d29b36] Add IterationBuffer.unshift/prepend methods (#4641)
    + [1fc8cce31] Add knowledge about MacOS Monterey

+ Changes:
    + [a8c579b6f] Remove tai-offset-nanos from CORE::.keys
    + [d619e026f] Make .subst-mutate faster by simplifying proto
    + [2204c7cbc] Make .match faster by simplifying proto
    + [0dae67a60] Make .subst upto 1.9x as fast
    + [8fd65670f] Remove redundant multi method list(QuantHash:U:)
    + [82a9ca4fe] Replace some empty TWEAKs by "is built"s
    + [85df0ba1a][3229ef12f][2df1d01a6][091005f35][9ad99eb93][441e103f8]
      [0d84699c3][5de7faf40][e4b0ddf97][1fbeb4c6b][f9aa1d656] Better cope with
      megamorphic callsites after new-disp
    + [5db6a3441][138aca105][694f648b8][7b1887952][15a13ffc8] Support
      Terminal::LineEditor in the Raku REPL
    + [659874602] Change SetHash.values() from `is rw` to `is raw`
    + [57387455d] Very simple ACCEPTS for Int:D vs Int:D (#4625)
    + [641a86d54][832a84768][bf2a07fbd][856f1af0b] Get either parametric or
      concrete roles in MRO when requested
    + [8cb674ac1] Create checksums for release files
    + [a31db709c] Clean up list of people to ask for rakudo.org access
    + [92c490ee4] Micro-optiize IterationBuffer.append(IterationBuffer:D)
    + [eb837deef] Remove support for use experimental :collation (#4616)
    + [f67fb4ab2][30a7e94ed][889754d57][d46a826fe][ad5cc86f8][f20d448ea]
      [452781f38][624f3a7ab][02539e962][3e3b5ca85][01470de88][a66332425]
      [d5b98cf7f] New disp nativecall (#4629)
    + [b3b4ca218] Update Release Guide to have actual information (#4639)
    + [74c8c861f] Make Date.new(year,month,day) about 40% faster
    + [ad1fddbb3] Make Telemetry::snap(:head) return the filename
    + [afc564293] Make the max number of threads depend on number of cores
      (#4652)
    + [4e23452c0] Make Inline::Perl5 installation suggestion complete
    + [4985f8a6d][8642808e5] Speedup Instant.Num by manual inlining
    + [57adbb1ef] Add "ceiling" as a suggestion for "ceil"
    + [c7e456d35] Reduce number of nqp::cpucores calls (#4659)

+ Fixes:
    + [427381870] Make enums and Bool throw on .new
    + [7ab396a02] Use distribution specific comp unit ids in CURFS
    + [1ea47322a][15ed1566a] Fix X::Assignment::RO message when assignment to
      Nil is attempted
    + [1d0a903a8] Make sure return value of Str.match is threadsafe
    + [62c046465] Fix gisting Buf or Blob parameterized with an unsized type
    + [e99e27426] Use better default for nativesize in Buf/Blob gist
    + [1fec0ef26] Clarify let and temp operators
    + [3ef09a72e] Make StrDistance.ACCEPTS also a multi
    + [ce0d31fb9] Make sure IO::Path.slurp returns failures
    + [e98e17da7] Make sure ParallelSequence is included in shas
    + [4329a995f][c6e24ebaa][034768dee][e6a68a94a][088e0c4e2] Fix handling of
      constrained Mu parameters in signature smartmatching
    + [ea42b3dfb][5e1f25d92][32e307b6f][903070358][aeaf6f5ec] Prevent rebinding
      for readonly parameters [PR #4536]
    + [db136bc52] Fix segfaults when multiple threads initialize dynamics
    + [4c238bdc9] Make concurrent access to an enum by value safe (#4634)
    + [b994c6bbb] Fix CATCH blocks setting $! leading to serialization errors
      with BEGIN time exceptions
    + [57801d595] Fix stupid copy-pasto, fixes #4660
    + [f029ac833] Minimal change for fix on MacOS Monterey
    + [27082897b][58c3d9508][d4914edd8][af0153df8][545f8d0e1] Don't suggest
      method of the same name as "not found"
    + [1ef7019be] [JVM] Don't let signal(SIGINT) break the REPL
    + [d301860e5] [JVM] Skip or todo failing tests for JVM
    + [7772b737b] Restore larger limit for using string_to_int on 64bit systems

+ Internal:
    + [560ff8c68] Lift $!do reading out of `for` loop body
    + [6bd955e6e] Fix unnecessary boxing by routines with native return types
    + [3127861cb] Prepare extops for a MoarVM internals change
    + [380c77588] Reduce visibility of Str internal classes
    + [c50bc9985] Only simplify protos on the MoarVM backend
    + [ab02205ed] Add a missing MVMROOT in extops
    + [24333b112] Remove an unnecessary decont on a hot path

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + [f2e772938] Bump NQP to get all of the MoarVM fixes
    + [665adc06c] Merge pull request #4591 from rakudo/megamorphic-handlers
    + [0412a81f8] Fix typos
    + [a8329f6fd] Bump NQP to get the latest MoarVM fixes
    + [6e5c17f1a] Remove Exception class that was needed for a PR
    + [b258de0bf] Bump Rakudo to get the latest MoarVM fixes
    + [ee67f07b7] Bump NQP to get latst MoarVM fixes
    + [0a411e1fd] Bump NQP to get latest NQP fixes
    + [006390995] Merge branch 'master' into dispatcher-replace-arg-syscall
    + [5e68d56a6] Merge pull request #4604 from
      rakudo/dispatcher-replace-arg-syscall
    + [f32032074] Revert "Bump NQP to get latest NQP fixes"
    + [82bf10d6f] use dispatcher-replace-arg in some dispatchers
    + [a507f7c04] Bring dispatchers into their previous state
    + [fca63e6c0] Bump NQP to get MoarVM's simplified return handling
    + [3d80bec7c] Bump NQP to get latest alloca MoarVM fixes
    + [b9611b632] Bump NQP to get the latest MoarVM fixes
    + [5c81e9fcc] Bump NQP to JVM decoder fixes
    + [95164a768] Bump NQP to het MoarVM's JITted return fix
    + [505ffbfa1] Bump NQP to get all of the NativeCall support
    + [0aba016ce] Revert "Disallow cmp with a Junction (#4618)"
    + [5f8441024] Disallow cmp with a Junction (#4618)
    + [5a6d1ee3a] Bump NQP with a properly merged nativecall branch
    + [a1002b198] Revert "New disp nativecall (#4629)"
    + [6fce35ba8] Bump NQP to get two of nine's MoarVM fixes
    + [974a381dc] Update next release date
    + [d1bda7b56] Bump NQP for various MoarVM and NQP fixes
    + [106769efa] Update next release date again