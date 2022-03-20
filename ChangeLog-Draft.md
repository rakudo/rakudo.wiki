**⚠ Feel free to edit this page.**

New in 2022.03:

+ Deprecations:

+ Additions:
    + Expose the `.file` and `.line` methods on `Label` objects [028828ac]
    + Allow `Date` / `DateTime` *day* parameter to be a `Callable` /
      `Whatever` allowing e.g. Date.new(2022,3,*) for the last date in
      March 2022. (#4808) [37756433]
    + Make sure tools/install-dist.p6 is also available as .raku [6ddf7529]

+ Removals:

+ Changes:
    + Make error on `Date.later(:hour|minute|second)` more awesome [7f00f798]
    + Give `.chomp` the possibility to specify a needle (#4739) [cccc3e8c]
    + Improve error message for invalid arguments passed to traits [eb151d53]
    + Test should work with any default version of the language [9425d0fa]

+ Fixes:
    + Un =my= `X::Comp::Group` [74cca333]
    + Turn junctions into value objects [cc3ed94b]
    + Fix a bug with gist over `Junction` keys [df09bef0]
    + Fix classification and categorization over junctions [c50f51f9]
    + Fix typo'd missing : in .nominal_type signature (#4788) [59dcca66]
    + Decrement # of calls in a block if any are optimized away [4d19c236]
    + Fix [native array `.repeated` / `.unique`] issues on JVM backend [b46fed9c]
    + Fix `IO::Path.parent` [4ef9426f][e53716aa]
    + Fix multi-method candidates lost when 6.e role is applied [6b58cc03]
    + Workaround for cases where `.ACCEPTS` may return non-Raku object [f1f5d5cd]
    + Fix issue with native array.splice [blin] [63830142]
    + Fix issue with `Net::Curl` [blin] [6d04cc39]
    + Make `DateTime.new(Allomorph:D)` work [60603bac]
    + Restore `given` / `when` optimization for `Numeric` cases [986b1df4]
    + Fix/test `Pod::To::Text` rendering of `=defn` elements (#4803) [ca2d1d6c]
    + Remove erroneous early exit from install-dist.raku [edb8a200]
    + Fix resources of the parent repo not found when using Staging [07d580bc]

+ Internal:
    + Optimize more cases of p6decontrv ops (#4793) [2ed88523]
    + Use new native unsigned integer NQP ops where applicable [ceaa38fc]
      [4d61a582][28a734d1][548c2550][167c2394][72b9e1c2][e000840d][88386a09]
      [3e89b30a][96cbc2be][f807186e][de9eeeb2][a71ec345][7c5595e2][a965cdcb]
      [771655b0][5c8a2cf7]
    + Generate the SignedBlob/UnsignedBlob roles [65507b89][7870b446][4677dcb7]
      [fb25bd4e]
    + Use --/++$i instead of $i = nqp::add/sub_i($i,1) for readability, as
      this is no longer needed for performance [5caf7aaf][648d02a1][0fac2da8]
      [db277ae2][11494f98][e06e32ef][2dfc69e2][3b64a627][81099326][a6019d51]
      [2bf84660][c92b44ec][af7c1c32][8077ebd3][6513988b][b79e9ba5][802a4737]
      [8529cc97][a236d438][08dcab8d][c1345c57][c7231cd7][bd722aba][473e903a]
      [f8e69321]
    + Streamline the Blob/Buf generated code a bit [6a21196c][6230645a]
    + Generate the sorting logic for native arrays [64c7dfa1]
    + Make Complex multiplication factor constant [7bc572e7]
    + Streamline Complex -> Real coercion [e3b836a5]
    + Simplify creating a Complex object [967a130f]
    + Enable num->str coercion in native.repeated/unique [979cc607]
    + Remove unneeded/confusing can('prec') checks [232a55b9]
    + Remove some unnecessary `try`s (#4773) [0949d67c]
    + Stop telling users to avoid mimalloc [200579f7]
    + CURS simplifications (use TWEAK over BUILD, remove .name) [3f10f7da]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Merge pull request #4781 from rakudo/release-2022.02 [0b11a143]
    + Bump NQP to get NQP's try fixes [83b2417a]
    + Optimize simple ^42 loops with uint rather than int [ce07254a]
    + Revert "Optimize simple ^42 loops with uint rather than int" [b5f49ace]
    + Fix typo [a2cf0ea5]
    + Merge pull request #4769 from vrurg/problem-solving-311 [b67d38c4]
    + Merge pull request #4770 from vrurg/problem-solving-312 [fafcca31]
    + Merge pull request #4792 from
      MasterDuke17/decrement_count_of_calls_in_a_block_if_any_are_optimized_away
      [fbe73152]
    + Merge pull request #4795 from patrickbkr/fix-io-path-parent [2de6d63d]
    + Bump NQP to get nqp::coerce_ns op, bartolin++ [ad85660c]
    + Bump NQP to get libuv bump [451ad0ea]
    + Bump NQP to get mimalloc 2.0.5 [0dead3c6]
    + Bump NQP to get dependency fixes [d53b3ee8]
    + Merge pull request #4802 from vrurg/fix-multi-method-regression
      [68a43f9d]
    + Merge pull request #4800 from patrickbkr/fix-parent-to-be-stupid
      [8fb0a66d]
    + Bumped NQP to get latest MoarVM fixes [1d733cbf]
    + Bump NQP to get more JITted ops on MoarVM [1cd72f1b]
    + Bump NQP to fix dependency issues on rebuild [1823cdad]
    + Bump NQP to get latest MoarVM unsigned int fixes [5d1056a0]
    + Bump NQP to get MoarVM multi-level inlining fix [be86adba]
    + Bump NQP to get some MoarVM fixes [66a67dee]
    + Bump NQP to get MoarVM unsigned int spesh fixes [54f98fd7]
    + Bump NQP to get returned unsigned int fix [0831a3b5]
    + Merge pull request #4810 from vrurg/workaround-non-hll-ACCEPTS-return
      [26e77d98]
    + Bump NQP for more unsigned fixes [430d3dd4]
    + Note mimalloc issue in windows config [f1eccb39]
    + fix typo [3bde138c]
    + Bump NQP to get spesh fixes on MoarVM [90724381]
    + Merge pull request #4786 from codesections-forks/x-trait [0e9b2b7c]
    + Merge pull request #4787 from codesections-forks/trait-checks [6e6ef03c]
    + Fix indentation to match actual code structure [a14b92e2]
    + Merge pull request #4814 from
      MasterDuke17/restore_optimization_for_given_with_Numeric_whens [cd02552c]
    + Correct usage instructions of precompiled release archives [29fc6507]
    + Merge pull request #4817 from patrickbkr/correct-bin-rel-instructions
      [599e33ef]
    + Same as edb8a200fd for the old script [6e383c20]
    + Bump NQP for a NativeCall+mimalloc fix [8d284d8c]
    + Remove obvious debugging leftover [46ec1ce7]