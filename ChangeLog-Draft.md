**⚠ Feel free to edit this page.**

New in 2026.01:

+ Improvements:
    + Remove meaningless command-line argument "parsetrace" [cff551c8]
    + Add infix + - / * candidates for mixed int / num (#6040) [1b46f713]
    + Make -MSIL cleaner by excluding any core BBs [c7e41bd8]
    + Test .from-posix versus .from-posix-nanos (#6035) [f95aefad]
    + add profiling opts (from NQP) [6f087b06]

+ Fixes:
    + Fix roast test failure caused by 1b46f7135b7776e779 [fbb967b3]
    + Rename Test's exit-ok to exits-ok (#6061) [24e6ff34]
    + MoarVM alignment fix for GCC 15.1/OpenSuse Leap 16 [fb0142fe]
    + Fix an inverted logic scenerio for $type_env [3babcc69]

+ Additions:

+ RakuAST:
    + fixup handling of =numtable [fcc0e185]
    + allow for =table3 and friends in podification [f3ada07f]

+ Internal:

+ IGNORE&DELETE:
    [8e7caeae][6db1eb23][ce03d170][d43d05d7][c3815a45]

   
