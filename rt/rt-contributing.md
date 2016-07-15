You can help manage our ticket queue with the notes listed here.

Please join us on #perl6 on IRC on freenode and ask for rights to the bug queue if you want to help
but are unable to modify any tickets.

### New vs. Open Tickets

A new ticket implies that no one has looked at it yet. If you can duplicate the error
that was reported, please open the ticket via RT, and leave a comment that you can
verify that the issue exists.

### Create new tickets

Look in [Roast](http://github.com/perl6/roast) for any TODO or SKIP'd tests, e.g.:

    #?rakudo todo
    #?rakudo skip

If there is no RT ticket number listed in the comment for that test, open a new ticket,
referencing this test - or, find an existing RT that covers this behavior. If the test is skipped, including the output of the test that you
get when you run it by hand would be very helpful.

Once you have a ticket ID, update the comment in roast so that it references the ticket. This
can be done via a pull request.
