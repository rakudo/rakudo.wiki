**⚠ Feel free to edit this page.**

New in 2022.05:

+ Changes:
    + Allow optional : on LHS of signature binding declaration [20fd4f04]
    + Make &[max] and &[min] return RHS for ties [175e716f]
    + Make handles on attribute of type object more natural [1c04360d]
    + Allow openbsd to locate shared libraries by version [5abd57a8]
    + Allow :from<Raku> in identities [3051eefa]
    + Reconsider the way `$*PERL` is deprecated [10d73ada]
    + Allow setting ThreadPoolScheduler's max_threads to semi-infinite
      value [4e56f241] [b0ebb5e6] [febff8fb]

+ Additions:
    + Categorize exceptions thrown by role appliers [7a2f3b19][9155b92b]
      [d79a261d][86d2a75a]
    + Add :real named argument to DateTime.posix [1ffedd66]
    + Introduce (Exception|Cool).Failure coercer [51c00fdd]

+ Removals:

+ Efficiency:
    + Slightly speedup exponentiation by Ints [6f6fd1f7][1a12c34d]
    + Fix unneeded dependency check [636c805e]
    + Make .tail() on native arrays 25x as fast [7a25fc91]
    + Make .head/.tail faster on native arrays [7a25fc91][3c47f1d4][73b43e5f]
    + Make Date.new(Str) a few % faster [39298f10]
    + Make block exit handling faster for blocks having phasers [9a29735d]
      [080abcd8]

+ Fixes:
    + Fix install issue on JVM [e4ba84af]
    + Fix exponentiation by large negative Ints and speedup exponentiation by
      any sized negative Ints [c66c98fe][e4ae4737][b2c44bf3]
    + Fix for positional argument binding [83ea6474]
    + Fix infix le on two native strings [e93447cf]
    + Fix execution error when referencing non-existing captures [aaa5615c]
    + Remove counterproductive fallback from ModuleLoader [217960e2]
    + Resolve race conditions when working with symbols and repositories
      [6fc2e6c6][0293ae58][ad2fdca4][d1b58910][f5dbd15a][082c7122][466a21d3]
      [cef53ac1][2e17ca3d][8940d688][95fb9260][3b4061f6][c2f495b0][18c19fc9]
      [6b117a36][2c6bccb4][ddef6461][a5cf1227]
    + Make "make test" clean on newer MacOSes [a6a856a4]
    + Fix my %h is (Set|Bag|Mix|)Hash = foo [62b6792a][51fd091a]

+ Internal:
    + Update BUILDPLAN helper module to uint renumbering [bea59762][9fd893f7]
    + Let core module installer use information from Compiler object [ce86a7db]
    + Put CATCH blocks at the start of the scope for maintainability [9f8eea41]
    + Various micro optimizations and dead code removal [ca5cfed8][0e55e9ff]
      [36bdd01a][280a2090][b01c493a][a84e1684][64317c4e][8f70f8db][b84a6d2e]
      [59d07871][556f1a2a][bf979d08][e9de06b8][ce86a7db]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Rename CompUnit::PrecompilationStore::File -> FileSystem [add767e2]
    + Add CUR::Staging.candidates method [50025c1a]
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
    + Some tweaks with Hyper [d09bde66]
    + Update release_guide.pod [b15394b6](
    + Defer release again.  This time by only two days. [ab8ef0bf]
    + Merge pull request #4941 from rakudo/vrurg-unlimited-threads [77bc0304]