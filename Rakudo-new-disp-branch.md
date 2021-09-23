# Blockers
As of Sep-23 the following items are considered blockers to merging the new-disp branch to main.

* ~Programs involving continuations (`gather`/`take`, `await`) cannot be profiled~
* There is a problem with some template in the expr jit, you can see errors such as `JIT ERROR: Negative offset for dynamic label 185` if you set `MVM_JIT_DEBUG=1`.

# Other issues

These issues should not block the merge, but need to be addressed before the next release

* ~JIT of `sp_bindcomplete` blocks JIT of quite a lot of routines~
* 1 spectest failure under `BLOCKING`+`NODELAY`
* `callwith` arg changes might not stick between different kinds of dispatcher; needs investigating and fixing
* On windows, running 'make test' with TEST_JOBS > 1 causes sporadic failures in nativecall tests. Different tests fail each time; running the tests one at a time do not fail.
