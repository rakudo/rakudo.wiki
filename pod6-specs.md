# @tbrowder’s interpretation of portions of S26

I am currently working on the specifications and implementations for
handling Perl 6 POD abbreviated blocks and their use of the number sign
(\#) as an alias for the %config key ‘:numbered’.

In order to do so correctly according to S26, I have concluded the following:

+ there are four general types of pod blocks:

  1. delimited blocks
   
  2. paragraph blocks

  3. abbreviated blocks

  4. declarator blocks

+ blocks of pod text separated by blank lines from paragraph or
  abbreviated blocks are implicitly handled as paragraph blocks

+ 