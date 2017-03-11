This page is an attempt to find the true meaning of ``is-lazy``. Eventually, this page will be moved somewhere else.

Rule of thumb: if you stick ``lazy`` in front of anything, it will be lazy.

|                             Code                             | .is-lazy |
|--------------------------------------------------------------|----------|
|`` (1..9999999999999).is-lazy.say                           ``| False    |
|`` (1..∞).is-lazy.say                                       ``| True     |
|`` (1...9999999999999).is-lazy.say                          ``| False    |
|`` (1...∞).is-lazy.say                                      ``| True     |
|`` (-∞..42).is-lazy.say                                     ``| True     |
|`` (-∞...42).is-lazy.say                                    ``| False    |
|`` (-∞...∞).is-lazy.say                                     ``| True     |
|`` (-∞...∞).is-lazy.say                                     ``| True     |
|`` (0...∞).is-lazy.say                                      ``| True     |
|`` (0...-∞).is-lazy.say                                     ``| False    |
|`` my $s = gather for ^∞ { take $++ }; say $s.is-lazy       ``| False    |
|`` lines.is-lazy.say                                        ``| False    |
|``  ().roll(*).is-lazy.say                                  ``| False    |
|`` (1).roll(*).is-lazy.say                                  ``| True     |