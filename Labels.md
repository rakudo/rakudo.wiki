This wiki page is about the **GitHub labels** used to categorize the issues and pull requests in the Rakudo repository.

At the moment, labels are used only for issues, since pull requests usually stays unlabeled.
GitHub also supports _milestones_ ("collections of issues and pull requests for a particular release or project"), which are not used by this project at the moment.

The list of labels can be seen at: https://github.com/rakudo/rakudo/labels

### Label Information

A label has a _name_, a _description_ and a _color_.

It's encouraged to use lower case and single word names, as they result in simpler URLs.
It's encouraged to let GitHub generate a new random color.

Examples of other names:
* All caps: BSD, CLI, JSON, JVM, NQP, NYI, REPL, etc.
* Proper capitalized names: macOS, NativeCall, Unicode, Windows.

### Refactoring

Some renaming suggestions:

* s/data types/containers/ (https://github.com/rakudo/rakudo/labels/data%20types)
* s/math/numeric/

Split MAIN from CLI? https://github.com/rakudo/rakudo/labels/CLI

etc.
