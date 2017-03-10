This page is an attempt to find the true meaning of ``is-lazy``. Eventually, this page will be moved somewhere else.

|                Code                   | .is-lazy |
|---------------------------------------|----------|
| say (1..9999999999999).is-lazy        | False    |
| say (1..∞).is-lazy                    | True     |

| say (1...9999999999999).is-lazy       | False    |
| say (1...∞).is-lazy                   | True     |