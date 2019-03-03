Every first Saturday of a month is a Bug Squash Day 🐞🔨 (a.k.a. Community Bug SQUASHathon). This falls approximately between rakudo release dates, so everyone is expected to hang around on [#perl6](https://webchat.freenode.net/?channels=#perl6) channel and have fun. Each month a repository is chosen, and the goal is to resolve as many bugs as possible in that repository.

## Prizes
* Every squashathon contributor gets free virtual pizza!
* One person that makes most/best contributions (e.g. Pull Requests) for the Squashathon will receive a plush camelia. A real, physical one!

![plush camelia](https://user-images.githubusercontent.com/5507503/46286803-2f539b80-c589-11e8-8d21-c04336a62cb4.png)
<br>([album](https://www.flickr.com/photos/wendyga/sets/72157673975955358))

## Dates
|   Date     | Repository  |  How to contribute | Before | Result |
|:----------:|:-----------:|:------------------:|:------:|--------|
| ~2019-02-09~ | Ecosystem<br>[unbitrot](https://en.wikipedia.org/wiki/Software_rot) | [GUIDE](https://perl6.github.io/ecosystem-unbitrot/) | 245 issues | WINNER:<br>[@jonathanstowe](http://github.com/jonathanstowe)<br>[contributors: 37<br>issues reviewed:<br>over 138](https://gist.github.com/97e48cd53ee6983a046a2769b9f5f5c2) |
| ~2019-03-02~ | Adapting the documentation to the 6.d release: **[Checklist for 6.d release of the documentation](https://github.com/perl6/doc/issues/2632)** | [CONTRIBUTING.md](https://github.com/perl6/doc/blob/master/CONTRIBUTING.md) | | WINNER:<br>[@Altai-man](https://github.com/Altai-man)<br>[contributors: 11](https://github.com/JJ/p6-app-squashathons/blob/master/resources/data/squashathon-Mar-2019.csv)<br>[log](https://gist.github.com/fd42ad595be016297ef2987c62cb8283) |
| 🍕🍕🍕🍕🍕<br>**2019-04-06**<br>🍕🍕🍕🍕🍕 | **[Perl 6 Community and Most Wanted modules](https://github.com/perl6/perl6-most-wanted/blob/master/most-wanted/modules.md)** | TBA | | |
| 2019-05-04 | **[rakudo](https://github.com/rakudo/rakudo/)<br>([tickets](https://fail.rakudo.party/))**<br>Also tracked:<br>[NQP](https://github.com/perl6/nqp)<br>[MoarVM](https://github.com/MoarVM/MoarVM)<br>[roast](https://github.com/perl6/roast) | [**Rakudo<br>SQUASHathon<br>Guide**](https://github.com/rakudo/rakudo/wiki/Rakudo-SQUASHathon-Guide)<br>[CONTRIBUTING.md](https://github.com/rakudo/rakudo/blob/nom/CONTRIBUTING.md) | TBD  | |
| 2019-06-01 | **testneeded**<br>(<br>[tickets GH](https://github.com/rakudo/rakudo/issues?q=is%3Aopen+is%3Aissue+label%3Atestneeded))<br>[perl6/roast](https://github.com/perl6/roast)<br>[rakudo/rakudo](https://github.com/rakudo/rakudo) | [**How to contribute**](https://github.com/rakudo/rakudo/wiki/TestNeeded-SQUASHathon-page), [CONTRIBUTING.md](https://github.com/perl6/roast/blob/master/CONTRIBUTING.md)<br>[CONTRIBUTING.md](https://github.com/rakudo/rakudo/blob/master/CONTRIBUTING.md) | TBA<br>`testneeded` | |
| 2019-07-06| Modules that<br>need help | [GUIDE](https://github.com/perl6/ecosystem/wiki/SQUASHathon) |   |

*ᵃ – (optimistic) the number of commits can be over-estimated due to branch synchronizations*<br>
*ᵇ – (pessimistic) only shows the number of people who interacted with one of the tracked repos on GitHub; interactions with [RT](https://rt.perl.org/) are not included*<br>
*ᶜ – (optimistic) may include unrelated progress*<br>
*ᵈ – (pessimistic) does not include progress right before or right after the squashathon*<br>
*ᵉ – (optimistic) includes progress done by others (before the squashathon) that was merely documented*<br>

**Old squashathons are [moved to this other page](https://github.com/rakudo/rakudo/wiki/Monthly-Bug-Squash-day-(archived-events)).**

## Recommendations
During the day keep an eye on [#perl6](https://webchat.freenode.net/?channels=#perl6) channel and try to **help others**. Some people will likely be contributing to the chosen repo for the first time, so be ready to guide them. While doing that, see if CONTRIBUTING docs can be improved to make the process easier.

When contributing yourself, try to **focus on resolving bugs**. Comments and other progress on RFCs and feature requests is welcome too, but the primary goal of the event is to reduce the amount of [technical debt](https://en.wikipedia.org/wiki/Technical_debt), not increase it. Therefore, refrain from implementing completely new things. Mostly this does not apply to perl6/roast or perl6/doc repos (more tests and more documentation is exactly what we want).

If you don't have push access to the repo, **ask for a commit bit** on [#perl6](https://webchat.freenode.net/?channels=#perl6) channel. However, contributing to [rakudo](https://github.com/rakudo/rakudo/) requires signing a CLA, so use Pull Requests instead during the months when Rakudo is being SQUASHathoned.

When you start working on some github issue, please **self-assign yourself** to make sure that no work is wasted.

During the day things may be going fast, don't let that make you rush. **When in doubt, ask others to review**. Usually this means that you can just leave a comment with whatever you have on your mind and move on to the next ticket.

If you spot any issues, feel free to **file new bug reports**. We will count the number of resolved issues separately from the total number of open tickets, so it's OK if it happens that we end up with more open tickets by the end of the day.

When you come across an old ticket that is unclear or unnecessarily overloaded, **be bold**. If you don't understand what is requested, write a comment asking what exactly should be done to resolve the issue. Ping or assign people who may know more about it. If possible, come up with a crude solution and ask what further improvements should be done to close the ticket.

If the ticket is asking for more than one thing, **replace with new smaller tickets** and close it. If you see a lot of out-of-place discussion, try to understand the main point and create a new highly-specific ticket to replace it.

## Notes
In October, [Hacktoberfest](https://hacktoberfest.digitalocean.com/) and SQUASHathon happen at the same time, so people participating in SQUASHathon are also hacktoberfesting.