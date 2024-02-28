**⚠ Feel free to edit this page.**

New in 2024.02:

+ Improvements:
    + Better errors for common array parameter mistakes [47fb8c35]

+ Additions:
    + Add Int/Real coercing versions of `infix:<div|mod>` [71c0151a]
    + Implement sub form of &trans, mainly to support feed operators [b238fad8]
    + Provide native int coercers to Int/Cool [a67842ac][1eaa9d71][dc5414d6]

+ Fixes:
    + Avoid leaking repo.lock handle [155818f4][e6207699][7ca96bbd][a723c387]

+ Deprecations:

+ Internal:
    + Ensure `%!mro` is not modified concurrently [761153bc][5c289878]
    * Document and/or streamline dispatchers and related [d176728c][78d4fbc0]
      [344f7978][e6fd943f][02bc10c2][ccbe370a][07049e7f][b151e2d7][35760ceb]
    * Streamline "core" (bootstrap, core, metamodel) [51297879][bae06a2c]
      [6117df24][e93208ce][b0dd4ef4][6b231533][024212cd][8e840a51][19da50e3]
      [88151678][975b6634][1dfd7b4b][9f0d361b][80ac4336][760e7a72][eef53371]
      [02aaf9e9][0b759a7a][614571d2][67153138][4c86ef77][dab2c235][c944dae4]
      [2e4113c5][69877047][d49cd4e0][9a828454][de923f1b][1ce9b4c6][3c9f07a8]
      [24a1e67c][4181d461][2c64cbc7][4f64b487][5585454f][cf773dc2][68cd850f]
      [fd936efe][04229899][3c218265][192d7d0a][3271329c][71dcfd42][52dfda3f]
      [b720babd]

+ RakuAST Development:
    + RakuAST: some nano optimizations [9478d5c7]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Bump NQP for latest NQP optimizations [4277c699]
    + Merge pull request #5519 from vrurg/mro-concurrency-safety [8bd55e11]
    + Bump NQP to get the latest ModuleLoader opts [d4468a41]
    + Bump NQP to get latest NQP micro optimizations [78497ad0]
    + Bump NQP to get cursor micro opts tweaks [382750f3]
    + Bump NQP to get nano-optimizations [c03f42a1]
    + Merge pull request #5519 from vrurg/mro-concurrency-safety [8bd55e11]
    + Merge pull request #4946 from MasterDuke17/add_multis_for_div_and_mod_that_coerce_to_Int_and_Real_respectively [3eba92f5]
    + Bump NQP to get the new nqp::const::SIG_ELEMxxx constants [9afcfd1b]
    + Merge pull request #5525 from rakudo/ugexe-patch-2 [5be1824c]
    + Bump NQP to get latest MoarVM tweaks [5c9156e2]
    + Bump NQP to get latest NQPClassHOW tweaks [93f0d696]
    + Bump NQP to get support for TWEAK in NQP [febe8ee8]
    + Bump NQP to get the latest NQP tweaks [9ff0d34d]
    + Bump NQP to get locking on potential races [9a801dfe]
    + Bump NQP to get latest compose check tweaks [2fa69e87]
    + Bump NQP for the latest tweaks [87791051]
    + Bump NQP to get latest libuv version on MoarVM [cd7fb5cf]
    + Bump NQP to get NQPCapture streamlining [70efd5f3]
    + Merge pull request #5527 from MasterDuke17/improve_error_message_for_common_array_parameter_mistakes [2fc98d18]
    + Bump NQP to get various tweaks [3d1820f7]
    + Bump NQP for NQPMatch streamlining [492c1828]
    + Bump NQP to get a lot of streamlining tweaks [9d193ced]
    + Bump NQP to get cache changes [2a76a524]
    + Bump NQP to get nqp::const::MVM_reg constants [47f2b131]
    + Bump NQP to get multiple TWEAK functionality [b3300ba2]
    + Bump NQP to get proper collision handling for TWEAKs [c456ba18]
    + HOW.archetypes is an instance method [adc30f39]
    + HOW.archetypes is an instance method [11e5ced2]
    + HOW.archetypes is an instance method [6f42c897]
    + HOW.archetypes is an instance method [3267834f]
    + HOW.archetypes is an instance method [b168277b]
    + HOW.archetypes is an instance method [a3bb8444]
    + HOW.archetypes is an instance method [8ca1c482]
    + Revert all "HOW.archetypes is an instance method" commits [ad9fe2eb]
    + Bump NQP for JVM build fix [cf4babd2]
    + Bump NQP to get various fixes [a4d3396e]
