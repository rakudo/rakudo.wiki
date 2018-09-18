# Working in Rakudo NQP Land

The code in Rakudo "src/Perl6/*.nqp" is in a strange state. It is written in NQP, but some of its
objects are still malleable (that is, subject to change) and some are immutable when
one would like to modify them.

Some of the questions below mention **unpacking** which means being able to access all the object's attributes, change, add, or delete them, and create a new object to take its place.
 
Some questions to be answered:

+ When using **nqp::istype($object, Type)**, what **Type**s are available for querying?

+ Is there any way to unpack an **NQPMu** object?

+ What type $object results from **$object.compile_time_value**? Can it be unpacked?

