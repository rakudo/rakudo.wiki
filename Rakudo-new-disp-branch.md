# Blockers
As of Sep-20 the following items are considered blockers to merging the new-disp branch to main.

# Other issues

These issues should not block the merge, but need to be addressed before the next release

* On windows, running 'make test' with TEST_JOBS > 1 causes sporadic failures in nativecall tests. Different tests fail each time; running the tests one at a time do not fail.