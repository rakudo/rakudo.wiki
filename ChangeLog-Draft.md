**⚠ Feel free to edit this page.**

New in 2022.03:

+ Deprecations:

+ Additions:

+ Removals:
    + Remove unneeded/confusing can('prec') checks [232a55b9]

+ Changes:
    + Make error on Date.later(:hour|minute|second) more awesome [7f00f798]
    + Give .chomp the possibility to specify a needle (#4739) [cccc3e8c]
    + uintify native arrays [ceaa38fc][4d61a582][28a734d1][548c2550][167c2394]
      [72b9e1c2]
    + uintify the Uni class [e000840d]
    + uintify the Array::Shaped1 role [88386a09]
    + uintify the Array::Shaped2 role [3e89b30a]
    + uintify the Array::Shaped3 role [96cbc2be]
    + uintify Sequence.EXISTS/AT-POS [f807186e]
    + uintify Array [de9eeeb2][a71ec345]
    + uintify List [7c5595e2]
    + uintify Range [a965cdcb]
    + uintify Capture [771655b0]
    + Generate the SignedBlob/UnsignedBlob roles [65507b89][7870b446][4677dcb7]
      [fb25bd4e]
    + Use --/++$i instead of $i = nqp::add/sub_i($i,1) [5caf7aaf][648d02a1]
      [0fac2da8][db277ae2][11494f98][e06e32ef][2dfc69e2][3b64a627][81099326]
      [a6019d51][2bf84660][c92b44ec][af7c1c32][8077ebd3][6513988b][b79e9ba5]
      [802a4737][8529cc97][a236d438][08dcab8d][c1345c57][c7231cd7][bd722aba]
      [473e903a][f8e69321]
    + Streamline the BLOB generated code a bit [6a21196c]
    + Generate the sorting logic for native arrays [64c7dfa1]
    + Streamline Buf role generation a bit [6230645a]
    + Make typed Array.BIND-POS same as untyped [5c8a2cf7]
    + Make Complex multiplication factor constant [7bc572e7]
    + Streamline Complex -> Real coercion [e3b836a5]
    + Simplify creating a Complex object [967a130f]
    + Enable num->str coercion in native.repeated/unique [979cc607]
    + Expose Label.file/line [028828ac]
    + Improve error msg for traits passed invalid args [eb151d53]
    + Restore given/when optimization for Numeric cases [986b1df4]
    + Allow Dateish *day* parameter to be a Callable / Whatever (#4808)
      [37756433]

+ Fixes:
    + Un =my= X::Comp::Group [74cca333]
    + Turn junctions into value objects [cc3ed94b]
    + Fix a bug with gist over Junction keys [df09bef0]
    + Fix classification and categorization over junctions [c50f51f9]
    + Fix typo'd missing : in .nominal_type signature (#4788) [59dcca66]
    + Decrement # of calls in a block if any are optimized away [4d19c236]
    + Fix [native array .repeated / .unique] issues on JVM backend [b46fed9c]
    + Fix IO::Path::parent [4ef9426f][e53716aa]
    + Fix multi-method candidates lost when 6.e role is applied [6b58cc03]
    + Workaround for cases where ACCEPTS may return non-Raku object [f1f5d5cd]
    + Fix issue with native array.splice [blin] [63830142]
    + Fix issue with Net::Curl [blin] [6d04cc39]
    + Make DateTime.new(Allomorph:D) work [60603bac]
    + Fix/test Pod::To::Text rendering of =defn elements (#4803) [ca2d1d6c]

+ Internal:
    + Optimize more cases of p6decontrv ops (#4793) [2ed88523]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Merge pull request #4781 from rakudo/release-2022.02 [0b11a143]
    + Remove some unnecessary `try`s (#4773) [0949d67c]
    + Bump NQP to get NQP's try fixes [83b2417a]
    + Optimize simple ^42 loops with uint rather than int [ce07254a]
    + Revert "Optimize simple ^42 loops with uint rather than int" [b5f49ace]