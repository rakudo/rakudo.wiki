New in 2018.12:
  + Fixes:
    + Fixed infiniloops with some set operators [99d94db4][9f5cc8d1]
    + Fixed regression in handling of `"1"..9` [d92b155c]
    + Fixed use of `Proxy` in a class attribute using the `Attribute`.`get_value`/`set_value` interface [a5411e45]
    + Use `min`/`max` semantics on `minpairs`/`maxpairs` (ignore undefined values) [7bf7a2c6]
    + Fixed error on `@a > 2` if `@a` is a native array
    + Fixed error reporting on initializing shaped array with improperly shaped data [fd216fec]
    + Negative indexes on native arrays are now checked properly [dd2af90c]
    + Fixed use of uninitialized value in IO::Notification [83d0056b]
    + Allowed an enum to have private methods mixed in [3c2cfb22]
    + Fixed resource content lookup for Distribution::Path [370310b3]
    + Use absolute path when spawning $*EXECUTABLE [e2e5cc53]
    + Many improvements to the JS backend [1865db0d][fdd249a3][194c84b9]
        [1dd59f10][52c2af5d][8b13655c][2869a48b][cf5432ae][758caa89]
        [e0b943d0][a759f9d7]
    + Various improvements to produced messages [869b9e58][abfb9a40]
        [79824db5][55d08c8f][24c8e172]
  + Additions:
    + Added `Endian` enum with values `NativeEndian`, `LittleEndian` and `BigEndian` for new `blob8`/`buf8` methods
      and implemented `blob8.read-int8/16/32/64/128` `blob8.read-uint8/16/32/64/128` `blob8.read-num32/64`
      `buf8.write-int8/16/32/64/128` `buf8.write-uint8/16/32/64/128` `buf8.write-num32/64`
      [46d4c9fe][011c6f11][f66861dc][f0279313][b781f8cc][543219c9][77182713][06156a7c]
    + Added `Kernel.endian`: this returns the `Endian` enum for the current kernel architecture [2a761ca7][af43b159]
    + .native-descriptor for async sockets [a4db9139][2fd90b1e]
    + Initial implementation of Blob.readint / Buf.writeint [4f14d713]
        [fecfb22d][5cc0e02d][79dd1c8e][ceaf7218][631940c7][38afa2d6][e7b61aff]
    + Added .Real method to native arrays [dd3f91a2]
    + Implemented "last" and "LAST" in `whenever` blocks [890d628a]
  + Build system:
    + Ignore shared library versions on OpenBSD [5603128e]
  + Efficiency:
    + Avoid a throw-away cursor per `<$rx>` interpolation [62243cd9]
    + Re-use a "fail cursor" in simple regex matches [01c56b48]
    + Other minor optimizations [93ea7ed1][a0cb89a7][adb85609][6c2f3c83]
  + Internal:
    + Introduced a more generally usable `X::ArrayShapeMismatch` error [dd030145]
    + Internal micro-optimizations [38bc682b][f18432ea]







<br><br><br><br><br><br>
  + IGNORE&DELETE:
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
    + Merge pull request #2527 from mornfall/fix-io-notification [9fe7d643]
    + Merge pull request #2495 from Skarsnik/patch-1 [1d597fa5]
    + [NQP Bump] Brings 3 commits [9211b464]
    + Mention 6.d-errata in the release guide [a87c27e4]
    + Add 2019 checkpoint to release-dates.p6 [19238b87]
    + Populate release dates for 2019 [0f3c370a]
    + Add negative offset checks to read-int/write-int [5f3a955a]
    + Revert "Add negative offset checks to read-int/write-int" [c00aef29]
    + Avoid repeated PseudoStash creation in regexes [e747b19a]
    + Revert "Avoid repeated PseudoStash creation in regexes" [bca05ae5]
    + [NQP Bump] 2fb17c58b Revert Implement VOID co […] [203487f3]
    + Fix typo in the release guide [41d2da09]
    + Also run write-int tests from now on [7f3f77d4]
    + Change offsets back to int [848932df]
    + [NQP Bump] 6e229d8d2 [MoarVM Bump] 987269ea9 G […] [eb31db95]
    + Run read-num/write-num tests also [e96b7ffe]