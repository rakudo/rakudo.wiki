New in 2026.05:

+ Improvements:

+ Fixes:
    + Fix Set(Hash).EXISTS-KEY when parameterized with a coercive type [b8f0e1f9]
    + Fix Hyper for SetHashes parameterized with coercive type [287dfb25]
    + Fix "Missing infix inside R" when using RZ/RX infix form [6baf3735][764a3382]


+ Additions:
    + JITDUMP support [5e09687f]

+ RakuAST:
    + RakuAST: drop dead compile-time-value read in package-lookup parse [9620e240][995fdc58]
    + RakuAST: emit lexical lookup for generic 'is T' attribute container initializer [3fc33fda][836f8fcb]
    + RakuAST: nominalize sigilless variable invocant for .= initializers [2cf777b2][3983159b]
    + RakuAST: store explicit container base type as RakuAST::Type AST [2408d059]
    + RakuAST: emit runtime construction for generic Definedness/Coercion types [c4dcb61c][bdb8ee9e]
    + RakuAST: tighten generic detection in Type::Simple via IMPL::Archetypes.is-generic [f9a1a517]


+ Internal:

+ IGNORE&DELETE:
    [4acea051][eb798378][f6d89e38][a1f6cb4f]
