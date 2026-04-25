New in 2026.04:

+ Improvements:
    + Make method not found suggestions a bit smarter [3b1201c3]
    + Overhaul QuantHash infrastructure [5bceb7ca]
    + Add a worry for using the unimplemented TEMP phaser [3b8b6d61]
    + Make .comb accept Cool values for limit (#6083) [d04cb70e]
    + Check for literal value in signature with .return(-rw) [9dfe3e73]
    + Add some sanity checking on Grammar.parse [92ead2bd]

+ Fixes:
    + Fix SETTING:: prefix having literal single quotes on Windows, resolving several issues with the optimizer on Windows [1e935287][d8aeb7ee]
    + Properly support coercive types on parameterized Set(Hash) [ab6efcab]
    + Gate nested-name collision fix on 6.e; emulate legacy on 6.d but add deprecation warnings [3e02de0d][febd90e0][dfaf7c8b][b7f77781][6e6cd5e6][4b065164][4ee541b5][2d92f016][dc5e9452]
    + bytecode validation error fix [8051244f]
    + utf8-c8 fix [9dcbc23c]
    + Fix .index(@needles) [1d991f95]
    + Use IMPL-MAYBE-CURRY in ApplyInfix.PERFORM-BEGIN - DRY [181cbbc3]
    + Fix silent no-op for `$.foo = ...` on non-rw attributes [00a41881]
    + Make sure exits-ok shows the description if given [b18dd713]

+ Additions:
    + Add support for %*SUB-MAIN-OPTS<dash-as-STDIN> [4cbb9553]
    + Make semantics of div / mod Int only in 6.e [245d0727]
    + Don't search for .pm files starting in 6.e [03f90b6c]

+ RakuAST:
    + Many improvements towards parity with original compiler [b776b44b][9a8b94df][04c98c02][cfe7e433][a21eeb1b][75bb957e][0228f617]

+ Internal:

+ IGNORE&DELETE:
    [7f2cd084][08bd698d][ef3975df]
