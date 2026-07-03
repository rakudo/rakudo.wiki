New in 2026.07:

+ Improvements:

+ Fixes:
    * Make Blob stringification agree across every route [f442ca3e][0bcb3313][a202ca62]

+ Additions:

+ RakuAST:
    + Let a role shadow a setting type of the same name [2dcce2d9][51435e9c][f5ab9b09]
    + Allow a pseudo-package nested in a declared name [a142cee8][2bd75104]
    + Defer an unresolved qualified-method-call qualifier to runtime [b1cbbda2][d13257d2]
    + Vivify an is-typed container before a BEGIN-time STORE [0f5c806d][abc006c7][3b82dbb0]
    + Support anon subset declarations [efd004cb][95386937][21977c00]
    + Remove the grammar sanity check [2dba534b]
    + Compile a package-qualified compile-time variable [33578438]
    + Treat :$foo in a use/import/no argument as an import selector [a565a026]
    + Add the leading package of a qualified lookup to the SC [024861d9]
    + Give a non-constant lexical its BEGIN value in a constant [4f041a4c]
    + Accept the macron negative sign in a superscript power exponent [24b322c9]
    + Hyper the postfixes the legacy frontend hypers [334f31c3]
    + Take the value of a standalone smiley-keyed colonpair [eb9725dd]
    + Resolve forward references in a role body before composing it [80ace78d]
    + Allow adverbs on match-capture variables [f7635853]
    + Resolve an indirect name with a non-literal expression at runtime [04cfda9e]
    + Decontainerize a sunk block call result [5c15283e]
    + Fix the value of an INIT statement prefix  [055e3e09][bba915cb][b1c71743]
    + Declare sub-signature and list-declaration type captures block-local [cac89efb][37d708d7][f2d57914]

+ Internal:

+ IGNORE&DELETE:
    [773371d9][e4084e61]
