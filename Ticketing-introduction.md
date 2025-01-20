# How to report a bug

When reporting a bug, please include code that demonstrates the issue,
the output you received, and the output you expected. Always include
the version of the raku executable you were using (output of raku --version)
and the OS you're on.

If it's a build failure, be sure to include the git version or tarball version
you were trying to build.

# Community Feedback

You can always join us on #raku on freenode to discuss the issue before
submitting it.

# Ticketing Systems

## Issues with the Rakudo Compiler

If you encounter a bug in the Rakudo Raku compiler (the 'raku' executable),
please use github issue tracker: https://github.com/rakudo/rakudo/issues .
In the past the RT system was used, tickets from that era can be found at:
https://github.com/Raku/old-issue-tracker .

## Issues with the Rakudo Star Distribution

If the issue is with the compiler, make an issue, as above. If the issue is with
one of the bundled modules or zef, please report a ticket with the
ticketing system for that module; See modules.raku.org for links to
projects' sites.

## Issues with the Language

Raku is a specification, not just whatever the Rakudo compiler does. 
If you have an issue with the specification of the language, or a
suggestion or RFC for us to consider a change to, please file an issue
https://github.com/raku/problem-solving , possibly described by the test
suite, at https://github.com/Raku/roast.

## Issues with NQP

Rakudo Raku's is implemented on NQP; a subset of Raku that
targets multiple backends. If you can find an issue with the nqp
executable, please open a ticket with this project at https://github.com/Raku/nqp

## Issues with MoarVM

MoarVM is one of the VMs that is targeted by NQP, and is currently the
recommended and most fully featured backend.

To report issues with the underlying VM, MoarVM, please use
[MoarVM github issues](https://github.com/MoarVM/MoarVM/issues)

It's unlikely that an end user will report issues at this level.

## Other Repos

Note that there is also https://github.com/Raku/old-design-docs/issues - these are
tied to the historical documents, the synopses, but due to historical naming, some
tickets intended for roast are in this queue instead. Please don't open new
tickets here, use roast.