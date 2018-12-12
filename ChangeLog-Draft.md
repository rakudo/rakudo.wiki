**⚠ Feel free to edit this page.**

New in 2018.12:

  + SPECIAL NOTES:
    + …
  + Security:
    + …
  + Deprecations:
    + …
  + Fixes:
    + Some set operators would infiniloop when given QuantHash type objects [99d94db4][9f5cc8d1]
    + Fix regression in handling of `"1"..9` [d92b155c]
    + Fix use of `Proxy` in a class attribute using the `Attribute`.`get_value`/`set_value` interface [a5411e45]
    + Use `min`/`max` semantics on `minpairs`/`maxpairs` (ignore undefined values) [7bf7a2c6]
    + Fix error on `@a > 2` if `@a` is a native array
    + Fix error reporting on initializing shaped array with improperly shaped data [fd216fec]
    + Properly check for negative indexes on native arrays [dd2af90c]
    + …
  + Additions:
    + Added `Endian` enum with values `NativeEndian`, `LittleEndian` and `BigEndian` for new `blob8`/`buf8` methods
      and implemented `blob8.read-int8/16/32/64/128` `blob8.read-uint8/16/32/64/128` `blob8.read-num32/64`
      `buf8.write-int8/16/32/64/128` `buf8.write-uint8/16/32/64/128` `buf8.write-num32/64`
      [46d4c9fe][011c6f11][f66861dc][f0279313][b781f8cc][543219c927][77182713][06156a7c]
    + Added `Kernel.endian`: this returns the `Endian` enum for the current kernel architecture [2a761ca7][af43b159]
    + …
  + Removals:
    + …
  + Build system:
    + …
  + Efficiency:
    + …
  + Internal:
    + Introduced a more generally usable `X::ArrayShapeMismatch` error [dd030145]
    + Internal micro-optimizations [38bc682b]
    + …

<br><br><br><br><br><br>
  + IGNORE&DELETE:
    + Deliberately not logged [9fe7d643][1d597fa5][46d4c9fe][7e9594a9]
    + …