# Merge Blockers
As of Sep-29 the following items are considered blockers to merging the new-disp branch to main.

- [X] Programs involving continuations (`gather`/`take`, `await`) cannot be profiled

Blin results from Wed 29 Sep 13:33:21:

- [ ] BioPerl6, HTTP::Request::FormData, SupplyTimeWindow (`Unexpected multi dispatch step VMNull`)
- [ ] Grammar::Profile::Simple (a potential regression)

# Release blockers

These issues should not block the merge, but need to be addressed before the next release
- [ ] `nmake install` currently failing on windows (build completes, but the install step using rakudo itself fails). - @coke investigating; not a blocker since this was working until very recently and we should be able to find the commit and address it. (works with MVM_JIT_DISABLE=1)
- [X] JIT of `sp_bindcomplete` blocks JIT of quite a lot of routines
- [X] There is a problem with some template in the expr jit, you can see errors such as `JIT ERROR: Negative offset for dynamic label 185` if you set `MVM_JIT_DEBUG=1`.
- [ ] 1 spectest failure under `BLOCKING`+`NODELAY`
- [ ] `callwith` arg changes might not stick between different kinds of dispatcher; needs investigating and fixing
- [ ] On windows, running 'make test' with TEST_JOBS > 1 causes sporadic failures in nativecall tests. Different tests fail each time; running the tests one at a time do not fail.
