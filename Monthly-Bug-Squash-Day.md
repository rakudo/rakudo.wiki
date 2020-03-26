Every first Saturday of a month is a Bug Squash Day 🐞🔨 (a.k.a. Community Bug SQUASHathon). This falls approximately between rakudo release dates, so everyone is expected to hang around on [#raku](https://webchat.freenode.net/?channels=#raku) channel and have fun. Each month a repository is chosen, and the goal is to resolve as many bugs as possible in that repository.

## Prizes
* Every squashathon contributor gets free virtual pizza!
* One person that makes most/best contributions (e.g. Pull Requests) for the Squashathon will receive a plush camelia. A real, physical one!

![plush camelia](https://user-images.githubusercontent.com/5507503/46286803-2f539b80-c589-11e8-8d21-c04336a62cb4.png)
<br>([album](https://www.flickr.com/photos/wendyga/sets/72157673975955358))

## Dates
|   Date     | Repository  |  How to contribute | Before | Result |
|:----------:|:-----------:|:------------------:|:------:|--------|
| ~2019-08-03~ |  **[Documentation proofreading](https://github.com/perl6/doc/issues/2924) and [rest of doc issues](https://github.com/perl6/doc/issues)** | [How to<br>participate](https://github.com/perl6/doc/issues/2924)| 283 | 28 pages proofread<br>Winner: [`uzluisf`](https://github.com/uzluisf) |
| ~2019-09-07~ | Documenting **[Red](https://github.com/FCO/Red)**, the Raku 6 ORM. Issues are [documented here](https://github.com/FCO/Red/labels/Documentation) | [How to contribute](https://github.com/FCO/Red/blob/master/CONTRIBUTING.md) | [165 issues](https://github.com/FCO/Red/labels/Documentation) | [Stats](https://gist.github.com/ff2acbb3849bfdd902158ef76eccff00)<br>Winner: [@Xliff](https://github.com/Xliff) |
| ~2019-10-19~ | **testneeded**<br>([tickets](https://github.com/rakudo/rakudo/issues?q=is%3Aissue+is%3Aopen+label%3A%22tests+needed%22))<br>[perl6/roast](https://github.com/perl6/roast)<br>[rakudo/rakudo](https://github.com/rakudo/rakudo) | [**How to contribute**](https://github.com/rakudo/rakudo/wiki/TestNeeded-SQUASHathon-page), [CONTRIBUTING.md](https://github.com/perl6/roast/blob/master/CONTRIBUTING.md)<br>[CONTRIBUTING.md](https://github.com/rakudo/rakudo/blob/master/CONTRIBUTING.md) | 62 tickets | [Stats](https://gist.github.com/f86198c3246873cc24cfb8c9d6fd915a)<br>Winner:<br>[@Altai-man](https://github.com/Altai-man)<br>(with 7 pull requests!)|
| ~2019-11-01~ | No squashathon this month, take care of yourself! | ♥ | | |
| ~2019-12-07~ | [Raku FAQ](https://docs.raku.org/language/faq) | [GUIDE](https://github.com/Raku/doc/issues/3109) | N/A | [Stats](https://gist.github.com/d6b72dbdd238498307fce9e77d01d752)<br>Winner:<br>[@MasterDuke17](https://github.com/MasterDuke17) |
| ~2020-01-01~ | No squashathon this month. Happy New Year! | 🎉 | | |
| ~2020-02-08~ | [old-issue-tracker](https://github.com/Raku/old-issue-tracker) | [README](https://github.com/Raku/old-issue-tracker/blob/master/README.md) | 1272 tickets | [updated tickets](https://gist.github.com/a60322ff73b1faac22ed64b6c0478b68)<br>[log and stats](https://gist.github.com/484c4b653cbd93624058405cdaf78723) |
| 🍕🍕🍕🍕🍕<br>**2020-03-01**<br>🍕🍕🍕🍕🍕 | No squashathon this month. Just go and have fun! | 🥳 | | |
| 🍕🍕🍕🍕🍕<br>**2020-04-01**<br>🍕🍕🍕🍕🍕 | No squashathon this month. Stay home and take care! | ♥ | | |

*ᵃ – (optimistic) the number of commits can be over-estimated due to branch synchronizations*<br>
*ᵇ – (pessimistic) only shows the number of people who interacted with one of the tracked repos on GitHub; interactions with [RT](https://rt.perl.org/) are not included*<br>
*ᶜ – (optimistic) may include unrelated progress*<br>
*ᵈ – (pessimistic) does not include progress right before or right after the squashathon*<br>
*ᵉ – (optimistic) includes progress done by others (before the squashathon) that was merely documented*<br>

**Old squashathons are [moved to this other page](https://github.com/rakudo/rakudo/wiki/Monthly-Bug-Squash-day-(archived-events)).**

## Recommendations
During the day keep an eye on [#raku](https://webchat.freenode.net/?channels=#raku) channel and try to **help others**. Some people will likely be contributing to the chosen repo for the first time, so be ready to guide them. While doing that, see if CONTRIBUTING docs can be improved to make the process easier.

When contributing yourself, try to **focus on resolving bugs**. Comments and other progress on RFCs and feature requests is welcome too, but the primary goal of the event is to reduce the amount of [technical debt](https://en.wikipedia.org/wiki/Technical_debt), not increase it. Therefore, refrain from implementing completely new things. Mostly this does not apply to perl6/roast or perl6/doc repos (more tests and more documentation is exactly what we want).

If you don't have push access to the repo, **ask for a commit bit** on [#raku](https://webchat.freenode.net/?channels=#raku) channel. However, contributing to [rakudo](https://github.com/rakudo/rakudo/) requires signing a CLA, so use Pull Requests instead during the months when Rakudo is being SQUASHathoned.

When you start working on some github issue, please **self-assign yourself** to make sure that no work is wasted.

During the day things may be going fast, don't let that make you rush. **When in doubt, ask others to review**. Usually this means that you can just leave a comment with whatever you have on your mind and move on to the next ticket.

If you spot any issues, feel free to **file new bug reports**. We will count the number of resolved issues separately from the total number of open tickets, so it's OK if it happens that we end up with more open tickets by the end of the day.

When you come across an old ticket that is unclear or unnecessarily overloaded, **be bold**. If you don't understand what is requested, write a comment asking what exactly should be done to resolve the issue. Ping or assign people who may know more about it. If possible, come up with a crude solution and ask what further improvements should be done to close the ticket.

If the ticket is asking for more than one thing, **replace with new smaller tickets** and close it. If you see a lot of out-of-place discussion, try to understand the main point and create a new highly-specific ticket to replace it.

## Notes

In October, [Hacktoberfest](https://hacktoberfest.digitalocean.com/) and SQUASHathon happen at the same time, so people participating in SQUASHathon are also hacktoberfesting.