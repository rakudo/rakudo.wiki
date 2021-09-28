# Merge Blockers
As of Sep-24 the following items are considered blockers to merging the new-disp branch to main.

- [X] Programs involving continuations (`gather`/`take`, `await`) cannot be profiled

Blin results from Fri 24 Sep 17:31:14:

- [X] Spit (Parameterizer callback must be a code handle) ([pull request sent](https://github.com/spitsh/spitsh/pull/11))
- [X] Slang::SQL (No such method 'ACCEPTS' for invocant of type 'VMNull') (fixed in rakudo [8e7e2e3](https://github.com/rakudo/rakudo/commit/8e7e2e3))
- [X] Services::PortMapping (Oversize callstack) (fixed in MoarVM [09d4d26](https://github.com/MoarVM/MoarVM/commit/09d4d26))
- [X] CSS::Properties CSS::Module CSS::TagSet (This type cannot unbox to a native string: P6opaque, Scalar) (fixed in rakudo [9a6c46c](https://github.com/rakudo/rakudo/commit/9a6c46c))
- [X] hide-methods
- [X] [HTML::Canvas](https://raku.land/cpan:WARRINGD/HTML::Canvas) (`Type check failed in assignment to @*SEEN[0]; expected Mu but got Int (1)`) (fixed in rakudo [9053738d5](https://github.com/rakudo/rakudo/commits/9053738d5))

# Release blockers

These issues should not block the merge, but need to be addressed before the next release
- [ ] `nmake install` currently failing on windows (build completes, but the install step using rakudo itself fails). - @coke investigating; not a blocker since this was working until very recently and we should be able to find the commit and address it. (works with MVM_JIT_DISABLE=1)
- [X] JIT of `sp_bindcomplete` blocks JIT of quite a lot of routines
- [X] There is a problem with some template in the expr jit, you can see errors such as `JIT ERROR: Negative offset for dynamic label 185` if you set `MVM_JIT_DEBUG=1`.
- [ ] 1 spectest failure under `BLOCKING`+`NODELAY`
- [ ] `callwith` arg changes might not stick between different kinds of dispatcher; needs investigating and fixing
- [ ] On windows, running 'make test' with TEST_JOBS > 1 causes sporadic failures in nativecall tests. Different tests fail each time; running the tests one at a time do not fail.
