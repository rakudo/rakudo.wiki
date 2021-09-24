# Merge Blockers
As of Sep-24 the following items are considered blockers to merging the new-disp branch to main.

* ~Programs involving continuations (`gather`/`take`, `await`) cannot be profiled~
* Need another blin run to check current status

Blin results from Fri 24 Sep 17:31:14:

- [ ] Spit (Parameterizer callback must be a code handle)
- [ ] Slang::SQL (No such method 'ACCEPTS' for invocant of type 'VMNull')
- [ ] Services::PortMapping (Oversize callstack)
- [ ] CSS::Properties CSS::Module CSS::TagSet (This type cannot unbox to a native string: P6opaque, Scalar)
- [ ] hide-methods

# Release blockers

These issues should not block the merge, but need to be addressed before the next release

* ~JIT of `sp_bindcomplete` blocks JIT of quite a lot of routines~
* 1 spectest failure under `BLOCKING`+`NODELAY`
* `callwith` arg changes might not stick between different kinds of dispatcher; needs investigating and fixing
* There is a problem with some template in the expr jit, you can see errors such as `JIT ERROR: Negative offset for dynamic label 185` if you set `MVM_JIT_DEBUG=1`.
* On windows, running 'make test' with TEST_JOBS > 1 causes sporadic failures in nativecall tests. Different tests fail each time; running the tests one at a time do not fail.
