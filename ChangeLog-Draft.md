**⚠ Feel free to edit this page.**

**⚠ TODO: reword**

New in 2018.12:
  + Fixes:
    + Some set operators would infiniloop when given QuantHash type objects [99d94db4][9f5cc8d1]
    + Fix regression in handling of `"1"..9` [d92b155c]
    + Fix use of `Proxy` in a class attribute using the `Attribute`.`get_value`/`set_value` interface [a5411e45]
    + Use `min`/`max` semantics on `minpairs`/`maxpairs` (ignore undefined values) [7bf7a2c6]
    + Fix error on `@a > 2` if `@a` is a native array
    + Fix error reporting on initializing shaped array with improperly shaped data [fd216fec]
    + Properly check for negative indexes on native arrays [dd2af90c]
    + Fix use of uninitialized value in IO::Notification [83d0056b]
    + Allow an enum to have private methods mixed in [3c2cfb22]
    + Many improvements to the JS backend [1865db0d][fdd249a3][194c84b9]
        [1dd59f10][52c2af5d][8b13655c][2869a48b][cf5432ae][758caa89]
        [e0b943d0][a759f9d7]
    + Various improvements to produced messages [869b9e58][abfb9a40]
  + Additions:
    + Added `Endian` enum with values `NativeEndian`, `LittleEndian` and `BigEndian` for new `blob8`/`buf8` methods
      and implemented `blob8.read-int8/16/32/64/128` `blob8.read-uint8/16/32/64/128` `blob8.read-num32/64`
      `buf8.write-int8/16/32/64/128` `buf8.write-uint8/16/32/64/128` `buf8.write-num32/64`
      [46d4c9fe][011c6f11][f66861dc][f0279313][b781f8cc][543219c9][77182713][06156a7c]
    + Added `Kernel.endian`: this returns the `Endian` enum for the current kernel architecture [2a761ca7][af43b159]
    + .native-descriptor for async sockets [a4db9139][2fd90b1e]
    + Initial implementation of Blob.readint / Buf.writeint [4f14d713][fecfb22d]
    + Added .Real method to native arrays [dd3f91a2]
    + Added buf8.write-uint128 [5cc0e02d]
    + Support "last" And "LAST" In Whenever Blocks [890d628a]
  + Build system:
    + Ignore shared library versions on OpenBSD. [5603128e]
  + Efficiency:
    + Avoid repeated PseudoStash creation in regexes [e747b19a]
    + Avoid a throw-away cursor per <$rx> interpolation [62243cd9]
    + Re-use a "fail cursor" in simple regex matches [01c56b48]
    + Other minor optimizations [93ea7ed1][a0cb89a7][adb85609][6c2f3c83]
  + Internal:
    + Introduced a more generally usable `X::ArrayShapeMismatch` error [dd030145]
    + Internal micro-optimizations [38bc682b][f18432ea]







<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Deliberately not logged [9fe7d643][1d597fa5][46d4c9fe][7e9594a9]
    + Merge branch 'master' into release-2018.11 [2dbef993]
    + update my name [adda0683]
    + Merge pull request #2522 from momozor/patch-1 [07d95bf9]
    + Merge pull request #2530 from mornfall/fix-openbsd-libs [31317001]
    + Add Kaiepi to CREDITS [e3ab2f9e]
    + Merge pull request #2536 from Kaiepi/patch-1 [a63c2ba8]
    + Merge pull request #2475 from Kaiepi/async-introspection [212193cb]
    + Remove read-uint128 hack now that we have Kernel.Endian [543219c9]
    + Bump NQP to get nine++'s read-int fixes [fd7f8b6d]
    + Bump NQP for nine++ write-int fixes [af96fbb4]
    + Minor cleanup bringing decl and bind together [91fd7cf8]