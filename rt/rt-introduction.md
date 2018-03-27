If you have an issue with Rakudo Perl 6, it's important to know which
ticketing system you need to interact with. Rakudo is not a monolithic
project, and the ticketing systems are both tied to individual components
and also have some historic quirks.

The most important note about filing bugs: If you have an issue with
Rakudo Perl 6, please file a ticket; if it turns out to be in the
wrong system, we'll still address it, but we may move the
ticket around before we do. Additionally, we understand it may not be
obvious before
someone looks at the ticket if it's an issue with the compiler or the
language spec. So, it's OK if you file the ticket against the
compiler, and we'll sort it out.

# How to report a bug

When reporting a bug, please include code that demonstrates the issue,
the output you received, and the output you expected. Always include
the version of the perl6 executable you were using (output of perl6 --version)
and the OS you're on.

If it's a build failure, be sure to include the git version or tarball version
you were trying to build.

# Community Feedback

You can always join us on #perl6 on freenode to discuss the issue before
submitting it.

# Ticketing Systems

## Issues with the Rakudo Compiler

If you encounter a bug in the Rakudo Perl 6 compiler (the 'perl6' executable),
please use github issue tracker: https://github.com/rakudo/rakudo/issues

If you don't have a github account or just don't want to use it, you can also **send an email to rakudobug *at* perl.org** (no account is required).

If you want to view existing tickets, you can use the links available
at http://rakudo.org/tickets to provide a pre-selected set of RTs.

When submitting a ticket to RT, please consider prepending this text (including
the []'s to your subject line) depending on the issue you're filing.

* [CONC] - concurrency or asynchrony
* [PERF] - any performance related issue (speed, memory, etc.)
* [JVM] - only happens on the JVM backend
* [UNI] - related to unicode
* [REGEX] - regular expressions or grammars
* [BUILD] - issue building Rakudo
* [NATIVECALL] - nativecall ("is native") support
* [SEGV] - a segfault occurred
* [UNI] - the problem is related to handling of Unicode
* [POD] - the problem is related to handling of Perl 6 POD

## Issues with the Rakudo Star Distribution

If the issue is with the compiler, use RT, as above. If the issue is with
one of the bundled modules or panda, please report a ticket with the
ticketing system for that module; See modules.perl6.org for links to
projects' sites.

## Issues with the Language

Perl 6 is a specification, not just whatever the Rakudo compiler does. 
If you have an issue with the specification of the language, or a
suggestion or RFC for us to consider a change to, please file an issue
with the specification, described by the test suite, at https://github.com/perl6/roast.

## Issues with NQP

Rakudo Perl 6's is implemented on Not Quite Perl; a subset of Perl 6 that
targets multiple backends. If you can find an issue with the nqp
executable, please open a ticket with this project at https://github.com/perl6/nqp

## Issues with MoarVM

MoarVM is one of the VMs that is targeted by NQP, and is currently the
recommended and most fully featured backend.

To report issues with the underlying VM, MoarVM, please use
[MoarVM github issues](https://github.com/MoarVM/MoarVM/issues)

It's unlikely that an end user will report issues at this level.

## Other Repos

Note that there is also https://github.com/perl6/specs/issues - these are
tied to the historical documents, the synopses, but due to the naming, some
tickets intended for roast are in this queue instead. Please don't open new
tickets here, use roast.
