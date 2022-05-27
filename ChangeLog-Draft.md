**⚠ Feel free to edit this page.**

New in 2022.05:

+ Changes:
    + Allow optional : on LHS of signature binding declaration [20fd4f04]
    + Make &[max] and &[min] return RHS for ties [175e716f]
    + Make handles on attribute of type object more natural [1c04360d]
    + allow openbsd to locate shared libraries by version [5abd57a8]
    + Allow :from<Raku> in identities [3051eefa]
    + Reconsider the way `$*PERL` is deprecated [10d73ada]

+ Additions:
    + Categorize exceptions thrown by role appliers [7a2f3b19][9155b92b]
      [d79a261d][86d2a75a]
    + Add :real named argument to DateTime.posix [1ffedd66]

+ Removals:

+ Efficiency:
    + Slightly speedup exponentiation by Ints [6f6fd1f7][1a12c34d]
    + Fix unneeded dependency check [636c805e]
    + Make .tail() on native arrays 25x as fast [7a25fc91]
    + Make .head/.tail faster on native arrays [7a25fc91][3c47f1d4][73b43e5f]
    + Get back to using Lock in Stash and CompUnit [ddef6461]

+ Fixes:
    + Fix install issue on JVM [e4ba84af]
    + Fix exponentiation by large negative Ints and speedup exponentiation by
      any sized negative Ints [c66c98fe][e4ae4737][b2c44bf3]
    + Fix for positional argument binding [83ea6474]
    + Fix infix le on two native strings [e93447cf]
    + Set empty list/hash on first access [aaa5615c]
    + Resolve race conditions when working with symbols and repositories
      [6fc2e6c6][0293ae58][ad2fdca4][d1b58910][f5dbd15a][082c7122][466a21d3]
      [cef53ac1][2e17ca3d][8940d688][95fb9260][3b4061f6][c2f495b0][18c19fc9]
      [6b117a36][2c6bccb4]
    + Fix cases where DESTROY is invoked on its own stack [a5cf1227]

+ Internal:
    + Update BUILDPLAN helper module to uint renumbering [bea59762]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Update the meta info of the core (#4856) [ce86a7db]
    + Rename CompUnit::PrecompilationStore::File -> FileSystem [add767e2]
    + Turn some else/if sequences into elsifs in binder [ca5cfed8]
    + Do JS backend check only once [0e55e9ff]
    + Make compiler config related info more constant [36bdd01a]
    + Reinstate CATCH versus LEAVE [bf979d08]
    + Put CATCH blocks at the start of the scope [9f8eea41]
    + Add CUR::Staging.candidates method [50025c1a]
    + Introduce (Exception|Cool).Failure coercer [51c00fdd]
    + Add missing ":setting-only" parameter [b84a6d2e]
    + Lose one variable in Code.is_generic [280a2090]
    + Be stricter on the .map iterators [b01c493a]
    + Remove superfluous return statements [a84e1684]
    + Cleanup scope exit-handling [080abcd8]
    + Simplify setting up standard handles (#4919) [64317c4e]
    + Some World micro-optimizations [8f70f8db]
    + Micro-optimize the (Code|Block).clone method in the bootstrap [9a29735d]
    + Reduce code size of before / after [e9de06b8]
    + Make Date.new(Str) a few % faster [39298f10]
    + Implement d8ff3ade1eba493 on master [217960e2]
    + Make ThreadPoolSchedule.(initial|max)_threads uints [59d07871]
    + (General|Timer)Worker don't need a queue attribute [556f1a2a]
    + Some more BUILDPLAN helper tweaks [9fd893f7]
    + Hopefully unbreak the JVM build [19c3bd18]
    + Merge pull request #4906 from rakudo/release-2022.04 [a2601fbf]
    + Merge pull request #4891 from MasterDuke17/speedup_exponentiation_by_Ints [8140c55b]
    + Merge pull request #4908 from MasterDuke17/fix_and_speedup_exponentiation_by_negative_Ints [bfad9bd6]
    + Merge pull request #4909 from vrurg/rakudo-4864 [92ee0a74]
    + Merge pull request #4912 from vrurg/role-applier-exception [74a60a96]
    + Bump NQP to get a MoarVM fix for missing write barriers [1f37c1c7]
    + Merge pull request #4917 from vrurg/problem-solving-323 [6bd19e40]
    + Merge pull request #4929 from vrurg/problem-solving-323-finalize-fix [f93aed0b]
    + Merge pull request #4934 from vrurg/problem-solving-323-back-to-lock [1c468054]
    + Merge pull request #4937 from vrurg/dynamic-var-deprecation [214366a1]