# Merge Blockers
As of Sep-29 the following items are considered blockers to merging the new-disp branch to main.

_N/A_

# Release blockers

These issues should not block the merge, but need to be addressed before the next release
- [ ] 1 spectest failure under `BLOCKING`+`NODELAY`
- [ ] `callwith` arg changes might not stick between different kinds of dispatcher; needs investigating and fixing

# Windows

Coke is experiencing these errors, but jnthn is not, despite having very similar OS/Compiler versions

- [ ] `nmake install` currently failing on windows (build completes, but the install step using rakudo itself fails). - @coke investigating; not a blocker since this was working until very recently and we should be able to find the commit and address it. (works with MVM_JIT_DISABLE=1)
- [ ] On windows, running 'make test' with TEST_JOBS > 1 causes sporadic failures in nativecall tests. Different tests fail each time; running the tests one at a time do not fail.


