New in 2026.03:

+ Improvements:
    + Update to libtommath 1.3.0 [28d9a006]
    + Update to mimalloc v2.2.7 [7ab77078]
    + Provide better error when trying to decode too large blobs [06f16f6d]
    + Deprecate "-" as an STDIN/STDOUT indicator in 6.d [3e6406f5][d9f66ef1]
    + Deprecate Perl.new [baed6071]
    + Optimizations [ae4c136d][5c93e18b][babc6ca4][699cbac2][ac2c4cb4]

+ Fixes:
    + In methods of `Cool` that call methods of `Str`, coerce `Cool` parameters to the correct types [fffdb91f]

+ Additions:
    + Add CallFrame.language-revision [11e48594]
    + Add Rakudo::Internals.client-callframe method [17b9dc45]
    + Add Rakudo::Internals.client-language-revision [472105cd]
    + Add single named arg candidate to subtest [cfd44496]

+ RakuAST:
    [6d2fa67e][ddd5a97c][50276894][1cd333d8][d76960ba][2efcd855][400c61b9]
    [d13b7ab6][7a61872f][5697a5ac][759f8ba8][4e007063][fbe5a50b][8b0d6d23]
    [bc6c03c7][7bb73918][c318ac31][74da84b0][107ed65b][2c9345e8][fe2e46e3]

+ Internal:
    + Make all core constants "my" scoped [7fc93d52]
    + Update IO::Path.slurp [a77416b8][a97c7a33][af30c7be]

+ IGNORE&DELETE:
    [163acc85][0fac56e2][eef0e946][5cf4368e][640239dc][14eabf1e]
