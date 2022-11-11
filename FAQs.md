# Tail Call Optimization

Rakudo does not currently have implicit TCO.

Adding a mechanism for explicit tail calling would be fine, but this needs runtime support, and is potentially more complex due to Routines having non-inlined blocks. Because of this, there might be many VM-level stack frames that need to be removed.

But tail call optimization is very tricky because features like CALLER and dynamic variables are impacted; the late-bound nature of those mean they can be used at quite a distance

So if rakudo gets tailcalls, they'll need to be explicit, and someone needs to do the implementation work.

<!--
(Thanks to @jnthn)
17:17 < jnthn> Oh, the interaction with LEAVE blocks is also fun :)
17:19 < jnthn> sub foo($n) { LEAVE say $n; $n ?? 1 !! $n * &foo.tailcall($n - 1) } ; foo(5); # what to do with this?
17:19 < evalable6> jnthn, rakudo-moar 64f552f32: OUTPUT: «5␤»
17:19 < jnthn> hah, go the conditional backwards :D
-->
