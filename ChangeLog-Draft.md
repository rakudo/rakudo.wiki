New in 2026.08:

+ Improvements:
    + Switch from Ryu to Żmij for our double-to-ascii implementation [c78d52e3]
    + Update to mimalloc 3.4.4 [4aa6cf19]
    + Make explicitly-manage return the managed string [e4f01cf0]
    + Refactor error X::Syntax::InfixInTermPosition [00365395]
    + Call min/max key functions once per value [9972c216][7bfe15dd][64ad23d7][eb26a8e0][0dc57ff1]
    + Increase MVM nursery size, MasterDuke++ [8eee8239]
    + Carry a declared native return without settled arguments [b24247b0]

+ Fixes:
    + Remove bin wrapper scripts on uninstall [e76d78c1]
    + Make .split and .trans honor capture markers [78e581c4]
    + Make coercions check subset refinements on every value [761b728c]
    + Defer array parameterization for generic types [82d85db0]
    + Carry native return types on compile-time resolved calls [9cf4f2d2][b058762f][f8bacc31]
    + Give a literal the native representation of its context [2ac55a30][59a19b9d][3dfd7724]
    + Bind generic class parameter types via the full binder [6dae7a9f][05c16923][e716a9b2]
    + Fix lookbehind for patterns that cannot be flipped [15f695d7]
    + Dispatch register fix for uints [3485246b]
    + Remove undocumented and deprecated "gethostname" [bf86a324]
    + Make cmp compare collections by their values [a5c48846]
    + Port two missed fixes to the 6.e Grammar [55124f43][26c5e6ca][515fbfe9]

+ Additions:
    + %a/%A (C99 hex float) support [99949226][0860b287][669ad276][63de3464][43358324]

+ RakuAST:
    + Allow for empty =comment/code/data/input/output [96c7630c][35c19d49]
    + Implement =begin/end ignore [60357e53]
    + Install lowered array init after its operands evaluate [4cd6188d]
    + Anchor a qualified our-declaration at its leading package [d9932a12]
    + Carry a dynamic regex's capture closures in its own frame [2fb7031b]
    + Report a public attribute call's own thunks [e9ee34d7]
    + Keep a traited variable reachable by name [7e1fb30a]
    + Run a statement form try in a called thunk [5896ba94]
    + Store an invokable attribute default as a value [b2c8cc2c]
    + Late-bind qualified sub calls through the package chain [ea819c12]
    + Upgrade a shadowed single-part package name to GLOBALish [9492cc5e]
    + Link the code for a signature literal in a WhateverCode [faefc60b]
    + Emit the resolution for a resolved package-search name [4610311e]
    + Access an attribute the open class declares later untyped [fcfc67b5]
    + Keep declarand nodes out of a precompiled $=rakudoc [b1faa200]
    + Don't fatalize the // left side of a dynamic-variable read [6b6777c1]
    + Allow a $!attr parameter in a sub nested in a method [dac2e86e]
    + Resolve &?BLOCK past inlined control-flow branches [d312e86f]
    + Explain the implicit default when an unpassed optional parameter fails to bind [f7bfd24c][36f557ea][d0185e25][00186e6a]
    + Streamline module loading action a bit [d9166ef4]
    + Extend lexical lowering to anonymous variables and BEGIN-compiled routines [58c9e91f][ee30050c][da56524a]
    + Make native scalars usable in BEGIN-time code [40557644]
    + Stop thunking the right side of test assignments [af1017f2]
    + Skip the runtime type check on the implicit method invocant [177d09d2]
    + Decay has (...) and my (...) list declarations into their attribute and variable declarations [2429a7a2][e3630b76][8bfdc2a0]
    + Sink when/default bodies whose succeed payload is unused [e2fda5d9]
    + Reconcile a unit's GLOBALish with same-named packages [4b68024a][a5c49c7a][507ca7c5][340a3ead][9b41a353]
    + Bind a flattened block argument like a call would [dd663416][755875ed][edbdf5f8]

+ Internal:

+ IGNORE&DELETE:
    + [a0962b74][4fb0b00c]
