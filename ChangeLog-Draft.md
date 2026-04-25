New in 2026.04:

+ Improvements:
    + Make method not found suggestions a bit smarter [[3b1201c3](https://github.com/rakudo/rakudo/commit/3b1201c3666b3f96c52ed35277c892e5d3493e15)]
    + Don't search for .pm files starting in 6.e [[03f90b6c](https://github.com/rakudo/rakudo/commit/03f90b6cd00dd76f1223ebf2ccbe04a04359b818)]

+ Fixes:
    + Fix SETTING:: prefix having literal single quotes on Windows, resolving several issues with the optimizer on Windows [[1e935287](https://github.com/rakudo/rakudo/commit/1e9352870c2290202c788083444a11062856a2a3)][[d8aeb7ee](https://github.com/rakudo/rakudo/commit/d8aeb7eeb8a342e10d19c1faf4025713d6d8ac2e)]
    + Properly support coercive types on parameterized Set(Hash) [[ab6efcab](https://github.com/rakudo/rakudo/commit/ab6efcab1a90d74c15af46cc1bde890e3c9e9943)]
  + Gate nested-name collision fix on 6.e; emulate legacy on 6.d [[3e02de0d](https://github.com/rakudo/rakudo/commit/3e02de0d7b2f45546c8ff17e1193f950da78d57f)][[febd90e0](https://github.com/rakudo/rakudo/commit/febd90e0426dc8910271a8dd4620df907904e1ab)][[dfaf7c8b](https://github.com/rakudo/rakudo/commit/dfaf7c8bb4d4b991f814e3b97cd5e900a8068198)][[b7f77781](https://github.com/rakudo/rakudo/commit/b7f77781bea4fb7dc49825d26d589703ab2ee8ae)][[6e6cd5e6](https://github.com/rakudo/rakudo/commit/6e6cd5e6395328047c51dc3ca03368f04c1f968e)]

+ Additions:

+ RakuAST:
    [[b776b44b](https://github.com/rakudo/rakudo/commit/b776b44ba794e25552a3ca3b5ddf1d805ea6ab03)]

+ Internal:

+ IGNORE&DELETE:
    [[7f2cd084](https://github.com/rakudo/rakudo/commit/7f2cd08413e3d2afa7d6420de41fc8e9fbdfefd1)][[08bd698d](https://github.com/rakudo/rakudo/commit/08bd698d471efd400f8277b5a97e711fc844042f)]
