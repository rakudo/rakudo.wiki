New in 2026.04:

+ Improvements:
    + Make method not found suggestions a bit smarter [3b1201c3]
    + Don't search for .pm files starting in 6.e [03f90b6c]
    + Overhaul QuantHash infrastructure [5bceb7ca]
+ Fixes:
    + Fix SETTING:: prefix having literal single quotes on Windows, resolving several issues with the optimizer on Windows [1e935287][d8aeb7ee]
    + Properly support coercive types on parameterized Set(Hash) [ab6efcab]
    + Gate nested-name collision fix on 6.e; emulate legacy on 6.d but add deprecation warnings [3e02de0d][febd90e0][dfaf7c8b][b7f77781][6e6cd5e6][4b065164][4ee541b5][2d92f016]
    + bytecode validation error fix [8051244f]
    + utf8-c8 fix [9dcbc23c]

+ Additions:

+ RakuAST:
    [b776b44b][9a8b94df]

+ Internal:

+ IGNORE&DELETE:
    [7f2cd084][08bd698d]
