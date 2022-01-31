Blin results posted here because too big to post in a gh issue (>65k chars)



[Blin](https://github.com/Raku/Blin) results between 2021.12 ([951af2c](https://github.com/rakudo/rakudo/commit/951af2c2e0806038ff28a25a05ee2389d1283693)) and HEAD ([ba4d233](https://github.com/rakudo/rakudo/commit/ba4d23328337fc0256344841eea81414d514a956)):

* [ ] [Data::ExampleDatasets](https://modules.raku.org/dist/Data::ExampleDatasets) – Fail, Bisected: [0cd05ca](https://github.com/rakudo/rakudo/commit/0cd05ca0bca9b15404645dc7b7bc161398b96b81)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Data::ExampleDatasets
  ===> Found: Data::ExampleDatasets:ver<0.2.0>:auth<github:antononcube>:api<1> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Data::ExampleDatasets:ver<0.2.0>:auth<github:antononcube>:api<1> to /mnt/data/zef-data/tmp/1643562469.469226.9840.196630951863/Data-ExampleDatasets-0.2.0.tar.gz
  ===> Extraction [OK]: Data::ExampleDatasets to /mnt/data/zef-data/tmp/Data-ExampleDatasets-0.2.0.tar.gz
  ===> Testing: Data::ExampleDatasets:ver<0.2.0>:auth<github:antononcube>:api<1>
  [Data::ExampleDatasets] t/01-required-packages.t .. ok
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Use of uninitialized value element of type Any in string context.
  [Data::ExampleDatasets] Methods .^name, .raku, .gist, or .say can be used to stringify it to something meaningful.
  [Data::ExampleDatasets]   in block  at /mnt/installed/Text::CSV_0.010/sources/DA07051E996B1FF049D5AD57416B587F6F556AC4 (Text::CSV) line 1892
  [Data::ExampleDatasets] Found more than one dataset with the given spec: 
  [Data::ExampleDatasets] datasets::iris	https://vincentarelbundock.github.io/Rdatasets/csv/datasets/iris.csv
  [Data::ExampleDatasets] datasets::iris3	https://vincentarelbundock.github.io/Rdatasets/csv/datasets/iris3.csv
  [Data::ExampleDatasets] t/02-basic-ingestion.t .... ok
  [Data::ExampleDatasets] All tests successful.
  [Data::ExampleDatasets] Files=2, Tests=11, 101 wallclock secs ( 0.02 usr  0.01 sys + 105.11 cusr  5.60 csys = 110.74 CPU)
  [Data::ExampleDatasets] Result: PASS
  ===> Testing [OK] for Data::ExampleDatasets:ver<0.2.0>:auth<github:antononcube>:api<1>
  ===> Installing: Data::ExampleDatasets:ver<0.2.0>:auth<github:antononcube>:api<1>
  ===> Install [OK] for Data::ExampleDatasets:ver<0.2.0>:auth<github:antononcube>:api<1>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Data::ExampleDatasets
  ===> Found: Data::ExampleDatasets:ver<0.2.0>:auth<github:antononcube>:api<1> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Data::ExampleDatasets:ver<0.2.0>:auth<github:antononcube>:api<1> to /mnt/data/zef-data/tmp/1643562365.461251.6944.388301022135/Data-ExampleDatasets-0.2.0.tar.gz
  ===> Extraction [OK]: Data::ExampleDatasets to /mnt/data/zef-data/tmp/Data-ExampleDatasets-0.2.0.tar.gz
  ===> Testing: Data::ExampleDatasets:ver<0.2.0>:auth<github:antononcube>:api<1>
  [Data::ExampleDatasets] t/01-required-packages.t .. ok
  [Data::ExampleDatasets] free(): invalid pointer
  [Data::ExampleDatasets] t/02-basic-ingestion.t .... 
  [Data::ExampleDatasets] Failed 5/7 subtests 
  [Data::ExampleDatasets] Test Summary Report
  [Data::ExampleDatasets] -------------------
  [Data::ExampleDatasets] t/02-basic-ingestion.t  (Wstat: 134 Tests: 2 Failed: 0)
  [Data::ExampleDatasets]   Non-zero wait status: 134
  [Data::ExampleDatasets]   Parse errors: Bad plan.  You planned 7 tests but ran 2.
  [Data::ExampleDatasets] Files=2, Tests=6, 13 wallclock secs ( 0.01 usr  0.02 sys + 12.59 cusr  0.60 csys = 13.22 CPU)
  [Data::ExampleDatasets] Result: FAIL
  ===> Testing [FAIL]: Data::ExampleDatasets:ver<0.2.0>:auth<github:antononcube>:api<1>
  [Data::ExampleDatasets] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Data::ExampleDatasets:ver<0.2.0>:auth<github:antononcube>:api<1>
  ===> Install [OK] for Data::ExampleDatasets:ver<0.2.0>:auth<github:antononcube>:api<1>

  ```
  </details>
* [ ] [HTML::Canvas](https://modules.raku.org/dist/HTML::Canvas) – Fail, Bisected: [11c8f82](https://github.com/rakudo/rakudo/commit/11c8f82a04e5f229d7294c738968af40b12692a0)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: HTML::Canvas
  ===> Found: HTML::Canvas:ver<0.0.19>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: HTML::Canvas:ver<0.0.19>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643567096.700486.4347.02138884/HTML-Canvas-0.0.19.tar.gz
  ===> Extraction [OK]: HTML::Canvas to /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz
  ===> Testing: HTML::Canvas:ver<0.0.19>:auth<cpan:WARRINGD>
  [HTML::Canvas] t/00-readme.t ............... ok
  [HTML::Canvas] t/01-basic.t ................ ok
  [HTML::Canvas] t/cairo-transforms.t ........ ok
  [HTML::Canvas] t/direction.t ............... ok
  [HTML::Canvas] t/images.t .................. ok
  [HTML::Canvas] t/path-2d.t ................. ok
  [HTML::Canvas] t/placement.t ............... ok
  [HTML::Canvas] t/render-pdf-test-sheets.t .. ok
  [HTML::Canvas] t/render-png-basic.t ........ ok
  [HTML::Canvas] t/transforms.t .............. ok
  [HTML::Canvas] All tests successful.
  [HTML::Canvas] Files=10, Tests=61, 131 wallclock secs ( 0.03 usr  0.02 sys + 178.65 cusr 17.41 csys = 196.11 CPU)
  [HTML::Canvas] Result: PASS
  ===> Testing [OK] for HTML::Canvas:ver<0.0.19>:auth<cpan:WARRINGD>
  ===> Installing: HTML::Canvas:ver<0.0.19>:auth<cpan:WARRINGD>
  ===> Install [OK] for HTML::Canvas:ver<0.0.19>:auth<cpan:WARRINGD>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: HTML::Canvas
  ===> Found: HTML::Canvas:ver<0.0.19>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: HTML::Canvas:ver<0.0.19>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643566996.699363.1249.913406587595/HTML-Canvas-0.0.19.tar.gz
  ===> Extraction [OK]: HTML::Canvas to /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz
  ===> Testing: HTML::Canvas:ver<0.0.19>:auth<cpan:WARRINGD>
  [HTML::Canvas] # Failed test 'code sample'
  [HTML::Canvas] # at t/00-readme.t line 19
  [HTML::Canvas] # ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo)
  [HTML::Canvas] # ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  [HTML::Canvas] # ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas] # ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas] # Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas] # at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas] # 
  [HTML::Canvas] # at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas] # 
  [HTML::Canvas] # at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9
  [HTML::Canvas] # 
  [HTML::Canvas] # at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo):14
  [HTML::Canvas] # 
  [HTML::Canvas] eval error: use v6;
  [HTML::Canvas] # Create a simple Canvas. Save as PNG and HTML
  [HTML::Canvas] use HTML::Canvas;
  [HTML::Canvas] my HTML::Canvas $canvas .= new: :width(150), :height(100);
  [HTML::Canvas] $canvas.context: -> \ctx {
  [HTML::Canvas]     ctx.strokeRect(0, 0, 150, 100);
  [HTML::Canvas]     ctx.save; {
  [HTML::Canvas]         ctx.fillStyle = "orange";
  [HTML::Canvas]         ctx.fillRect(10, 10, 50, 50);
  [HTML::Canvas]         ctx.fillStyle = "rgba(0, 0, 200, 0.3)";
  [HTML::Canvas]         ctx.fillRect(35, 35, 50, 50);
  [HTML::Canvas]     }; ctx.restore;
  [HTML::Canvas]     ctx.font = "18px Arial";
  [HTML::Canvas]     ctx.fillText("Hello World", 40, 75);
  [HTML::Canvas] }
  [HTML::Canvas] # save canvas as PNG
  [HTML::Canvas] use Cairo;
  [HTML::Canvas] my Cairo::Image $img = $canvas.image;
  [HTML::Canvas] $img.write_png: "examples/canvas-demo.png";
  [HTML::Canvas] # also save canvas as HTML, source and data URL:
  [HTML::Canvas] #  1. Save source Javascript
  [HTML::Canvas] my $html = "<html><body>{ $canvas.to-html }</body></html>";
  [HTML::Canvas] "examples/canvas-demo-js.html".IO.spurt: $html;
  [HTML::Canvas] #  2. Save data URL Image
  [HTML::Canvas] my $data-uri = $canvas.toDataURL();
  [HTML::Canvas] $html = "<html><body><img src='$data-uri'/></body></html>";
  [HTML::Canvas] "examples/canvas-demo-url.html".IO.spurt: $html;
  [HTML::Canvas]   in block  at t/00-readme.t line 19
  [HTML::Canvas]   in block <unit> at t/00-readme.t line 14
  [HTML::Canvas] # You planned 6 tests, but ran 1
  [HTML::Canvas] # You failed 1 test of 1
  [HTML::Canvas] t/00-readme.t ............... 
  [HTML::Canvas] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas] Failed 6/6 subtests 
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/01-basic.t
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas] at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo):14
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/01-basic.t:6
  [HTML::Canvas] t/01-basic.t ................ 
  [HTML::Canvas] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas] No subtests run 
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/cairo-transforms.t
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas] at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo):14
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/cairo-transforms.t:7
  [HTML::Canvas] t/cairo-transforms.t ........ 
  [HTML::Canvas] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas] No subtests run 
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/direction.t
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas] at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo):14
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/direction.t:5
  [HTML::Canvas] t/direction.t ............... 
  [HTML::Canvas] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas] No subtests run 
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas] at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo):14
  [HTML::Canvas]   in submethod TWEAK at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas.rakumod (HTML::Canvas) line 29
  [HTML::Canvas]   in method new at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas.rakumod (HTML::Canvas) line 556
  [HTML::Canvas]   in block <unit> at t/images.t line 8
  [HTML::Canvas] t/images.t .................. 
  [HTML::Canvas] Dubious, test returned 255 (wstat 65280, 0xff00)
  [HTML::Canvas] Failed 1/1 subtests 
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/path-2d.t
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas] at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo):14
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/path-2d.t:7
  [HTML::Canvas] t/path-2d.t ................. 
  [HTML::Canvas] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas] No subtests run 
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas] at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo):14
  [HTML::Canvas]   in submethod TWEAK at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas.rakumod (HTML::Canvas) line 29
  [HTML::Canvas]   in method new at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas.rakumod (HTML::Canvas) line 556
  [HTML::Canvas]   in block <unit> at t/placement.t line 8
  [HTML::Canvas] t/placement.t ............... 
  [HTML::Canvas] Dubious, test returned 255 (wstat 65280, 0xff00)
  [HTML::Canvas] Failed 1/1 subtests 
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/render-pdf-test-sheets.t
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas] at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo):14
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/render-pdf-test-sheets.t:7
  [HTML::Canvas] t/render-pdf-test-sheets.t .. 
  [HTML::Canvas] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas] No subtests run 
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/render-png-basic.t
  ===SORRY!=== Error while compiling /mnt/installed/HTML::Canvas_0.0.19/sources/24D3C07B1631CD984ACB67FCC8295306DE7B6C63 (HTML::Canvas::To::Cairo)
  ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2

  at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11

  at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9

  at /mnt/installed/HTML::Canvas_0.0.19/sources/24D3C07B1631CD984ACB67FCC8295306DE7B6C63 (HTML::Canvas::To::Cairo):14

  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas] at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo):14
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/render-png-basic.t:6
  [HTML::Canvas] t/render-png-basic.t ........ 
  [HTML::Canvas] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas] No subtests run 
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/transforms.t
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas] at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/lib/HTML/Canvas/To/Cairo.rakumod (HTML::Canvas::To::Cairo):14
  [HTML::Canvas] at /mnt/data/zef-data/tmp/HTML-Canvas-0.0.19.tar.gz/HTML-Canvas-0.0.19/t/transforms.t:6
  [HTML::Canvas] t/transforms.t .............. 
  [HTML::Canvas] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas] No subtests run 
  [HTML::Canvas] Test Summary Report
  [HTML::Canvas] -------------------
  [HTML::Canvas] t/00-readme.t             (Wstat: 256 Tests: 1 Failed: 1)
  [HTML::Canvas]   Failed test:  1
  [HTML::Canvas]   Non-zero exit status: 1
  [HTML::Canvas]   Parse errors: Bad plan.  You planned 6 tests but ran 1.
  [HTML::Canvas] t/01-basic.t              (Wstat: 256 Tests: 0 Failed: 0)
  [HTML::Canvas]   Non-zero exit status: 1
  [HTML::Canvas]   Parse errors: No plan found in TAP output
  [HTML::Canvas] t/cairo-transforms.t      (Wstat: 256 Tests: 0 Failed: 0)
  [HTML::Canvas]   Non-zero exit status: 1
  [HTML::Canvas]   Parse errors: No plan found in TAP output
  [HTML::Canvas] t/direction.t             (Wstat: 256 Tests: 0 Failed: 0)
  [HTML::Canvas]   Non-zero exit status: 1
  [HTML::Canvas]   Parse errors: No plan found in TAP output
  [HTML::Canvas] t/images.t                (Wstat: 65280 Tests: 0 Failed: 0)
  [HTML::Canvas]   Non-zero exit status: 255
  [HTML::Canvas]   Parse errors: Bad plan.  You planned 1 tests but ran 0.
  [HTML::Canvas] t/path-2d.t               (Wstat: 256 Tests: 0 Failed: 0)
  [HTML::Canvas]   Non-zero exit status: 1
  [HTML::Canvas]   Parse errors: No plan found in TAP output
  [HTML::Canvas] t/placement.t             (Wstat: 65280 Tests: 0 Failed: 0)
  [HTML::Canvas]   Non-zero exit status: 255
  [HTML::Canvas]   Parse errors: Bad plan.  You planned 1 tests but ran 0.
  [HTML::Canvas] t/render-pdf-test-sheets.t (Wstat: 256 Tests: 0 Failed: 0)
  [HTML::Canvas]   Non-zero exit status: 1
  [HTML::Canvas]   Parse errors: No plan found in TAP output
  [HTML::Canvas] t/render-png-basic.t      (Wstat: 256 Tests: 0 Failed: 0)
  [HTML::Canvas]   Non-zero exit status: 1
  [HTML::Canvas]   Parse errors: No plan found in TAP output
  [HTML::Canvas] t/transforms.t            (Wstat: 256 Tests: 0 Failed: 0)
  [HTML::Canvas]   Non-zero exit status: 1
  [HTML::Canvas]   Parse errors: No plan found in TAP output
  [HTML::Canvas] Files=10, Tests=1, 55 wallclock secs ( 0.03 usr  0.01 sys + 76.71 cusr  3.97 csys = 80.72 CPU)
  [HTML::Canvas] Result: FAIL
  ===> Testing [FAIL]: HTML::Canvas:ver<0.0.19>:auth<cpan:WARRINGD>
  [HTML::Canvas] Failed to get passing tests, but continuing with --force-test
  ===> Installing: HTML::Canvas:ver<0.0.19>:auth<cpan:WARRINGD>
  ===> Install [FAIL] for HTML::Canvas:ver<0.0.19>:auth<cpan:WARRINGD>: ===SORRY!=== Error while compiling /mnt/installed/HTML::Canvas_0.0.19/sources/24D3C07B1631CD984ACB67FCC8295306DE7B6C63 (HTML::Canvas::To::Cairo)
  ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2

  at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11

  at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9

  at /mnt/installed/HTML::Canvas_0.0.19/sources/24D3C07B1631CD984ACB67FCC8295306DE7B6C63 (HTML::Canvas::To::Cairo):14


  ```
  </details>
* [ ] [JSON::Schema](https://modules.raku.org/dist/JSON::Schema) – Fail, Bisected: [32401c4](https://github.com/rakudo/rakudo/commit/32401c4762a18c98b3d5b0bdd7c03b27400cb521)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: JSON::Schema
  ===> Found: JSON::Schema:ver<0.9> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: JSON::Schema:ver<0.9> to /mnt/data/zef-data/tmp/1643559643.205736.594.6475348845703/JSON-Schema-0.9.tar.gz
  ===> Extraction [OK]: JSON::Schema to /mnt/data/zef-data/tmp/JSON-Schema-0.9.tar.gz
  ===> Testing: JSON::Schema:ver<0.9>
  [JSON::Schema] t/01-basic.t .......... ok
  [JSON::Schema] t/02-numeric.t ........ ok
  [JSON::Schema] t/03-string.t ......... ok
  [JSON::Schema] t/04-array.t .......... ok
  [JSON::Schema] t/05-objects.t ........ ok
  [JSON::Schema] t/06-cond.t ........... ok
  [JSON::Schema] t/07-boolean-logic.t .. ok
  [JSON::Schema] t/08-format.t ......... ok
  [JSON::Schema] All tests successful.
  [JSON::Schema] Files=8, Tests=278, 30 wallclock secs ( 0.11 usr  0.02 sys + 30.58 cusr  1.35 csys = 32.06 CPU)
  [JSON::Schema] Result: PASS
  ===> Testing [OK] for JSON::Schema:ver<0.9>
  ===> Installing: JSON::Schema:ver<0.9>
  ===> Install [OK] for JSON::Schema:ver<0.9>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: JSON::Schema
  ===> Found: JSON::Schema:ver<0.9> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: JSON::Schema:ver<0.9> to /mnt/data/zef-data/tmp/1643559538.196756.7966.829438141261/JSON-Schema-0.9.tar.gz
  ===> Extraction [OK]: JSON::Schema to /mnt/data/zef-data/tmp/JSON-Schema-0.9.tar.gz
  ===> Testing: JSON::Schema:ver<0.9>
  [JSON::Schema] # Failed test 'Simple string validation rejects a type object'
  [JSON::Schema] # at t/01-basic.t line 32
  [JSON::Schema] # Failed test 'Simple boolean validation rejects a Bool type object'
  [JSON::Schema] # at t/01-basic.t line 66
  [JSON::Schema] # You failed 2 tests of 56
  [JSON::Schema] t/01-basic.t .......... 
  [JSON::Schema] Dubious, test returned 2 (wstat 512, 0x200)
  [JSON::Schema] Failed 2/56 subtests 
  [JSON::Schema] t/02-numeric.t ........ ok
  [JSON::Schema] # Failed test 'String of minimum length is ok'
  [JSON::Schema] # at t/03-string.t line 40
  [JSON::Schema] # Failed test 'String of maximum length is ok'
  [JSON::Schema] # at t/03-string.t line 42
  [JSON::Schema] # Failed test 'String between minimum and maximum ok'
  [JSON::Schema] # at t/03-string.t line 44
  [JSON::Schema] # Failed test 'String matching ^\d+$ validates (1)'
  [JSON::Schema] # at t/03-string.t line 61
  [JSON::Schema] # Failed test 'String matching ^\d+$ validates (2)'
  [JSON::Schema] # at t/03-string.t line 62
  [JSON::Schema] # Failed test 'String matching a|b validates (1)'
  [JSON::Schema] # at t/03-string.t line 71
  [JSON::Schema] # Failed test 'String matching a|b validates (2)'
  [JSON::Schema] # at t/03-string.t line 72
  [JSON::Schema] # Failed test 'String matching \bass\b validates'
  [JSON::Schema] # at t/03-string.t line 81
  [JSON::Schema] # Failed test 'String matching ^(?=a|b)\w+$ validates (1)'
  [JSON::Schema] # at t/03-string.t line 90
  [JSON::Schema] # Failed test 'String matching ^(?=a|b)\w+$ validates (2)'
  [JSON::Schema] # at t/03-string.t line 91
  [JSON::Schema] # Failed test 'String matching ^(?!0)\d+$ validates'
  [JSON::Schema] # at t/03-string.t line 100
  [JSON::Schema] # Failed test 'String matching ^\d*?9$ validates (1)'
  [JSON::Schema] # at t/03-string.t line 109
  [JSON::Schema] # Failed test 'String matching ^\d*?9$ validates (2)'
  [JSON::Schema] # at t/03-string.t line 110
  [JSON::Schema] # Failed test 'String matching ^a{2}b{3,}c{1,4}$ validates (1)'
  [JSON::Schema] # at t/03-string.t line 119
  [JSON::Schema] # Failed test 'String matching ^a{2}b{3,}c{1,4}$ validates (2)'
  [JSON::Schema] # at t/03-string.t line 120
  [JSON::Schema] # Failed test 'String matching ^.(\w)(?:\d+)$ validates'
  [JSON::Schema] # at t/03-string.t line 129
  [JSON::Schema] # Failed test 'String matching (\w)\1 validates'
  [JSON::Schema] # at t/03-string.t line 138
  [JSON::Schema] # Failed test 'String matching \t\n validates'
  [JSON::Schema] # at t/03-string.t line 147
  [JSON::Schema] # Failed test 'String matching \\ validates'
  [JSON::Schema] # at t/03-string.t line 156
  [JSON::Schema] # Failed test 'String matching \x61 validates'
  [JSON::Schema] # at t/03-string.t line 165
  [JSON::Schema] # Failed test 'String matching [abc]+ validates'
  [JSON::Schema] # at t/03-string.t line 174
  [JSON::Schema] # Failed test 'String matching [^open]+ validates'
  [JSON::Schema] # at t/03-string.t line 183
  [JSON::Schema] # Failed test 'String matching [A-Fa-f]+ validates'
  [JSON::Schema] # at t/03-string.t line 192
  [JSON::Schema] # Failed test 'String matching [-]{2} validates'
  [JSON::Schema] # at t/03-string.t line 201
  [JSON::Schema] # Failed test 'String matching ^[\d.]+$ validates'
  [JSON::Schema] # at t/03-string.t line 210
  [JSON::Schema] # You failed 25 tests of 53
  [JSON::Schema] t/03-string.t ......... 
  [JSON::Schema] Dubious, test returned 25 (wstat 6400, 0x1900)
  [JSON::Schema] Failed 25/53 subtests 
  [JSON::Schema] t/04-array.t .......... ok
  [JSON::Schema] t/05-objects.t ........ ok
  [JSON::Schema] t/06-cond.t ........... ok
  [JSON::Schema] t/07-boolean-logic.t .. ok
  [JSON::Schema] t/08-format.t ......... ok
  [JSON::Schema] Test Summary Report
  [JSON::Schema] -------------------
  [JSON::Schema] t/01-basic.t        (Wstat: 512 Tests: 56 Failed: 2)
  [JSON::Schema]   Failed tests:  7, 20
  [JSON::Schema]   Non-zero exit status: 2
  [JSON::Schema] t/03-string.t       (Wstat: 6400 Tests: 53 Failed: 25)
  [JSON::Schema]   Failed tests:  8, 10, 12, 15-16, 18-19, 21, 23-24, 26
  [JSON::Schema]                 28-29, 31-32, 34, 36, 38, 40, 42, 44, 46
  [JSON::Schema]                 48, 50, 52
  [JSON::Schema]   Non-zero exit status: 25
  [JSON::Schema] Files=8, Tests=278, 17 wallclock secs ( 0.13 usr  0.00 sys + 17.30 cusr  0.56 csys = 17.99 CPU)
  [JSON::Schema] Result: FAIL
  ===> Testing [FAIL]: JSON::Schema:ver<0.9>
  [JSON::Schema] Failed to get passing tests, but continuing with --force-test
  ===> Installing: JSON::Schema:ver<0.9>
  ===> Install [OK] for JSON::Schema:ver<0.9>

  ```
  </details>
* [ ] [LibXML](https://modules.raku.org/dist/LibXML) – Fail, Bisected: [5855c1d](https://github.com/rakudo/rakudo/commit/5855c1d55786adff02cc54d882167cfbdfaa6e43)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: LibXML
  ===> Found: LibXML:ver<0.6.11>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: LibXML:ver<0.6.11>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643561162.348135.6661.615374933658/LibXML-0.6.11.tar.gz
  ===> Extraction [OK]: LibXML to /mnt/data/zef-data/tmp/LibXML-0.6.11.tar.gz
  ===> Building: LibXML:ver<0.6.11>:auth<cpan:WARRINGD>
  [LibXML] Command: /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/bin/perl6 -e require '/mnt/data/zef-data/tmp/LibXML-0.6.11.tar.gz/LibXML-0.6.11/Build.pm6'; ::('Build').new.build('/mnt/data/zef-data/tmp/LibXML-0.6.11.tar.gz/LibXML-0.6.11') ?? exit(0) !! exit(1);
  [LibXML] make: Nothing to be done for 'all'.
  [LibXML] make: Nothing to be done for 'all'.
  ===> Building [OK] for LibXML:ver<0.6.11>:auth<cpan:WARRINGD>
  ===> Testing: LibXML:ver<0.6.11>:auth<cpan:WARRINGD>
  [LibXML] t/000sanity.t ................. ok
  [LibXML] t/00ast.t ..................... ok
  [LibXML] t/00dict.t .................... ok
  [LibXML] t/00dom-w3c.t ................. ok
  [LibXML] t/00dom.t ..................... ok
  [LibXML] t/00dtd-decls.t ............... ok
  [LibXML] t/00dtd.t ..................... ok
  [LibXML] t/00errors.t .................. ok
  [LibXML] t/00hash-object.t ............. ok
  [LibXML] t/00hash-type.t ............... ok
  [LibXML] t/00input-callback.t .......... ok
  [LibXML] t/00query-selectors.t ......... ok
  [LibXML] t/00sax-coverage.t ............ ok
  [LibXML] t/00sax.t ..................... ok
  [LibXML] t/00subclass.t ................ ok
  [LibXML] t/00xpath-object.t ............ ok
  [LibXML] # Running libxml2 version: 2.09.04 (module 0.6.11)
  [LibXML] t/01basic.t ................... ok
  [LibXML] t/02parse.t ................... ok
  [LibXML] t/03doc.t ..................... ok
  [LibXML] t/04node.t .................... ok
  [LibXML] t/05text.t .................... ok
  [LibXML] t/06elements.t ................ ok
  [LibXML] t/07dtd.t ..................... ok
  [LibXML] t/08findnodes.t ............... ok
  [LibXML] t/09xpath.t ................... ok
  [LibXML] t/10ns.t ...................... ok
  [LibXML] t/11memory.t .................. ok
  [LibXML] t/12html.t .................... ok
  [LibXML] t/13dtd.t ..................... ok
  [LibXML] t/14sax.t ..................... ok
  [LibXML] t/15nodelist.t ................ ok
  [LibXML] t/16docnodes.t ................ ok
  [LibXML] t/17callbacks.t ............... ok
  [LibXML] t/18docfree.t ................. ok
  [LibXML] t/19encoding.t ................ ok
  [LibXML] t/20extras.t .................. ok
  [LibXML] t/21catalog.t ................. ok
  [LibXML] t/23rawfunctions.t ............ ok
  [LibXML] t/24c14n.t .................... ok
  [LibXML] t/25relaxng.t ................. ok
  [LibXML] t/26schema.t .................. ok
  [LibXML] t/27new_callbacks_simple.t .... ok
  [LibXML] t/28new_callbacks_multiple.t .. ok
  [LibXML] t/29id.t ...................... ok
  [LibXML] t/30keep_blanks.t ............. ok
  [LibXML] t/30xpathcontext.t ............ ok
  [LibXML] t/31xpc_functions.t ........... ok
  [LibXML] t/32xpc_variables.t ........... ok
  [LibXML] t/35huge_mode.t ............... ok
  [LibXML] t/40reader.t .................. ok
  [LibXML] t/40reader_mem_error.t ........ ok
  [LibXML] t/41xinclude.t ................ ok
  [LibXML] t/42common.t .................. ok
  [LibXML] t/43options.t ................. ok
  [LibXML] t/44extent.t .................. ok
  [LibXML] t/45regex.t ................... ok
  [LibXML] t/46err_column.t .............. ok
  [LibXML] t/47load_xml_callbacks.t ...... ok
  [LibXML] t/48importing_nodes_IDs.t ..... ok
  [LibXML] t/49global_extent.t ........... ok
  [LibXML] t/60error_prev_chain.t ........ ok
  [LibXML] t/61error.t ................... ok
  [LibXML] t/90threads.t ................. ok
  [LibXML] t/91unique_key.t .............. ok
  [LibXML] t/99doc-examples.t ............ ok
  [LibXML] t/issue#025.t ................. ok
  [LibXML] All tests successful.
  [LibXML] Files=66, Tests=799, 339 wallclock secs ( 0.76 usr  0.14 sys + 385.36 cusr 22.45 csys = 408.71 CPU)
  [LibXML] Result: PASS
  ===> Testing [OK] for LibXML:ver<0.6.11>:auth<cpan:WARRINGD>
  ===> Installing: LibXML:ver<0.6.11>:auth<cpan:WARRINGD>
  ===> Install [OK] for LibXML:ver<0.6.11>:auth<cpan:WARRINGD>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: LibXML
  ===> Found: LibXML:ver<0.6.11>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: LibXML:ver<0.6.11>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643560639.298244.4722.041253185469/LibXML-0.6.11.tar.gz
  ===> Extraction [OK]: LibXML to /mnt/data/zef-data/tmp/LibXML-0.6.11.tar.gz
  ===> Building: LibXML:ver<0.6.11>:auth<cpan:WARRINGD>
  [LibXML] Command: /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/bin/perl6 -e require '/mnt/data/zef-data/tmp/LibXML-0.6.11.tar.gz/LibXML-0.6.11/Build.pm6'; ::('Build').new.build('/mnt/data/zef-data/tmp/LibXML-0.6.11.tar.gz/LibXML-0.6.11') ?? exit(0) !! exit(1);
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/dom.o src/dom.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/domXPath.o src/domXPath.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_parser_ctx.o src/xml6_parser_ctx.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_config.o src/xml6_config.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_doc.o src/xml6_doc.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_entity.o src/xml6_entity.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_gbl.o src/xml6_gbl.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_hash.o src/xml6_hash.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_input.o src/xml6_input.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_node.o src/xml6_node.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_notation.o src/xml6_notation.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_ns.o src/xml6_ns.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_sax.o src/xml6_sax.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_ref.o src/xml6_ref.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_reader.o src/xml6_reader.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_xpath.o src/xml6_xpath.c -I/usr/include/libxml2 
  [LibXML] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3   -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/xml6_error.o src/xml6_error.c -I/usr/include/libxml2 
  [LibXML] gcc -shared -fPIC  -O3  -Wl,-rpath,"//tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/lib" -o resources/libraries/libxml6.so \
  [LibXML]         src/dom.o  src/domXPath.o src/xml6_parser_ctx.o src/xml6_config.o src/xml6_doc.o src/xml6_entity.o src/xml6_gbl.o src/xml6_hash.o src/xml6_input.o src/xml6_node.o  src/xml6_notation.o src/xml6_ns.o src/xml6_sax.o src/xml6_ref.o  src/xml6_reader.o src/xml6_xpath.o  src/xml6_error.o \
  [LibXML]         -lxml2 
  [LibXML] make: Nothing to be done for 'all'.
  ===> Building [OK] for LibXML:ver<0.6.11>:auth<cpan:WARRINGD>
  ===> Testing: LibXML:ver<0.6.11>:auth<cpan:WARRINGD>
  [LibXML] t/000sanity.t ................. ok
  [LibXML] t/00ast.t ..................... ok
  [LibXML] t/00dict.t .................... ok
  [LibXML] t/00dom-w3c.t ................. ok
  [LibXML] t/00dom.t ..................... ok
  [LibXML] t/00dtd-decls.t ............... ok
  [LibXML] t/00dtd.t ..................... ok
  [LibXML] t/00errors.t .................. ok
  [LibXML] t/00hash-object.t ............. ok
  [LibXML] t/00hash-type.t ............... ok
  [LibXML] t/00input-callback.t .......... ok
  [LibXML] t/00query-selectors.t ......... ok
  [LibXML] t/00sax-coverage.t ............ ok
  [LibXML] t/00sax.t ..................... ok
  [LibXML] t/00subclass.t ................ ok
  [LibXML] t/00xpath-object.t ............ ok
  [LibXML] # Running libxml2 version: 2.09.04 (module 0.6.11)
  [LibXML] t/01basic.t ................... ok
  [LibXML] t/02parse.t ................... ok
  [LibXML]         # Failed test at t/03doc.t line 382
  [LibXML]         # Native call expected argument 2 to reference a native integer, but got NativeRef
  [LibXML] samples/testrun.xml:1: parser error : Document is empty
  [LibXML] ^
  [LibXML]   in block  at t/03doc.t line 388
  [LibXML]   in sub subtest at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 437
  [LibXML]   in sub subtest at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 426
  [LibXML]   in block <unit> at t/03doc.t line 370
  [LibXML] t/03doc.t ..................... 
  [LibXML] Dubious, test returned 1 (wstat 256, 0x100)
  [LibXML] Failed 6/9 subtests 
  [LibXML] t/04node.t .................... ok
  [LibXML] t/05text.t .................... ok
  [LibXML] t/06elements.t ................ ok
  [LibXML] t/07dtd.t ..................... ok
  [LibXML] t/08findnodes.t ............... ok
  [LibXML] t/09xpath.t ................... ok
  [LibXML] t/10ns.t ...................... ok
  [LibXML] t/11memory.t .................. ok
  [LibXML] t/12html.t .................... ok
  [LibXML] t/13dtd.t ..................... ok
  [LibXML] t/14sax.t ..................... ok
  [LibXML] t/15nodelist.t ................ ok
  [LibXML] t/16docnodes.t ................ ok
  [LibXML] t/17callbacks.t ............... ok
  [LibXML] t/18docfree.t ................. ok
  [LibXML] t/19encoding.t ................ ok
  [LibXML] t/20extras.t .................. ok
  [LibXML] t/21catalog.t ................. ok
  [LibXML] t/23rawfunctions.t ............ ok
  [LibXML] t/24c14n.t .................... ok
  [LibXML] t/25relaxng.t ................. ok
  [LibXML] t/26schema.t .................. ok
  [LibXML] t/27new_callbacks_simple.t .... ok
  [LibXML] Cannot unbox a type object (Nil) to int.
  [LibXML]   in method processXIncludes at /mnt/data/zef-data/tmp/LibXML-0.6.11.tar.gz/LibXML-0.6.11/lib/LibXML/Parser.rakumod (LibXML::Parser) line 87
  [LibXML]   in block  at /mnt/data/zef-data/tmp/LibXML-0.6.11.tar.gz/LibXML-0.6.11/lib/LibXML/Parser.rakumod (LibXML::Parser) line 70
  [LibXML]   in method publish at /mnt/data/zef-data/tmp/LibXML-0.6.11.tar.gz/LibXML-0.6.11/lib/LibXML/Parser.rakumod (LibXML::Parser) line 68
  [LibXML]   in block <unit> at t/28new_callbacks_multiple.t line 229
  [LibXML] # You planned 56 tests, but ran 1
  [LibXML] t/28new_callbacks_multiple.t .. 
  [LibXML] Dubious, test returned 255 (wstat 65280, 0xff00)
  [LibXML] Failed 55/56 subtests 
  [LibXML] t/29id.t ...................... ok
  [LibXML] t/30keep_blanks.t ............. ok
  [LibXML] t/30xpathcontext.t ............ ok
  [LibXML] t/31xpc_functions.t ........... ok
  [LibXML] t/32xpc_variables.t ........... ok
  [LibXML] t/35huge_mode.t ............... ok
  [LibXML] t/40reader.t .................. ok
  [LibXML] t/40reader_mem_error.t ........ ok
  [LibXML] t/41xinclude.t ................ ok
  [LibXML] t/42common.t .................. ok
  [LibXML] t/43options.t ................. ok
  [LibXML] t/44extent.t .................. ok
  [LibXML] t/45regex.t ................... ok
  [LibXML] t/46err_column.t .............. ok
  [LibXML] t/47load_xml_callbacks.t ...... ok
  [LibXML] t/48importing_nodes_IDs.t ..... ok
  [LibXML] t/49global_extent.t ........... ok
  [LibXML] t/60error_prev_chain.t ........ ok
  [LibXML] t/61error.t ................... ok
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] error handling structured error: This container does not reference a native integer
  [LibXML] A worker in a parallel iteration (hyper or race) initiated here:
  [LibXML]   in block <unit> at t/90threads.t line 44
  [LibXML] Died at:
  [LibXML]     Type check failed in assignment to @err; expected X::LibXML::Parser:D but got Any (Any)
  [LibXML]       in block <unit> at t/90threads.t line 44
  [LibXML] t/90threads.t ................. 
  [LibXML] Dubious, test returned 1 (wstat 256, 0x100)
  [LibXML] Failed 17/19 subtests 
  [LibXML] t/91unique_key.t .............. ok
  [LibXML] Native call expected argument 2 to reference a native integer, but got NativeRef
  [LibXML]   in method Blob at /mnt/data/zef-data/tmp/LibXML-0.6.11.tar.gz/LibXML-0.6.11/lib/LibXML/Raw.rakumod (LibXML::Raw) line 879
  [LibXML]   in method Blob at /mnt/data/zef-data/tmp/LibXML-0.6.11.tar.gz/LibXML-0.6.11/lib/LibXML/Node.rakumod (LibXML::Node) line 858
  [LibXML]   in block <unit> at t/99doc-examples.t line 466
  [LibXML]     # You planned 14 tests, but ran 7
  [LibXML] t/99doc-examples.t ............ 
  [LibXML] Dubious, test returned 255 (wstat 65280, 0xff00)
  [LibXML] Failed 8/18 subtests 
  [LibXML] t/issue#025.t ................. ok
  [LibXML] Test Summary Report
  [LibXML] -------------------
  [LibXML] t/03doc.t                   (Wstat: 256 Tests: 3 Failed: 0)
  [LibXML]   Non-zero exit status: 1
  [LibXML]   Parse errors: Bad plan.  You planned 9 tests but ran 3.
  [LibXML] t/28new_callbacks_multiple.t (Wstat: 65280 Tests: 1 Failed: 0)
  [LibXML]   Non-zero exit status: 255
  [LibXML]   Parse errors: Bad plan.  You planned 56 tests but ran 1.
  [LibXML] t/90threads.t               (Wstat: 256 Tests: 2 Failed: 0)
  [LibXML]   Non-zero exit status: 1
  [LibXML]   Parse errors: Bad plan.  You planned 19 tests but ran 2.
  [LibXML] t/99doc-examples.t          (Wstat: 65280 Tests: 10 Failed: 0)
  [LibXML]   Non-zero exit status: 255
  [LibXML]   Parse errors: Bad plan.  You planned 18 tests but ran 10.
  [LibXML] Files=66, Tests=713, 289 wallclock secs ( 0.73 usr  0.10 sys + 320.96 cusr 16.94 csys = 338.73 CPU)
  [LibXML] Result: FAIL
  ===> Testing [FAIL]: LibXML:ver<0.6.11>:auth<cpan:WARRINGD>
  [LibXML] Failed to get passing tests, but continuing with --force-test
  ===> Installing: LibXML:ver<0.6.11>:auth<cpan:WARRINGD>
  ===> Install [OK] for LibXML:ver<0.6.11>:auth<cpan:WARRINGD>

  ```
  </details>
* [ ] [Trait::Traced](https://modules.raku.org/dist/Trait::Traced) – Fail, Bisected: [8f796f5](https://github.com/rakudo/rakudo/commit/8f796f5b6983a19b64c40d7962f7305aa746e969)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Trait::Traced
  ===> Found: Trait::Traced:ver<1.1.1>:auth<github:Kaiepi>:api<2> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Trait::Traced:ver<1.1.1>:auth<github:Kaiepi>:api<2> to /mnt/data/zef-data/tmp/1643559705.212304.2294.355036423331/Trait-Traced-1.1.1.tar.gz
  ===> Extraction [OK]: Trait::Traced to /mnt/data/zef-data/tmp/Trait-Traced-1.1.1.tar.gz
  ===> Testing: Trait::Traced:ver<1.1.1>:auth<github:Kaiepi>:api<2>
  [Trait::Traced] t/01-sanity.t ...... ok
  [Trait::Traced] t/02-routines.t .... ok
  [Trait::Traced] t/03-stash.t ....... ok
  [Trait::Traced] t/04-variables.t ... ok
  [Trait::Traced] t/05-attributes.t .. ok
  [Trait::Traced] t/06-metamodel.t ... ok
  [Trait::Traced] t/07-precomp.t ..... ok
  [Trait::Traced] All tests successful.
  [Trait::Traced] Files=7, Tests=100, 47 wallclock secs ( 0.05 usr  0.02 sys + 48.27 cusr  2.95 csys = 51.29 CPU)
  [Trait::Traced] Result: PASS
  ===> Testing [OK] for Trait::Traced:ver<1.1.1>:auth<github:Kaiepi>:api<2>
  ===> Installing: Trait::Traced:ver<1.1.1>:auth<github:Kaiepi>:api<2>
  ===> Install [OK] for Trait::Traced:ver<1.1.1>:auth<github:Kaiepi>:api<2>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Trait::Traced
  ===> Found: Trait::Traced:ver<1.1.1>:auth<github:Kaiepi>:api<2> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Trait::Traced:ver<1.1.1>:auth<github:Kaiepi>:api<2> to /mnt/data/zef-data/tmp/1643559553.198085.7985.434192466038/Trait-Traced-1.1.1.tar.gz
  ===> Extraction [OK]: Trait::Traced to /mnt/data/zef-data/tmp/Trait-Traced-1.1.1.tar.gz
  ===> Testing: Trait::Traced:ver<1.1.1>:auth<github:Kaiepi>:api<2>
  [Trait::Traced] t/01-sanity.t ...... ok
  [Trait::Traced] t/02-routines.t .... ok
  [Trait::Traced] t/03-stash.t ....... ok
  [Trait::Traced] t/04-variables.t ... ok
  [Trait::Traced] # Failed test '...which produce output...'
  [Trait::Traced] # at t/05-attributes.t line 87
  [Trait::Traced] # Failed test '...containing the attribute typing'
  [Trait::Traced] # at t/05-attributes.t line 88
  [Trait::Traced] # expected: / ^^ '    '* '<== ' $header /
  [Trait::Traced] #  matcher: 'infix:<~~>'
  [Trait::Traced] #      got: ""
  [Trait::Traced] # You failed 2 tests of 28
  [Trait::Traced] t/05-attributes.t .. 
  [Trait::Traced] Dubious, test returned 2 (wstat 512, 0x200)
  [Trait::Traced] Failed 2/28 subtests 
  [Trait::Traced] t/06-metamodel.t ... ok
  [Trait::Traced] t/07-precomp.t ..... ok
  [Trait::Traced] Test Summary Report
  [Trait::Traced] -------------------
  [Trait::Traced] t/05-attributes.t (Wstat: 512 Tests: 28 Failed: 2)
  [Trait::Traced]   Failed tests:  21-22
  [Trait::Traced]   Non-zero exit status: 2
  [Trait::Traced] Files=7, Tests=100, 40 wallclock secs ( 0.05 usr  0.02 sys + 39.99 cusr  2.33 csys = 42.39 CPU)
  [Trait::Traced] Result: FAIL
  ===> Testing [FAIL]: Trait::Traced:ver<1.1.1>:auth<github:Kaiepi>:api<2>
  [Trait::Traced] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Trait::Traced:ver<1.1.1>:auth<github:Kaiepi>:api<2>
  ===> Install [OK] for Trait::Traced:ver<1.1.1>:auth<github:Kaiepi>:api<2>

  ```
  </details>
* [ ] [Config::TOML](https://modules.raku.org/dist/Config::TOML) – Fail, Bisected: [9f80771](https://github.com/rakudo/rakudo/commit/9f80771c91c0fad65ceade5a6309a1decd5dcc79)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Config::TOML
  ===> Found: Config::TOML:ver<0.1.1> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Config::TOML:ver<0.1.1> to /mnt/data/zef-data/tmp/1643559567.198632.4387.014821190758/config-toml.git
  ===> Extraction [OK]: Config::TOML to /mnt/data/zef-data/tmp/config-toml.git
  ===> Testing: Config::TOML:ver<0.1.1>
  [Config::TOML] t/api/01-perl6.t ............................................. ok
  [Config::TOML] t/dumper/01-basic.t .......................................... ok
  [Config::TOML] t/exceptions/01-parser.t ..................................... ok
  [Config::TOML] t/exceptions/02-dumper.t ..................................... ok
  [Config::TOML] t/grammar-actions/01-primitives.t ............................ ok
  [Config::TOML] t/grammar-actions/02-arrays.t ................................ ok
  [Config::TOML] t/grammar-actions/03-inline-tables.t ......................... ok
  [Config::TOML] t/grammar-actions/04-document.t .............................. ok
  [Config::TOML] t/grammar/01-primitives.t .................................... ok
  [Config::TOML] t/grammar/02-arrays.t ........................................ ok
  [Config::TOML] t/grammar/03-inline-tables.t ................................. ok
  [Config::TOML] t/grammar/04-document.t ...................................... ok
  [Config::TOML] t/special-cases/01-table-unordered.t ......................... ok
  [Config::TOML] t/special-cases/02-arraytable-table-repeat.t ................. ok
  [Config::TOML] t/special-cases/03-txn.t ..................................... ok
  [Config::TOML] t/special-cases/04-string-literal-keys.t ..................... ok
  [Config::TOML] t/special-cases/05-empty-quoted-keypair-keys.t ............... ok
  [Config::TOML] t/special-cases/06-multiline-string-ws-remover-leading-ws.t .. ok
  [Config::TOML] t/special-cases/07-dotted-keys.t ............................. ok
  [Config::TOML] All tests successful.
  [Config::TOML] Files=19, Tests=68, 84 wallclock secs ( 0.23 usr  0.03 sys + 82.30 cusr  4.22 csys = 86.78 CPU)
  [Config::TOML] Result: PASS
  ===> Testing [OK] for Config::TOML:ver<0.1.1>
  ===> Installing: Config::TOML:ver<0.1.1>
  ===> Install [OK] for Config::TOML:ver<0.1.1>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Config::TOML
  ===> Found: Config::TOML:ver<0.1.1> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Config::TOML:ver<0.1.1> to /mnt/data/zef-data/tmp/1643559422.185777.3101.7764210961263/config-toml.git
  ===> Extraction [OK]: Config::TOML to /mnt/data/zef-data/tmp/config-toml.git
  ===> Testing: Config::TOML:ver<0.1.1>
  [Config::TOML] t/api/01-perl6.t ............................................. ok
  [Config::TOML] t/dumper/01-basic.t .......................................... ok
  [Config::TOML] t/exceptions/01-parser.t ..................................... ok
  [Config::TOML]         # Failed test 'right exception type (X::Config::TOML::Dumper::BadValue)'
  [Config::TOML]         # at SETTING::src/core.c/Exception.pm6 line 62
  [Config::TOML]         # Expected: X::Config::TOML::Dumper::BadValue
  [Config::TOML]         # Got:      X::Config::TOML::Dumper::BadArray
  [Config::TOML]         # Exception message: Sorry, invalid TOML array.
  [Config::TOML]         # 
  [Config::TOML]         # Got: $[Bool, Bool, Bool]
  [Config::TOML]         # You failed 1 test of 3
  [Config::TOML]     # Failed test 'Raise exception when array contains undefined values'
  [Config::TOML]     # at t/exceptions/02-dumper.t line 261
  [Config::TOML]     # You failed 1 test of 28
  [Config::TOML] # Failed test at t/exceptions/02-dumper.t line 135
  [Config::TOML] # You failed 1 test of 3
  [Config::TOML] t/exceptions/02-dumper.t ..................................... 
  [Config::TOML] Dubious, test returned 1 (wstat 256, 0x100)
  [Config::TOML] Failed 1/3 subtests 
  [Config::TOML] t/grammar-actions/01-primitives.t ............................ ok
  [Config::TOML] t/grammar-actions/02-arrays.t ................................ ok
  [Config::TOML] t/grammar-actions/03-inline-tables.t ......................... ok
  [Config::TOML] t/grammar-actions/04-document.t .............................. ok
  [Config::TOML] t/grammar/01-primitives.t .................................... ok
  [Config::TOML] t/grammar/02-arrays.t ........................................ ok
  [Config::TOML] t/grammar/03-inline-tables.t ................................. ok
  [Config::TOML] t/grammar/04-document.t ...................................... ok
  [Config::TOML] t/special-cases/01-table-unordered.t ......................... ok
  [Config::TOML] t/special-cases/02-arraytable-table-repeat.t ................. ok
  [Config::TOML] t/special-cases/03-txn.t ..................................... ok
  [Config::TOML] t/special-cases/04-string-literal-keys.t ..................... ok
  [Config::TOML] t/special-cases/05-empty-quoted-keypair-keys.t ............... ok
  [Config::TOML] t/special-cases/06-multiline-string-ws-remover-leading-ws.t .. ok
  [Config::TOML] t/special-cases/07-dotted-keys.t ............................. ok
  [Config::TOML] Test Summary Report
  [Config::TOML] -------------------
  [Config::TOML] t/exceptions/02-dumper.t                                   (Wstat: 256 Tests: 3 Failed: 1)
  [Config::TOML]   Failed test:  3
  [Config::TOML]   Non-zero exit status: 1
  [Config::TOML] Files=19, Tests=68, 47 wallclock secs ( 0.24 usr  0.02 sys + 47.70 cusr  1.78 csys = 49.74 CPU)
  [Config::TOML] Result: FAIL
  ===> Testing [FAIL]: Config::TOML:ver<0.1.1>
  [Config::TOML] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Config::TOML:ver<0.1.1>
  ===> Install [OK] for Config::TOML:ver<0.1.1>

  ```
  </details>
* [ ] [Data::Dump](https://modules.raku.org/dist/Data::Dump) – Fail, Bisected: [2486960](https://github.com/rakudo/rakudo/commit/2486960b70754117ddbb69271af506b05a85888a)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Data::Dump
  ===> Found: Data::Dump:ver<0.0.14>:auth<zef:tony-o> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: Data::Dump:ver<0.0.14>:auth<zef:tony-o> to /mnt/data/zef-data/tmp/1643557799.30228.3056.7233873724376/4fdb60b6821124e74c9cd87dc0f0aa0ca8c54005.tar.gz
  ===> Extraction [OK]: Data::Dump to /mnt/data/zef-data/tmp/4fdb60b6821124e74c9cd87dc0f0aa0ca8c54005.tar.gz
  ===> Testing: Data::Dump:ver<0.0.14>:auth<zef:tony-o>
  [Data::Dump] t/00-use.t ............. ok
  [Data::Dump] t/01-hash.t ............ ok
  [Data::Dump] t/02-obj.t ............. ok
  [Data::Dump] t/03-array.t ........... ok
  [Data::Dump] t/04-gist.t ............ ok
  [Data::Dump] t/05-skipmethods.t ..... ok
  [Data::Dump] t/06-match.t ........... ok
  [Data::Dump] t/07-obj-no-postfix.t .. ok
  [Data::Dump] t/08-override.t ........ ok
  [Data::Dump] All tests successful.
  [Data::Dump] Files=9, Tests=23, 12 wallclock secs ( 0.05 usr  0.01 sys + 11.93 cusr  0.73 csys = 12.72 CPU)
  [Data::Dump] Result: PASS
  ===> Testing [OK] for Data::Dump:ver<0.0.14>:auth<zef:tony-o>
  ===> Installing: Data::Dump:ver<0.0.14>:auth<zef:tony-o>
  ===> Install [OK] for Data::Dump:ver<0.0.14>:auth<zef:tony-o>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Data::Dump
  ===> Found: Data::Dump:ver<0.0.14>:auth<zef:tony-o> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: Data::Dump:ver<0.0.14>:auth<zef:tony-o> to /mnt/data/zef-data/tmp/1643557711.23587.8094.766682416898/4fdb60b6821124e74c9cd87dc0f0aa0ca8c54005.tar.gz
  ===> Extraction [OK]: Data::Dump to /mnt/data/zef-data/tmp/4fdb60b6821124e74c9cd87dc0f0aa0ca8c54005.tar.gz
  ===> Testing: Data::Dump:ver<0.0.14>:auth<zef:tony-o>
  [Data::Dump] t/00-use.t ............. ok
  [Data::Dump] t/01-hash.t ............ ok
  [Data::Dump] t/02-obj.t ............. ok
  [Data::Dump] t/03-array.t ........... ok
  [Data::Dump] t/04-gist.t ............ ok
  [Data::Dump] t/05-skipmethods.t ..... 
  [Data::Dump] Failed 2/3 subtests 
  [Data::Dump] t/06-match.t ........... ok
  [Data::Dump] t/07-obj-no-postfix.t .. 
  [Data::Dump] Failed 3/3 subtests 
  [Data::Dump] t/08-override.t ........ 
  [Data::Dump] Failed 3/3 subtests 
  [Data::Dump] Test Summary Report
  [Data::Dump] -------------------
  [Data::Dump] t/05-skipmethods.t   (Wstat: 139 Tests: 1 Failed: 0)
  [Data::Dump]   Non-zero wait status: 139
  [Data::Dump]   Parse errors: Bad plan.  You planned 3 tests but ran 1.
  [Data::Dump] t/07-obj-no-postfix.t (Wstat: 139 Tests: 0 Failed: 0)
  [Data::Dump]   Non-zero wait status: 139
  [Data::Dump]   Parse errors: Bad plan.  You planned 3 tests but ran 0.
  [Data::Dump] t/08-override.t      (Wstat: 139 Tests: 0 Failed: 0)
  [Data::Dump]   Non-zero wait status: 139
  [Data::Dump]   Parse errors: Bad plan.  You planned 3 tests but ran 0.
  [Data::Dump] Files=9, Tests=15, 12 wallclock secs ( 0.04 usr  0.01 sys + 10.02 cusr  0.99 csys = 11.06 CPU)
  [Data::Dump] Result: FAIL
  ===> Testing [FAIL]: Data::Dump:ver<0.0.14>:auth<zef:tony-o>
  [Data::Dump] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Data::Dump:ver<0.0.14>:auth<zef:tony-o>
  ===> Install [OK] for Data::Dump:ver<0.0.14>:auth<zef:tony-o>

  ```
  </details>
* [ ] [XDG::BaseDirectory](https://modules.raku.org/dist/XDG::BaseDirectory) – Fail, Bisected: [2486960](https://github.com/rakudo/rakudo/commit/2486960b70754117ddbb69271af506b05a85888a)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: XDG::BaseDirectory
  ===> Found: XDG::BaseDirectory:ver<0.0.12>:auth<github:jonathanstowe>:api<1.0> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: XDG::BaseDirectory:ver<0.0.12>:auth<github:jonathanstowe>:api<1.0> to /mnt/data/zef-data/tmp/1643560323.268476.2410.6100169020506/XDG-BaseDirectory-0.0.12.tar.gz
  ===> Extraction [OK]: XDG::BaseDirectory to /mnt/data/zef-data/tmp/XDG-BaseDirectory-0.0.12.tar.gz
  ===> Testing: XDG::BaseDirectory:ver<0.0.12>:auth<github:jonathanstowe>:api<1.0>
  [XDG::BaseDirectory] t/001-meta.t ........... ok
  [XDG::BaseDirectory] t/002-basic.t .......... ok
  [XDG::BaseDirectory] XDG_RUNTIME_DIR not set -falling back to insecure method
  [XDG::BaseDirectory]   in block  at /mnt/data/zef-data/tmp/XDG-BaseDirectory-0.0.12.tar.gz/XDG-BaseDirectory-0.0.12/lib/XDG/BaseDirectory.pm (XDG::BaseDirectory) line 152
  [XDG::BaseDirectory] t/003-basedirectory.t .. ok
  [XDG::BaseDirectory] XDG_RUNTIME_DIR not set -falling back to insecure method
  [XDG::BaseDirectory]   in block  at /mnt/data/zef-data/tmp/XDG-BaseDirectory-0.0.12.tar.gz/XDG-BaseDirectory-0.0.12/lib/XDG/BaseDirectory.pm (XDG::BaseDirectory) line 152
  [XDG::BaseDirectory] XDG_RUNTIME_DIR not set -falling back to insecure method
  [XDG::BaseDirectory]   in block  at /mnt/data/zef-data/tmp/XDG-BaseDirectory-0.0.12.tar.gz/XDG-BaseDirectory-0.0.12/lib/XDG/BaseDirectory.pm (XDG::BaseDirectory) line 152
  [XDG::BaseDirectory] t/004-terms.t .......... ok
  [XDG::BaseDirectory] t/006-terms-dynamic.t .. ok
  [XDG::BaseDirectory] All tests successful.
  [XDG::BaseDirectory] Files=5, Tests=51, 13 wallclock secs ( 0.03 usr  0.01 sys + 13.35 cusr  0.68 csys = 14.07 CPU)
  [XDG::BaseDirectory] Result: PASS
  ===> Testing [OK] for XDG::BaseDirectory:ver<0.0.12>:auth<github:jonathanstowe>:api<1.0>
  ===> Installing: XDG::BaseDirectory:ver<0.0.12>:auth<github:jonathanstowe>:api<1.0>
  ===> Install [OK] for XDG::BaseDirectory:ver<0.0.12>:auth<github:jonathanstowe>:api<1.0>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: XDG::BaseDirectory
  ===> Found: XDG::BaseDirectory:ver<0.0.12>:auth<github:jonathanstowe>:api<1.0> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: XDG::BaseDirectory:ver<0.0.12>:auth<github:jonathanstowe>:api<1.0> to /mnt/data/zef-data/tmp/1643560229.260519.7022.403905255613/XDG-BaseDirectory-0.0.12.tar.gz
  ===> Extraction [OK]: XDG::BaseDirectory to /mnt/data/zef-data/tmp/XDG-BaseDirectory-0.0.12.tar.gz
  ===> Testing: XDG::BaseDirectory:ver<0.0.12>:auth<github:jonathanstowe>:api<1.0>
  [XDG::BaseDirectory] t/001-meta.t ........... ok
  [XDG::BaseDirectory] t/002-basic.t .......... ok
  [XDG::BaseDirectory] XDG_RUNTIME_DIR not set -falling back to insecure method
  [XDG::BaseDirectory]   in block  at /mnt/data/zef-data/tmp/XDG-BaseDirectory-0.0.12.tar.gz/XDG-BaseDirectory-0.0.12/lib/XDG/BaseDirectory.pm (XDG::BaseDirectory) line 152
  [XDG::BaseDirectory] t/003-basedirectory.t .. 
  [XDG::BaseDirectory] All 25 subtests passed 
  [XDG::BaseDirectory] XDG_RUNTIME_DIR not set -falling back to insecure method
  [XDG::BaseDirectory]   in block  at /mnt/data/zef-data/tmp/XDG-BaseDirectory-0.0.12.tar.gz/XDG-BaseDirectory-0.0.12/lib/XDG/BaseDirectory.pm (XDG::BaseDirectory) line 152
  [XDG::BaseDirectory] XDG_RUNTIME_DIR not set -falling back to insecure method
  [XDG::BaseDirectory]   in block  at /mnt/data/zef-data/tmp/XDG-BaseDirectory-0.0.12.tar.gz/XDG-BaseDirectory-0.0.12/lib/XDG/BaseDirectory.pm (XDG::BaseDirectory) line 152
  [XDG::BaseDirectory] t/004-terms.t .......... ok
  [XDG::BaseDirectory] t/006-terms-dynamic.t .. ok
  [XDG::BaseDirectory] Test Summary Report
  [XDG::BaseDirectory] -------------------
  [XDG::BaseDirectory] t/003-basedirectory.t (Wstat: 139 Tests: 25 Failed: 0)
  [XDG::BaseDirectory]   Non-zero wait status: 139
  [XDG::BaseDirectory]   Parse errors: No plan found in TAP output
  [XDG::BaseDirectory] Files=5, Tests=39, 10 wallclock secs ( 0.03 usr  0.01 sys +  8.47 cusr  0.61 csys =  9.12 CPU)
  [XDG::BaseDirectory] Result: FAIL
  ===> Testing [FAIL]: XDG::BaseDirectory:ver<0.0.12>:auth<github:jonathanstowe>:api<1.0>
  [XDG::BaseDirectory] Failed to get passing tests, but continuing with --force-test
  ===> Installing: XDG::BaseDirectory:ver<0.0.12>:auth<github:jonathanstowe>:api<1.0>
  ===> Install [OK] for XDG::BaseDirectory:ver<0.0.12>:auth<github:jonathanstowe>:api<1.0>

  ```
  </details>
* [ ] [Physics::Constants](https://modules.raku.org/dist/Physics::Constants) – Fail, Bisected: [6b828fe](https://github.com/rakudo/rakudo/commit/6b828fe6159ad948aaac24035233ee697a9f72da)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Physics::Constants
  ===> Found: Physics::Constants:ver<1.0.1>:auth<zef:p6steve>:api<1> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: Physics::Constants:ver<1.0.1>:auth<zef:p6steve>:api<1> to /mnt/data/zef-data/tmp/1643564194.599872.5563.014837925168/405a353d80ecae0cc3f159c4a7fbeb29dcb08e74.tar.gz
  ===> Extraction [OK]: Physics::Constants to /mnt/data/zef-data/tmp/405a353d80ecae0cc3f159c4a7fbeb29dcb08e74.tar.gz
  ===> Testing: Physics::Constants:ver<1.0.1>:auth<zef:p6steve>:api<1>
  [Physics::Constants] t/01-tst.t ....... ok
  [Physics::Constants] t/99-testMETA.t .. ok
  [Physics::Constants] All tests successful.
  [Physics::Constants] Files=2, Tests=11, 28 wallclock secs ( 0.01 usr  0.00 sys + 33.60 cusr  1.01 csys = 34.62 CPU)
  [Physics::Constants] Result: PASS
  ===> Testing [OK] for Physics::Constants:ver<1.0.1>:auth<zef:p6steve>:api<1>
  ===> Installing: Physics::Constants:ver<1.0.1>:auth<zef:p6steve>:api<1>
  ===> Install [OK] for Physics::Constants:ver<1.0.1>:auth<zef:p6steve>:api<1>

  1 bin/ script [synopsis-constants.raku] installed to:
  /tmp/3jk6JHekqX/bin

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Physics::Constants
  ===> Found: Physics::Constants:ver<1.0.1>:auth<zef:p6steve>:api<1> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: Physics::Constants:ver<1.0.1>:auth<zef:p6steve>:api<1> to /mnt/data/zef-data/tmp/1643564158.597963.2568.282446875526/405a353d80ecae0cc3f159c4a7fbeb29dcb08e74.tar.gz
  ===> Extraction [OK]: Physics::Constants to /mnt/data/zef-data/tmp/405a353d80ecae0cc3f159c4a7fbeb29dcb08e74.tar.gz
  ===> Testing: Physics::Constants:ver<1.0.1>:auth<zef:p6steve>:api<1>
  [Physics::Constants] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/405a353d80ecae0cc3f159c4a7fbeb29dcb08e74.tar.gz/dist/t/01-tst.t
  [Physics::Constants] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Constants] at /mnt/data/zef-data/tmp/405a353d80ecae0cc3f159c4a7fbeb29dcb08e74.tar.gz/dist/t/01-tst.t:8
  [Physics::Constants] t/01-tst.t ....... 
  [Physics::Constants] Dubious, test returned 1 (wstat 256, 0x100)
  [Physics::Constants] No subtests run 
  [Physics::Constants] t/99-testMETA.t .. ok
  [Physics::Constants] Test Summary Report
  [Physics::Constants] -------------------
  [Physics::Constants] t/01-tst.t     (Wstat: 256 Tests: 0 Failed: 0)
  [Physics::Constants]   Non-zero exit status: 1
  [Physics::Constants]   Parse errors: No plan found in TAP output
  [Physics::Constants] Files=2, Tests=1,  2 wallclock secs ( 0.01 usr  0.00 sys +  3.14 cusr  0.23 csys =  3.38 CPU)
  [Physics::Constants] Result: FAIL
  ===> Testing [FAIL]: Physics::Constants:ver<1.0.1>:auth<zef:p6steve>:api<1>
  [Physics::Constants] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Physics::Constants:ver<1.0.1>:auth<zef:p6steve>:api<1>
  ===> Install [OK] for Physics::Constants:ver<1.0.1>:auth<zef:p6steve>:api<1>

  1 bin/ script [synopsis-constants.raku] installed to:
  /mnt/installed/Physics::Constants_1.0.1/bin

  ```
  </details>
* [ ] [Physics::Measure](https://modules.raku.org/dist/Physics::Measure) – Fail, Bisected: [6b828fe](https://github.com/rakudo/rakudo/commit/6b828fe6159ad948aaac24035233ee697a9f72da)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Physics::Measure
  ===> Found: Physics::Measure:ver<1.0.4>:auth<zef:p6steve>:api<1> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: Physics::Measure:ver<1.0.4>:auth<zef:p6steve>:api<1> to /mnt/data/zef-data/tmp/1643561382.368888.2903.5954512390426/048944d7badf4480579eb6d02735352eb0538d68.tar.gz
  ===> Extraction [OK]: Physics::Measure to /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz
  ===> Testing: Physics::Measure:ver<1.0.4>:auth<zef:p6steve>:api<1>
  [Physics::Measure] t/01-new.t ....... ok
  [Physics::Measure] t/02-asn.t ....... ok
  [Physics::Measure] t/03-add.t ....... ok
  [Physics::Measure] t/04-uni.t ....... ok
  [Physics::Measure] t/05-cvt.t ....... ok
  [Physics::Measure] t/06-com.t ....... ok
  [Physics::Measure] t/07-ugg.t ....... ok
  [Physics::Measure] t/08-syn.t ....... ok
  [Physics::Measure] t/09-cmp.t ....... ok
  [Physics::Measure] t/10-sap.t ....... ok
  [Physics::Measure] t/11-pwr.t ....... ok
  [Physics::Measure] t/12-uax.t ....... ok
  [Physics::Measure] t/13-nrm.t ....... ok
  [Physics::Measure] t/14-err.t ....... ok
  [Physics::Measure] t/99-testMETA.t .. ok
  [Physics::Measure] All tests successful.
  [Physics::Measure] Files=15, Tests=318, 224 wallclock secs ( 0.13 usr  0.01 sys + 230.01 cusr  3.56 csys = 233.71 CPU)
  [Physics::Measure] Result: PASS
  ===> Testing [OK] for Physics::Measure:ver<1.0.4>:auth<zef:p6steve>:api<1>
  ===> Installing: Physics::Measure:ver<1.0.4>:auth<zef:p6steve>:api<1>
  ===> Install [OK] for Physics::Measure:ver<1.0.4>:auth<zef:p6steve>:api<1>

  2 bin/ scripts [synopsis-1.raku synopsis-2.raku] installed to:
  /tmp/WzRM7_9MmI/bin

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Physics::Measure
  ===> Found: Physics::Measure:ver<1.0.4>:auth<zef:p6steve>:api<1> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: Physics::Measure:ver<1.0.4>:auth<zef:p6steve>:api<1> to /mnt/data/zef-data/tmp/1643561222.354563.4162.523891373609/048944d7badf4480579eb6d02735352eb0538d68.tar.gz
  ===> Extraction [OK]: Physics::Measure to /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz
  ===> Testing: Physics::Measure:ver<1.0.4>:auth<zef:p6steve>:api<1>
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in block <unit> at t/01-new.t line 23
  [Physics::Measure] # You planned 21 tests, but ran 5
  [Physics::Measure] t/01-new.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 16/21 subtests 
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in sub prefix:<♎️> at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 562
  [Physics::Measure]   in block <unit> at t/02-asn.t line 17
  [Physics::Measure] # You planned 11 tests, but ran 3
  [Physics::Measure] t/02-asn.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 8/11 subtests 
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in sub prefix:<♎️> at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 562
  [Physics::Measure]   in block <unit> at t/03-add.t line 14
  [Physics::Measure] t/03-add.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 26/26 subtests 
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in sub prefix:<♎️> at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 562
  [Physics::Measure]   in block <unit> at t/04-uni.t line 31
  [Physics::Measure] # You planned 37 tests, but ran 7
  [Physics::Measure] t/04-uni.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 30/37 subtests 
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in sub prefix:<♎️> at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 562
  [Physics::Measure]   in block <unit> at t/05-cvt.t line 13
  [Physics::Measure] t/05-cvt.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 52/52 subtests 
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in sub prefix:<♎️> at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 562
  [Physics::Measure]   in block <unit> at t/06-com.t line 12
  [Physics::Measure] t/06-com.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 37/37 subtests 
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in sub prefix:<♎️> at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 562
  [Physics::Measure]   in block <unit> at t/07-ugg.t line 10
  [Physics::Measure] t/07-ugg.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 39/39 subtests 
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in sub prefix:<♎️> at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 562
  [Physics::Measure]   in block <unit> at t/08-syn.t line 13
  [Physics::Measure] t/08-syn.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 12/12 subtests 
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in sub prefix:<♎️> at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 562
  [Physics::Measure]   in block <unit> at t/09-cmp.t line 10
  [Physics::Measure] t/09-cmp.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 14/14 subtests 
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in sub prefix:<♎️> at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 562
  [Physics::Measure]   in block <unit> at t/10-sap.t line 10
  [Physics::Measure] t/10-sap.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 19/19 subtests 
  [Physics::Measure] t/11-pwr.t ....... ok
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in sub prefix:<♎️> at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 562
  [Physics::Measure]   in block <unit> at t/12-uax.t line 47
  [Physics::Measure] # You planned 22 tests, but ran 17
  [Physics::Measure] t/12-uax.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 5/22 subtests 
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in sub prefix:<♎️> at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 562
  [Physics::Measure]   in block <unit> at t/13-nrm.t line 26
  [Physics::Measure] # You planned 6 tests, but ran 3
  [Physics::Measure] t/13-nrm.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 3/6 subtests 
  [Physics::Measure] Type check failed in assignment to $!error; expected Physics::Error::Error but got Bool (Bool::False)
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 54
  [Physics::Measure]   in method new at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 66
  [Physics::Measure]   in sub prefix:<♎️> at /mnt/data/zef-data/tmp/048944d7badf4480579eb6d02735352eb0538d68.tar.gz/dist/lib/Physics/Measure.rakumod (Physics::Measure) line 562
  [Physics::Measure]   in block <unit> at t/14-err.t line 53
  [Physics::Measure] # You planned 16 tests, but ran 2
  [Physics::Measure] t/14-err.t ....... 
  [Physics::Measure] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Physics::Measure] Failed 14/16 subtests 
  [Physics::Measure] t/99-testMETA.t .. ok
  [Physics::Measure] Test Summary Report
  [Physics::Measure] -------------------
  [Physics::Measure] t/01-new.t     (Wstat: 65280 Tests: 5 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 21 tests but ran 5.
  [Physics::Measure] t/02-asn.t     (Wstat: 65280 Tests: 3 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 11 tests but ran 3.
  [Physics::Measure] t/03-add.t     (Wstat: 65280 Tests: 0 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 26 tests but ran 0.
  [Physics::Measure] t/04-uni.t     (Wstat: 65280 Tests: 7 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 37 tests but ran 7.
  [Physics::Measure] t/05-cvt.t     (Wstat: 65280 Tests: 0 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 52 tests but ran 0.
  [Physics::Measure] t/06-com.t     (Wstat: 65280 Tests: 0 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 37 tests but ran 0.
  [Physics::Measure] t/07-ugg.t     (Wstat: 65280 Tests: 0 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 39 tests but ran 0.
  [Physics::Measure] t/08-syn.t     (Wstat: 65280 Tests: 0 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 12 tests but ran 0.
  [Physics::Measure] t/09-cmp.t     (Wstat: 65280 Tests: 0 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 14 tests but ran 0.
  [Physics::Measure] t/10-sap.t     (Wstat: 65280 Tests: 0 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 19 tests but ran 0.
  [Physics::Measure] t/12-uax.t     (Wstat: 65280 Tests: 17 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 22 tests but ran 17.
  [Physics::Measure] t/13-nrm.t     (Wstat: 65280 Tests: 3 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 6 tests but ran 3.
  [Physics::Measure] t/14-err.t     (Wstat: 65280 Tests: 2 Failed: 0)
  [Physics::Measure]   Non-zero exit status: 255
  [Physics::Measure]   Parse errors: Bad plan.  You planned 16 tests but ran 2.
  [Physics::Measure] Files=15, Tests=43, 83 wallclock secs ( 0.05 usr  0.03 sys + 89.15 cusr  1.39 csys = 90.62 CPU)
  [Physics::Measure] Result: FAIL
  ===> Testing [FAIL]: Physics::Measure:ver<1.0.4>:auth<zef:p6steve>:api<1>
  [Physics::Measure] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Physics::Measure:ver<1.0.4>:auth<zef:p6steve>:api<1>
  ===> Install [OK] for Physics::Measure:ver<1.0.4>:auth<zef:p6steve>:api<1>

  2 bin/ scripts [synopsis-2.raku synopsis-1.raku] installed to:
  /mnt/installed/Physics::Measure_1.0.5/bin

  ```
  </details>
* [ ] [HTML::Canvas::To::PDF](https://modules.raku.org/dist/HTML::Canvas::To::PDF) – Fail, Bisected: [fb909ef](https://github.com/rakudo/rakudo/commit/fb909efcee6dac44d66aba7da0f56713e4ca96f0)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: HTML::Canvas::To::PDF
  ===> Found: HTML::Canvas::To::PDF:ver<0.0.8>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: HTML::Canvas::To::PDF:ver<0.0.8>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643573943.816519.549.1982084320634/HTML-Canvas-To-PDF-0.0.8.tar.gz
  ===> Extraction [OK]: HTML::Canvas::To::PDF to /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz
  ===> Testing: HTML::Canvas::To::PDF:ver<0.0.8>:auth<cpan:WARRINGD>
  [HTML::Canvas::To::PDF] t/00-readme.t ............... ok
  [HTML::Canvas::To::PDF] t/direction.t ............... ok
  [HTML::Canvas::To::PDF] t/path-2d.t ................. ok
  [HTML::Canvas::To::PDF] t/render-pdf-basic.t ........ ok
  [HTML::Canvas::To::PDF] t/render-pdf-test-sheets.t .. ok
  [HTML::Canvas::To::PDF] t/transforms.t .............. ok
  [HTML::Canvas::To::PDF] All tests successful.
  [HTML::Canvas::To::PDF] Files=6, Tests=38, 236 wallclock secs ( 0.03 usr  0.00 sys + 318.43 cusr 32.68 csys = 351.14 CPU)
  [HTML::Canvas::To::PDF] Result: PASS
  ===> Testing [OK] for HTML::Canvas::To::PDF:ver<0.0.8>:auth<cpan:WARRINGD>
  ===> Installing: HTML::Canvas::To::PDF:ver<0.0.8>:auth<cpan:WARRINGD>
  ===> Install [OK] for HTML::Canvas::To::PDF:ver<0.0.8>:auth<cpan:WARRINGD>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: HTML::Canvas::To::PDF
  ===> Found: HTML::Canvas::To::PDF:ver<0.0.8>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: HTML::Canvas::To::PDF:ver<0.0.8>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643573847.815026.1167.6910085885406/HTML-Canvas-To-PDF-0.0.8.tar.gz
  ===> Extraction [OK]: HTML::Canvas::To::PDF to /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz
  ===> Testing: HTML::Canvas::To::PDF:ver<0.0.8>:auth<cpan:WARRINGD>
  [HTML::Canvas::To::PDF] # Failed test 'code sample'
  [HTML::Canvas::To::PDF] # at t/00-readme.t line 21
  [HTML::Canvas::To::PDF] # ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF)
  [HTML::Canvas::To::PDF] # ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  [HTML::Canvas::To::PDF] # ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [HTML::Canvas::To::PDF] # ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas::To::PDF] # ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas::To::PDF] # Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas::To::PDF] # at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas::To::PDF] # 
  [HTML::Canvas::To::PDF] # at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas::To::PDF] # 
  [HTML::Canvas::To::PDF] # at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [HTML::Canvas::To::PDF] # 
  [HTML::Canvas::To::PDF] # at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6
  [HTML::Canvas::To::PDF] # 
  [HTML::Canvas::To::PDF] # at /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF):40
  [HTML::Canvas::To::PDF] # 
  [HTML::Canvas::To::PDF] eval error: use v6;
  [HTML::Canvas::To::PDF] # Finish an existing PDF. Add a background color and page numbers
  [HTML::Canvas::To::PDF] use PDF::Lite;
  [HTML::Canvas::To::PDF] use PDF::Content;
  [HTML::Canvas::To::PDF] use PDF::Content::Page;
  [HTML::Canvas::To::PDF] use HTML::Canvas::To::PDF;
  [HTML::Canvas::To::PDF] # render to a PDF page
  [HTML::Canvas::To::PDF] my PDF::Lite $pdf .= open: "examples/render-pdf-test-sheets.pdf";
  [HTML::Canvas::To::PDF] # use a cache for shared resources such as fonts and images.
  [HTML::Canvas::To::PDF] # for faster production and smaller multi-page PDF files
  [HTML::Canvas::To::PDF] my HTML::Canvas::To::PDF::Cache $cache .= new;
  [HTML::Canvas::To::PDF] my UInt $pages = $pdf.page-count;
  [HTML::Canvas::To::PDF] for 1 .. $pages -> $page-num {
  [HTML::Canvas::To::PDF]     my PDF::Content::Page $page = $pdf.page($page-num);
  [HTML::Canvas::To::PDF]     my PDF::Content $gfx = $page.pre-gfx;
  [HTML::Canvas::To::PDF]     $gfx.html-canvas: :$cache, -> \ctx {
  [HTML::Canvas::To::PDF]         ctx.fillStyle = "rgba(0, 0, 200, 0.2)";
  [HTML::Canvas::To::PDF]         ctx.fillRect(10, 25, $page.width - 20, $page.height - 45);
  [HTML::Canvas::To::PDF]         ctx.font = "12px Arial";
  [HTML::Canvas::To::PDF]         ctx.fillStyle = "rgba(50, 50, 200, 0.8)";
  [HTML::Canvas::To::PDF]         ctx.fillText("Page $page-num/$pages", 550, 15);
  [HTML::Canvas::To::PDF]     }
  [HTML::Canvas::To::PDF] }
  [HTML::Canvas::To::PDF] $pdf.save-as: "examples/demo.pdf";
  [HTML::Canvas::To::PDF]   in block  at t/00-readme.t line 21
  [HTML::Canvas::To::PDF]   in block <unit> at t/00-readme.t line 14
  [HTML::Canvas::To::PDF] # You failed 1 test of 1
  [HTML::Canvas::To::PDF] t/00-readme.t ............... 
  [HTML::Canvas::To::PDF] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas::To::PDF] Failed 1/1 subtests 
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/t/direction.t
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas::To::PDF] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [HTML::Canvas::To::PDF] at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6
  [HTML::Canvas::To::PDF] at /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF):40
  [HTML::Canvas::To::PDF] at /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/t/direction.t:6
  [HTML::Canvas::To::PDF] t/direction.t ............... 
  [HTML::Canvas::To::PDF] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas::To::PDF] No subtests run 
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/t/path-2d.t
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas::To::PDF] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [HTML::Canvas::To::PDF] at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6
  [HTML::Canvas::To::PDF] at /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF):40
  [HTML::Canvas::To::PDF] at /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/t/path-2d.t:7
  [HTML::Canvas::To::PDF] t/path-2d.t ................. 
  [HTML::Canvas::To::PDF] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas::To::PDF] No subtests run 
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/t/render-pdf-basic.t
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas::To::PDF] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [HTML::Canvas::To::PDF] at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6
  [HTML::Canvas::To::PDF] at /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF):40
  [HTML::Canvas::To::PDF] at /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/t/render-pdf-basic.t:7
  [HTML::Canvas::To::PDF] t/render-pdf-basic.t ........ 
  [HTML::Canvas::To::PDF] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas::To::PDF] No subtests run 
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/t/render-pdf-test-sheets.t
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas::To::PDF] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [HTML::Canvas::To::PDF] at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6
  [HTML::Canvas::To::PDF] at /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF):40
  [HTML::Canvas::To::PDF] at /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/t/render-pdf-test-sheets.t:8
  [HTML::Canvas::To::PDF] t/render-pdf-test-sheets.t .. 
  [HTML::Canvas::To::PDF] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas::To::PDF] No subtests run 
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/t/transforms.t
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HTML::Canvas::To::PDF] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HTML::Canvas::To::PDF] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HTML::Canvas::To::PDF] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [HTML::Canvas::To::PDF] at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6
  [HTML::Canvas::To::PDF] at /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/lib/HTML/Canvas/To/PDF.rakumod (HTML::Canvas::To::PDF):40
  [HTML::Canvas::To::PDF] at /mnt/data/zef-data/tmp/HTML-Canvas-To-PDF-0.0.8.tar.gz/HTML-Canvas-To-PDF-0.0.8/t/transforms.t:7
  [HTML::Canvas::To::PDF] t/transforms.t .............. 
  [HTML::Canvas::To::PDF] Dubious, test returned 1 (wstat 256, 0x100)
  [HTML::Canvas::To::PDF] No subtests run 
  [HTML::Canvas::To::PDF] Test Summary Report
  [HTML::Canvas::To::PDF] -------------------
  [HTML::Canvas::To::PDF] t/00-readme.t             (Wstat: 256 Tests: 1 Failed: 1)
  [HTML::Canvas::To::PDF]   Failed test:  1
  [HTML::Canvas::To::PDF]   Non-zero exit status: 1
  [HTML::Canvas::To::PDF] t/direction.t             (Wstat: 256 Tests: 0 Failed: 0)
  [HTML::Canvas::To::PDF]   Non-zero exit status: 1
  [HTML::Canvas::To::PDF]   Parse errors: No plan found in TAP output
  [HTML::Canvas::To::PDF] t/path-2d.t               (Wstat: 256 Tests: 0 Failed: 0)
  [HTML::Canvas::To::PDF]   Non-zero exit status: 1
  [HTML::Canvas::To::PDF]   Parse errors: No plan found in TAP output
  [HTML::Canvas::To::PDF] t/render-pdf-basic.t      (Wstat: 256 Tests: 0 Failed: 0)
  [HTML::Canvas::To::PDF]   Non-zero exit status: 1
  [HTML::Canvas::To::PDF]   Parse errors: No plan found in TAP output
  [HTML::Canvas::To::PDF] t/render-pdf-test-sheets.t (Wstat: 256 Tests: 0 Failed: 0)
  [HTML::Canvas::To::PDF]   Non-zero exit status: 1
  ===SORRY!=== Error while compiling /mnt/installed/HTML::Canvas::To::PDF_0.0.8/sources/8701C6742E7EE541485CFA58AD450E3EA11DBAFC (HTML::Canvas::To::PDF)
  ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2

  at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11

  at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5

  at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6

  at /mnt/installed/HTML::Canvas::To::PDF_0.0.8/sources/8701C6742E7EE541485CFA58AD450E3EA11DBAFC (HTML::Canvas::To::PDF):40

  [HTML::Canvas::To::PDF]   Parse errors: No plan found in TAP output
  [HTML::Canvas::To::PDF] t/transforms.t            (Wstat: 256 Tests: 0 Failed: 0)
  [HTML::Canvas::To::PDF]   Non-zero exit status: 1
  [HTML::Canvas::To::PDF]   Parse errors: No plan found in TAP output
  [HTML::Canvas::To::PDF] Files=6, Tests=1, 54 wallclock secs ( 0.02 usr  0.01 sys + 71.18 cusr  2.73 csys = 73.94 CPU)
  [HTML::Canvas::To::PDF] Result: FAIL
  ===> Testing [FAIL]: HTML::Canvas::To::PDF:ver<0.0.8>:auth<cpan:WARRINGD>
  [HTML::Canvas::To::PDF] Failed to get passing tests, but continuing with --force-test
  ===> Installing: HTML::Canvas::To::PDF:ver<0.0.8>:auth<cpan:WARRINGD>
  ===> Install [FAIL] for HTML::Canvas::To::PDF:ver<0.0.8>:auth<cpan:WARRINGD>: ===SORRY!=== Error while compiling /mnt/installed/HTML::Canvas::To::PDF_0.0.8/sources/8701C6742E7EE541485CFA58AD450E3EA11DBAFC (HTML::Canvas::To::PDF)
  ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2

  at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11

  at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5

  at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6

  at /mnt/installed/HTML::Canvas::To::PDF_0.0.8/sources/8701C6742E7EE541485CFA58AD450E3EA11DBAFC (HTML::Canvas::To::PDF):40


  ```
  </details>
* [ ] [PDF::Font::Loader](https://modules.raku.org/dist/PDF::Font::Loader) – Fail, Bisected: [fb909ef](https://github.com/rakudo/rakudo/commit/fb909efcee6dac44d66aba7da0f56713e4ca96f0)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: PDF::Font::Loader
  ===> Found: PDF::Font::Loader:ver<0.6.0>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: PDF::Font::Loader:ver<0.6.0>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643570854.759638.6459.229008564123/PDF-Font-Loader-0.6.0.tar.gz
  ===> Extraction [OK]: PDF::Font::Loader to /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz
  ===> Testing: PDF::Font::Loader:ver<0.6.0>:auth<cpan:WARRINGD>
  [PDF::Font::Loader] t/cmap-fixed.t ............... ok
  [PDF::Font::Loader] t/cmap-utf16.t ............... ok
  [PDF::Font::Loader] t/cmap-utf32.t ............... ok
  [PDF::Font::Loader] t/cmap-utf8.t ................ ok
  [PDF::Font::Loader] t/cmap-variable.t ............ ok
  [PDF::Font::Loader] t/fontobj.t .................. ok
  [PDF::Font::Loader] t/load-font.t ................ ok
  [PDF::Font::Loader] t/pdf-text-align.t ........... ok
  [PDF::Font::Loader] t/reuse-cid.t ................ ok
  [PDF::Font::Loader] t/reuse-type1.t .............. ok
  [PDF::Font::Loader] t/reuse-unembedded.t ......... ok
  [PDF::Font::Loader] t/subset.t ................... ok
  [PDF::Font::Loader] t/type1-add-encoding.t ....... ok
  [PDF::Font::Loader] t/type1-encoding.t ........... ok
  [PDF::Font::Loader] t/type1-encoding_issue#12.t .. ok
  [PDF::Font::Loader] t/type1-stream.t ............. ok
  [PDF::Font::Loader] t/type1.t .................... ok
  [PDF::Font::Loader] loading font: courier -> /usr/share/fonts/truetype/liberation/LiberationMono-Regular.ttf
  [PDF::Font::Loader] t/type3-basic.t .............. ok
  [PDF::Font::Loader] All tests successful.
  [PDF::Font::Loader] Files=18, Tests=137, 115 wallclock secs ( 0.04 usr  0.03 sys + 169.92 cusr 10.92 csys = 180.91 CPU)
  [PDF::Font::Loader] Result: PASS
  ===> Testing [OK] for PDF::Font::Loader:ver<0.6.0>:auth<cpan:WARRINGD>
  ===> Installing: PDF::Font::Loader:ver<0.6.0>:auth<cpan:WARRINGD>
  ===> Install [OK] for PDF::Font::Loader:ver<0.6.0>:auth<cpan:WARRINGD>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: PDF::Font::Loader
  ===> Found: PDF::Font::Loader:ver<0.6.0>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: PDF::Font::Loader:ver<0.6.0>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643570762.757704.1810.3002823727932/PDF-Font-Loader-0.6.0.tar.gz
  ===> Extraction [OK]: PDF::Font::Loader to /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz
  ===> Testing: PDF::Font::Loader:ver<0.6.0>:auth<cpan:WARRINGD>
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/cmap-fixed.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader/Enc/CMap.rakumod (PDF::Font::Loader::Enc::CMap)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader/Enc/Glyphic.rakumod (PDF::Font::Loader::Enc::Glyphic)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader/Enc/Glyphic.rakumod (PDF::Font::Loader::Enc::Glyphic):7
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader/Enc/CMap.rakumod (PDF::Font::Loader::Enc::CMap):8
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/cmap-fixed.t:7
  [PDF::Font::Loader] t/cmap-fixed.t ............... 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/cmap-utf16.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/cmap-utf16.t:6
  [PDF::Font::Loader] t/cmap-utf16.t ............... 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/cmap-utf32.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/cmap-utf32.t:6
  [PDF::Font::Loader] t/cmap-utf32.t ............... 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/cmap-utf8.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/cmap-utf8.t:6
  [PDF::Font::Loader] t/cmap-utf8.t ................ 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/cmap-variable.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/cmap-variable.t:5
  [PDF::Font::Loader] t/cmap-variable.t ............ 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/fontobj.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/fontobj.t:2
  [PDF::Font::Loader] t/fontobj.t .................. 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/load-font.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/load-font.t:5
  [PDF::Font::Loader] t/load-font.t ................ 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/pdf-text-align.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/pdf-text-align.t:7
  [PDF::Font::Loader] t/pdf-text-align.t ........... 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/reuse-cid.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/reuse-cid.t:4
  [PDF::Font::Loader] t/reuse-cid.t ................ 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/reuse-type1.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/reuse-type1.t:5
  [PDF::Font::Loader] t/reuse-type1.t .............. 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/reuse-unembedded.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/reuse-unembedded.t:5
  [PDF::Font::Loader] t/reuse-unembedded.t ......... 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/subset.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/subset.t:5
  [PDF::Font::Loader] t/subset.t ................... 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/type1-add-encoding.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/type1-add-encoding.t:3
  [PDF::Font::Loader] t/type1-add-encoding.t ....... 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/type1-encoding.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/type1-encoding.t:5
  [PDF::Font::Loader] t/type1-encoding.t ........... 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/type1-encoding_issue#12.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/type1-encoding_issue#12.t:6
  [PDF::Font::Loader] t/type1-encoding_issue#12.t .. 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/type1-stream.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/type1-stream.t:2
  [PDF::Font::Loader] t/type1-stream.t ............. 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/type1.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/type1.t:2
  [PDF::Font::Loader] t/type1.t .................... 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/type3-basic.t
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/lib/PDF/Font/Loader.rakumod (PDF::Font::Loader):6
  [PDF::Font::Loader] at /mnt/data/zef-data/tmp/PDF-Font-Loader-0.6.0.tar.gz/PDF-Font-Loader-0.6.0/t/type3-basic.t:5
  [PDF::Font::Loader] t/type3-basic.t .............. 
  [PDF::Font::Loader] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader] No subtests run 
  [PDF::Font::Loader] Test Summary Report
  [PDF::Font::Loader] -------------------
  [PDF::Font::Loader] t/cmap-fixed.t             (Wstat: 256 Tests: 0 Failed: 0)
  ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2

  at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11

  at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5

  at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6

  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/cmap-utf16.t             (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/cmap-utf32.t             (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/cmap-utf8.t              (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/cmap-variable.t          (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/fontobj.t                (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/load-font.t              (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/pdf-text-align.t         (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/reuse-cid.t              (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/reuse-type1.t            (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/reuse-unembedded.t       (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/subset.t                 (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/type1-add-encoding.t     (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/type1-encoding.t         (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/type1-encoding_issue#12.t (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/type1-stream.t           (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/type1.t                  (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] t/type3-basic.t            (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader]   Non-zero exit status: 1
  [PDF::Font::Loader]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader] Files=18, Tests=0, 56 wallclock secs ( 0.04 usr  0.01 sys + 83.99 cusr  5.36 csys = 89.40 CPU)
  [PDF::Font::Loader] Result: FAIL
  ===> Testing [FAIL]: PDF::Font::Loader:ver<0.6.0>:auth<cpan:WARRINGD>
  [PDF::Font::Loader] Failed to get passing tests, but continuing with --force-test
  ===> Installing: PDF::Font::Loader:ver<0.6.0>:auth<cpan:WARRINGD>
  ===> Install [FAIL] for PDF::Font::Loader:ver<0.6.0>:auth<cpan:WARRINGD>: ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2

  at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11

  at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5

  at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6


  ```
  </details>
* [ ] [CSS](https://modules.raku.org/dist/CSS) – Fail, Bisected: [abfb9f8](https://github.com/rakudo/rakudo/commit/abfb9f861d457c4c9a6e6a2cd3b5fba1912790e7)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: CSS
  ===> Found: CSS:ver<0.0.28>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: CSS:ver<0.0.28>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643567457.705443.8559.820669431881/CSS-0.0.28.tar.gz
  ===> Extraction [OK]: CSS to /mnt/data/zef-data/tmp/CSS-0.0.28.tar.gz
  ===> Testing: CSS:ver<0.0.28>:auth<cpan:WARRINGD>
  [CSS] t/css-basic.t ............. ok
  [CSS] t/import.t ................ ok
  [CSS] t/link-status.t ........... ok
  [CSS] t/link.t .................. ok
  [CSS] t/selector-specificity.t .. ok
  [CSS] t/tag-set-pango.t ......... ok
  [CSS] t/tag-set-pdf.t ........... ok
  [CSS] t/tag-set-xhtml.t ......... ok
  [CSS] All tests successful.
  [CSS] Files=8, Tests=85, 157 wallclock secs ( 0.03 usr  0.01 sys + 213.30 cusr 14.05 csys = 227.39 CPU)
  [CSS] Result: PASS
  ===> Testing [OK] for CSS:ver<0.0.28>:auth<cpan:WARRINGD>
  ===> Installing: CSS:ver<0.0.28>:auth<cpan:WARRINGD>
  ===> Install [OK] for CSS:ver<0.0.28>:auth<cpan:WARRINGD>

  1 bin/ script [css-inliner.raku] installed to:
  /tmp/RCIyUBNfyU/bin

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: CSS
  ===> Found: CSS:ver<0.0.28>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: CSS:ver<0.0.28>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643567388.704426.8241.173818923007/CSS-0.0.28.tar.gz
  ===> Extraction [OK]: CSS to /mnt/data/zef-data/tmp/CSS-0.0.28.tar.gz
  ===> Testing: CSS:ver<0.0.28>:auth<cpan:WARRINGD>
  [CSS] unable to handle format struct: {:format(:string("opentype"))}
  [CSS]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 412
  [CSS]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 408
  [CSS]   in method write-expr at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 147
  [CSS]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 414
  [CSS]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 408
  [CSS]   in method write-expr at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 147
  [CSS]   in method write-property at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 270
  [CSS]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 389
  [CSS]   in method write-indented at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 426
  [CSS]   in method write-declaration-list at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 118
  [CSS]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 389
  [CSS]   in method write at /mnt/installed/CSS::Properties_0.7.8/sources/6E30F7A89532E63A003D02E00E6E38C100BE0BED (CSS::Properties) line 716
  [CSS]   in block <unit> at t/css-basic.t line 53
  [CSS] # You planned 17 tests, but ran 9
  [CSS] t/css-basic.t ............. 
  [CSS] Dubious, test returned 255 (wstat 65280, 0xff00)
  [CSS] Failed 8/17 subtests 
  [CSS] t/import.t ................ ok
  [CSS] t/link-status.t ........... ok
  [CSS] t/link.t .................. ok
  [CSS] t/selector-specificity.t .. ok
  [CSS] t/tag-set-pango.t ......... ok
  [CSS] t/tag-set-pdf.t ........... ok
  [CSS] t/tag-set-xhtml.t ......... ok
  [CSS] Test Summary Report
  [CSS] -------------------
  [CSS] t/css-basic.t           (Wstat: 65280 Tests: 9 Failed: 0)
  [CSS]   Non-zero exit status: 255
  [CSS]   Parse errors: Bad plan.  You planned 17 tests but ran 9.
  [CSS] Files=8, Tests=77, 30 wallclock secs ( 0.03 usr  0.01 sys + 38.41 cusr  1.45 csys = 39.90 CPU)
  [CSS] Result: FAIL
  ===> Testing [FAIL]: CSS:ver<0.0.28>:auth<cpan:WARRINGD>
  [CSS] Failed to get passing tests, but continuing with --force-test
  ===> Installing: CSS:ver<0.0.28>:auth<cpan:WARRINGD>
  ===> Install [OK] for CSS:ver<0.0.28>:auth<cpan:WARRINGD>

  1 bin/ script [css-inliner.raku] installed to:
  /mnt/installed/CSS_0.0.28/bin

  ```
  </details>
* [ ] [CSS::Properties](https://modules.raku.org/dist/CSS::Properties) – Fail, Bisected: [abfb9f8](https://github.com/rakudo/rakudo/commit/abfb9f861d457c4c9a6e6a2cd3b5fba1912790e7)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: CSS::Properties
  ===> Found: CSS::Properties:ver<0.7.8>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: CSS::Properties:ver<0.7.8>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643563103.524734.9023.376219514623/CSS-Properties-0.7.8.tar.gz
  ===> Extraction [OK]: CSS::Properties to /mnt/data/zef-data/tmp/CSS-Properties-0.7.8.tar.gz
  ===> Testing: CSS::Properties:ver<0.7.8>:auth<cpan:WARRINGD>
  [CSS::Properties] t/00-readme.t .......... ok
  [CSS::Properties] t/01-property-basic.t .. ok
  [CSS::Properties] t/02-style-basic.t ..... ok
  [CSS::Properties] t/ast.t ................ ok
  [CSS::Properties] t/at-font-face.t ....... ok
  [CSS::Properties] t/box-fonts.t .......... ok
  [CSS::Properties] t/box-measure.t ........ ok
  [CSS::Properties] t/box.t ................ ok
  [CSS::Properties] t/colors.t ............. ok
  [CSS::Properties] t/css-fonts.t .......... ok
  [CSS::Properties] t/declarations.t ....... ok
  [CSS::Properties] t/extend.t ............. ok
  [CSS::Properties] t/important.t .......... ok
  [CSS::Properties] t/inherit.t ............ ok
  [CSS::Properties] t/measure.t ............ ok
  [CSS::Properties] t/modules.t ............ ok
  [CSS::Properties] t/optimize.t ........... ok
  [CSS::Properties] t/page-box.t ........... ok
  [CSS::Properties] t/units.t .............. ok
  [CSS::Properties] t/write.t .............. ok
  [CSS::Properties] All tests successful.
  [CSS::Properties] Files=20, Tests=345, 104 wallclock secs ( 0.11 usr  0.03 sys + 147.80 cusr  8.71 csys = 156.65 CPU)
  [CSS::Properties] Result: PASS
  ===> Testing [OK] for CSS::Properties:ver<0.7.8>:auth<cpan:WARRINGD>
  ===> Installing: CSS::Properties:ver<0.7.8>:auth<cpan:WARRINGD>
  ===> Install [OK] for CSS::Properties:ver<0.7.8>:auth<cpan:WARRINGD>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: CSS::Properties
  ===> Found: CSS::Properties:ver<0.7.8>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: CSS::Properties:ver<0.7.8>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643562922.507301.3568.4139622021225/CSS-Properties-0.7.8.tar.gz
  ===> Extraction [OK]: CSS::Properties to /mnt/data/zef-data/tmp/CSS-Properties-0.7.8.tar.gz
  ===> Testing: CSS::Properties:ver<0.7.8>:auth<cpan:WARRINGD>
  [CSS::Properties] t/00-readme.t .......... ok
  [CSS::Properties] t/01-property-basic.t .. ok
  [CSS::Properties] # Failed test at t/02-style-basic.t line 30
  [CSS::Properties] # expected: 'background:0 50%;'
  [CSS::Properties] #      got: ''
  [CSS::Properties] # Failed test at t/02-style-basic.t line 33
  [CSS::Properties] # expected: 'border-left:solid; border-right:solid; border-top:solid;'
  [CSS::Properties] #      got: ''
  [CSS::Properties] # Failed test at t/02-style-basic.t line 34
  [CSS::Properties] # expected: 'border-style:solid solid none;'
  [CSS::Properties] #      got: 'border:solid;'
  [CSS::Properties] # You failed 3 tests of 15
  [CSS::Properties] t/02-style-basic.t ..... 
  [CSS::Properties] Dubious, test returned 3 (wstat 768, 0x300)
  [CSS::Properties] Failed 3/15 subtests 
  [CSS::Properties] t/ast.t ................ ok
  [CSS::Properties] unable to handle local struct: {:local(:ident("Gentium"))}
  [CSS::Properties]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 412
  [CSS::Properties]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 408
  [CSS::Properties]   in method write-expr at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 147
  [CSS::Properties]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 414
  [CSS::Properties]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 408
  [CSS::Properties]   in method write-expr at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 147
  [CSS::Properties]   in method write-property at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 270
  [CSS::Properties]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 389
  [CSS::Properties]   in method write-indented at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 426
  [CSS::Properties]   in method write-declaration-list at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 118
  [CSS::Properties]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 389
  [CSS::Properties]   in method write at /mnt/data/zef-data/tmp/CSS-Properties-0.7.8.tar.gz/CSS-Properties-0.7.8/lib/CSS/Properties.rakumod (CSS::Properties) line 716
  [CSS::Properties]   in block <unit> at t/at-font-face.t line 23
  [CSS::Properties] # You planned 29 tests, but ran 6
  [CSS::Properties] t/at-font-face.t ....... 
  [CSS::Properties] Dubious, test returned 255 (wstat 65280, 0xff00)
  [CSS::Properties] Failed 23/29 subtests 
  [CSS::Properties] t/box-fonts.t .......... ok
  [CSS::Properties] t/box-measure.t ........ ok
  [CSS::Properties] t/box.t ................ ok
  [CSS::Properties] t/colors.t ............. ok
  [CSS::Properties] t/css-fonts.t .......... ok
  [CSS::Properties] t/declarations.t ....... ok
  [CSS::Properties] t/extend.t ............. ok
  [CSS::Properties] t/important.t .......... ok
  [CSS::Properties] t/inherit.t ............ ok
  [CSS::Properties] t/measure.t ............ ok
  [CSS::Properties] t/modules.t ............ ok
  [CSS::Properties] t/optimize.t ........... ok
  [CSS::Properties] t/page-box.t ........... ok
  [CSS::Properties] t/units.t .............. ok
  [CSS::Properties] # Failed test 'optimization of default values'
  [CSS::Properties] # at t/write.t line 35
  [CSS::Properties] # expected: 'margin-left:2pt;'
  [CSS::Properties] #      got: 'margin-left:2pt; margin-right:0;'
  [CSS::Properties] # Failed test at t/write.t line 54
  [CSS::Properties] # expected: 'width:10pt;'
  [CSS::Properties] #      got: 'padding-left:0; padding-right:0; padding-top:0; width:10pt;'
  [CSS::Properties] # You failed 2 tests of 25
  [CSS::Properties] t/write.t .............. 
  [CSS::Properties] Dubious, test returned 2 (wstat 512, 0x200)
  [CSS::Properties] Failed 2/25 subtests 
  [CSS::Properties] Test Summary Report
  [CSS::Properties] -------------------
  [CSS::Properties] t/02-style-basic.t   (Wstat: 768 Tests: 15 Failed: 3)
  [CSS::Properties]   Failed tests:  13-15
  [CSS::Properties]   Non-zero exit status: 3
  [CSS::Properties] t/at-font-face.t     (Wstat: 65280 Tests: 6 Failed: 0)
  [CSS::Properties]   Non-zero exit status: 255
  [CSS::Properties]   Parse errors: Bad plan.  You planned 29 tests but ran 6.
  [CSS::Properties] t/write.t            (Wstat: 512 Tests: 25 Failed: 2)
  [CSS::Properties]   Failed tests:  12, 19
  [CSS::Properties]   Non-zero exit status: 2
  [CSS::Properties] Files=20, Tests=322, 90 wallclock secs ( 0.16 usr  0.02 sys + 90.98 cusr  3.04 csys = 94.20 CPU)
  [CSS::Properties] Result: FAIL
  ===> Testing [FAIL]: CSS::Properties:ver<0.7.8>:auth<cpan:WARRINGD>
  [CSS::Properties] Failed to get passing tests, but continuing with --force-test
  ===> Installing: CSS::Properties:ver<0.7.8>:auth<cpan:WARRINGD>
  ===> Install [OK] for CSS::Properties:ver<0.7.8>:auth<cpan:WARRINGD>

  ```
  </details>
* [ ] [CSS::Stylesheet](https://modules.raku.org/dist/CSS::Stylesheet) – Fail, Bisected: [abfb9f8](https://github.com/rakudo/rakudo/commit/abfb9f861d457c4c9a6e6a2cd3b5fba1912790e7)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: CSS::Stylesheet
  ===> Found: CSS::Stylesheet:ver<0.0.29>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: CSS::Stylesheet:ver<0.0.29>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643565464.656224.3914.955281057485/CSS-Stylesheet-0.0.29.tar.gz
  ===> Extraction [OK]: CSS::Stylesheet to /mnt/data/zef-data/tmp/CSS-Stylesheet-0.0.29.tar.gz
  ===> Testing: CSS::Stylesheet:ver<0.0.29>:auth<cpan:WARRINGD>
  [CSS::Stylesheet] t/at-font-face.t ............ ok
  [CSS::Stylesheet] t/at-page.t ................. ok
  [CSS::Stylesheet] t/import.t .................. ok
  [CSS::Stylesheet] t/media-basic.t ............. ok
  [CSS::Stylesheet] t/media-nested.t ............ ok
  [CSS::Stylesheet] t/selector-specificity.t .... ok
  [CSS::Stylesheet] t/stylesheet-basic.t ........ ok
  [CSS::Stylesheet] t/stylesheet-create.t ....... ok
  [CSS::Stylesheet] t/stylesheet-media-query.t .. ok
  [CSS::Stylesheet] All tests successful.
  [CSS::Stylesheet] Files=9, Tests=66, 84 wallclock secs ( 0.04 usr  0.01 sys + 117.92 cusr  7.82 csys = 125.79 CPU)
  [CSS::Stylesheet] Result: PASS
  ===> Testing [OK] for CSS::Stylesheet:ver<0.0.29>:auth<cpan:WARRINGD>
  ===> Installing: CSS::Stylesheet:ver<0.0.29>:auth<cpan:WARRINGD>
  ===> Install [OK] for CSS::Stylesheet:ver<0.0.29>:auth<cpan:WARRINGD>

  1 bin/ script [css-tidy.raku] installed to:
  /tmp/UpfRC5MGlF/bin

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: CSS::Stylesheet
  ===> Found: CSS::Stylesheet:ver<0.0.29>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: CSS::Stylesheet:ver<0.0.29>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643565394.652931.4702.59569151382/CSS-Stylesheet-0.0.29.tar.gz
  ===> Extraction [OK]: CSS::Stylesheet to /mnt/data/zef-data/tmp/CSS-Stylesheet-0.0.29.tar.gz
  ===> Testing: CSS::Stylesheet:ver<0.0.29>:auth<cpan:WARRINGD>
  [CSS::Stylesheet] unable to handle format struct: {:format(:string("opentype"))}
  [CSS::Stylesheet]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 412
  [CSS::Stylesheet]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 408
  [CSS::Stylesheet]   in method write-expr at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 147
  [CSS::Stylesheet]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 414
  [CSS::Stylesheet]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 408
  [CSS::Stylesheet]   in method write-expr at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 147
  [CSS::Stylesheet]   in method write-property at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 270
  [CSS::Stylesheet]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 389
  [CSS::Stylesheet]   in method write-indented at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 426
  [CSS::Stylesheet]   in method write-declaration-list at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 118
  [CSS::Stylesheet]   in method write at /mnt/installed/CSS::Writer_0.2.8/sources/47E453F24298E66ADA47EEB98016BE4C46C65350 (CSS::Writer) line 389
  [CSS::Stylesheet]   in method write at /mnt/installed/CSS::Properties_0.7.8/sources/6E30F7A89532E63A003D02E00E6E38C100BE0BED (CSS::Properties) line 716
  [CSS::Stylesheet]   in block <unit> at t/at-font-face.t line 18
  [CSS::Stylesheet] # You planned 11 tests, but ran 3
  [CSS::Stylesheet] t/at-font-face.t ............ 
  [CSS::Stylesheet] Dubious, test returned 255 (wstat 65280, 0xff00)
  [CSS::Stylesheet] Failed 8/11 subtests 
  [CSS::Stylesheet] t/at-page.t ................. ok
  [CSS::Stylesheet] t/import.t .................. ok
  [CSS::Stylesheet] t/media-basic.t ............. ok
  [CSS::Stylesheet] t/media-nested.t ............ ok
  [CSS::Stylesheet] t/selector-specificity.t .... ok
  [CSS::Stylesheet] t/stylesheet-basic.t ........ ok
  [CSS::Stylesheet] t/stylesheet-create.t ....... ok
  [CSS::Stylesheet] t/stylesheet-media-query.t .. ok
  [CSS::Stylesheet] Test Summary Report
  [CSS::Stylesheet] -------------------
  [CSS::Stylesheet] t/at-font-face.t          (Wstat: 65280 Tests: 3 Failed: 0)
  [CSS::Stylesheet]   Non-zero exit status: 255
  [CSS::Stylesheet]   Parse errors: Bad plan.  You planned 11 tests but ran 3.
  [CSS::Stylesheet] Files=9, Tests=58, 22 wallclock secs ( 0.03 usr  0.01 sys + 31.06 cusr  1.32 csys = 32.42 CPU)
  [CSS::Stylesheet] Result: FAIL
  ===> Testing [FAIL]: CSS::Stylesheet:ver<0.0.29>:auth<cpan:WARRINGD>
  [CSS::Stylesheet] Failed to get passing tests, but continuing with --force-test
  ===> Installing: CSS::Stylesheet:ver<0.0.29>:auth<cpan:WARRINGD>
  ===> Install [OK] for CSS::Stylesheet:ver<0.0.29>:auth<cpan:WARRINGD>

  1 bin/ script [css-tidy.raku] installed to:
  /mnt/installed/CSS::Stylesheet_0.0.29/bin

  ```
  </details>
* [ ] [Chronic](https://modules.raku.org/dist/Chronic) – Fail, Bisected: [abfb9f8](https://github.com/rakudo/rakudo/commit/abfb9f861d457c4c9a6e6a2cd3b5fba1912790e7)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Chronic
  ===> Found: Chronic:ver<0.0.10>:auth<github:jonathanstowe>:api<1.0> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Chronic:ver<0.0.10>:auth<github:jonathanstowe>:api<1.0> to /mnt/data/zef-data/tmp/1643557699.21935.5174.130737663672/Chronic-0.0.10.tar.gz
  ===> Extraction [OK]: Chronic to /mnt/data/zef-data/tmp/Chronic-0.0.10.tar.gz
  ===> Testing: Chronic:ver<0.0.10>:auth<github:jonathanstowe>:api<1.0>
  [Chronic] t/001-meta.t ..... ok
  [Chronic] t/001-use.t ...... ok
  [Chronic] t/020-basic.t .... ok
  [Chronic] t/030-pattern.t .. ok
  [Chronic] t/040-at.t ....... ok
  [Chronic] All tests successful.
  [Chronic] Files=5, Tests=59, 15 wallclock secs ( 0.06 usr  0.00 sys +  8.45 cusr  0.42 csys =  8.93 CPU)
  [Chronic] Result: PASS
  ===> Testing [OK] for Chronic:ver<0.0.10>:auth<github:jonathanstowe>:api<1.0>
  ===> Installing: Chronic:ver<0.0.10>:auth<github:jonathanstowe>:api<1.0>
  ===> Install [OK] for Chronic:ver<0.0.10>:auth<github:jonathanstowe>:api<1.0>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Chronic
  ===> Found: Chronic:ver<0.0.10>:auth<github:jonathanstowe>:api<1.0> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Chronic:ver<0.0.10>:auth<github:jonathanstowe>:api<1.0> to /mnt/data/zef-data/tmp/1643557601.14706.698.0596525429705/Chronic-0.0.10.tar.gz
  ===> Extraction [OK]: Chronic to /mnt/data/zef-data/tmp/Chronic-0.0.10.tar.gz
  ===> Testing: Chronic:ver<0.0.10>:auth<github:jonathanstowe>:api<1.0>
  [Chronic] t/001-meta.t ..... ok
  [Chronic] t/001-use.t ...... ok
  [Chronic] t/020-basic.t .... ok
  [Chronic] t/030-pattern.t .. 
  [Chronic] No subtests run 
  [Chronic] t/040-at.t ....... ok
  [Chronic] Test Summary Report
  [Chronic] -------------------
  [Chronic] t/030-pattern.t (Wstat: 139 Tests: 0 Failed: 0)
  [Chronic]   Non-zero wait status: 139
  [Chronic]   Parse errors: No plan found in TAP output
  [Chronic] Files=5, Tests=32, 15 wallclock secs ( 0.03 usr  0.02 sys +  7.22 cusr  0.51 csys =  7.78 CPU)
  [Chronic] Result: FAIL
  ===> Testing [FAIL]: Chronic:ver<0.0.10>:auth<github:jonathanstowe>:api<1.0>
  [Chronic] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Chronic:ver<0.0.10>:auth<github:jonathanstowe>:api<1.0>
  ===> Install [OK] for Chronic:ver<0.0.10>:auth<github:jonathanstowe>:api<1.0>

  ```
  </details>
* [ ] [Clifford](https://modules.raku.org/dist/Clifford) – Fail, Bisected: [abfb9f8](https://github.com/rakudo/rakudo/commit/abfb9f861d457c4c9a6e6a2cd3b5fba1912790e7)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Clifford
  ===> Found: Clifford:ver<6.1.9>:auth<github:grondilu> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Clifford:ver<6.1.9>:auth<github:grondilu> to /mnt/data/zef-data/tmp/1643557716.23018.4503.259645815131/clifford.git
  ===> Extraction [OK]: Clifford to /mnt/data/zef-data/tmp/clifford.git
  ===> Testing: Clifford:ver<6.1.9>:auth<github:grondilu>
  [Clifford] t/axioms.t ............ ok
  [Clifford] t/basics.t ............ ok
  [Clifford] t/conformal.t ......... ok
  [Clifford] t/derived-products.t .. ok
  [Clifford] t/grade-projection.t .. ok
  [Clifford] t/quaternions.t ....... ok
  [Clifford] All tests successful.
  [Clifford] Files=6, Tests=46, 32 wallclock secs ( 0.04 usr  0.01 sys + 29.17 cusr  1.23 csys = 30.45 CPU)
  [Clifford] Result: PASS
  ===> Testing [OK] for Clifford:ver<6.1.9>:auth<github:grondilu>
  ===> Installing: Clifford:ver<6.1.9>:auth<github:grondilu>
  ===> Install [OK] for Clifford:ver<6.1.9>:auth<github:grondilu>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Clifford
  WARNINGS for /mnt/installed/Clifford_6.1.9/sources/72C72437A817A9429AA07C56B83025F76FC86EAD (BasisBlade):
  Potential dead code, the '?? !!' is gobbling up the result of the '&infix:<+&>' (line 191)
  ===> Found: Clifford:ver<6.1.9>:auth<github:grondilu> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Clifford:ver<6.1.9>:auth<github:grondilu> to /mnt/data/zef-data/tmp/1643557603.14925.2198.3091795390164/clifford.git
  ===> Extraction [OK]: Clifford to /mnt/data/zef-data/tmp/clifford.git
  ===> Testing: Clifford:ver<6.1.9>:auth<github:grondilu>
  [Clifford] WARNINGS for /mnt/data/zef-data/tmp/clifford.git/3db693b2833d172b3dda3af77906a259767c0331/lib/BasisBlade.pm6 (BasisBlade):
  [Clifford] Potential dead code, the '?? !!' is gobbling up the result of the '&infix:<+&>' (line 191)
  [Clifford] t/axioms.t ............ 
  [Clifford] No subtests run 
  [Clifford] t/basics.t ............ 
  [Clifford] No subtests run 
  [Clifford] t/conformal.t ......... 
  [Clifford] No subtests run 
  [Clifford] t/derived-products.t .. 
  [Clifford] No subtests run 
  [Clifford] t/grade-projection.t .. 
  [Clifford] No subtests run 
  [Clifford] t/quaternions.t ....... 
  [Clifford] No subtests run 
  [Clifford] Test Summary Report
  [Clifford] -------------------
  [Clifford] t/axioms.t          (Wstat: 139 Tests: 0 Failed: 0)
  [Clifford]   Non-zero wait status: 139
  [Clifford]   Parse errors: No plan found in TAP output
  [Clifford] t/basics.t          (Wstat: 139 Tests: 0 Failed: 0)
  [Clifford]   Non-zero wait status: 139
  [Clifford]   Parse errors: No plan found in TAP output
  [Clifford] t/conformal.t       (Wstat: 139 Tests: 0 Failed: 0)
  [Clifford]   Non-zero wait status: 139
  [Clifford]   Parse errors: No plan found in TAP output
  [Clifford] t/derived-products.t (Wstat: 139 Tests: 0 Failed: 0)
  [Clifford]   Non-zero wait status: 139
  [Clifford]   Parse errors: No plan found in TAP output
  [Clifford] t/grade-projection.t (Wstat: 139 Tests: 0 Failed: 0)
  [Clifford]   Non-zero wait status: 139
  [Clifford]   Parse errors: No plan found in TAP output
  [Clifford] t/quaternions.t     (Wstat: 139 Tests: 0 Failed: 0)
  [Clifford]   Non-zero wait status: 139
  [Clifford]   Parse errors: No plan found in TAP output
  [Clifford] Files=6, Tests=0, 24 wallclock secs ( 0.03 usr  0.01 sys + 16.03 cusr  3.61 csys = 19.68 CPU)
  [Clifford] Result: FAIL
  ===> Testing [FAIL]: Clifford:ver<6.1.9>:auth<github:grondilu>
  [Clifford] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Clifford:ver<6.1.9>:auth<github:grondilu>
  ===> Install [OK] for Clifford:ver<6.1.9>:auth<github:grondilu>

  ```
  </details>
* [ ] [Kind::Subset::Parametric](https://modules.raku.org/dist/Kind::Subset::Parametric) – Fail, Bisected: [abfb9f8](https://github.com/rakudo/rakudo/commit/abfb9f861d457c4c9a6e6a2cd3b5fba1912790e7)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Kind::Subset::Parametric
  ===> Found: Kind::Subset::Parametric:ver<0.0.5>:auth<github:Kaiepi>:api<0> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Kind::Subset::Parametric:ver<0.0.5>:auth<github:Kaiepi>:api<0> to /mnt/data/zef-data/tmp/1643559640.205507.7656.38427227474/Kind-Subset-Parametric-0.0.5.tar.gz
  ===> Extraction [OK]: Kind::Subset::Parametric to /mnt/data/zef-data/tmp/Kind-Subset-Parametric-0.0.5.tar.gz
  ===> Testing: Kind::Subset::Parametric:ver<0.0.5>:auth<github:Kaiepi>:api<0>
  [Kind::Subset::Parametric] t/01-metamodel.t .. ok
  [Kind::Subset::Parametric] t/02-will.t ....... ok
  [Kind::Subset::Parametric] All tests successful.
  [Kind::Subset::Parametric] Files=2, Tests=12,  7 wallclock secs ( 0.02 usr  0.00 sys +  6.37 cusr  0.41 csys =  6.80 CPU)
  [Kind::Subset::Parametric] Result: PASS
  ===> Testing [OK] for Kind::Subset::Parametric:ver<0.0.5>:auth<github:Kaiepi>:api<0>
  ===> Installing: Kind::Subset::Parametric:ver<0.0.5>:auth<github:Kaiepi>:api<0>
  ===> Install [OK] for Kind::Subset::Parametric:ver<0.0.5>:auth<github:Kaiepi>:api<0>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Kind::Subset::Parametric
  ===> Found: Kind::Subset::Parametric:ver<0.0.5>:auth<github:Kaiepi>:api<0> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Kind::Subset::Parametric:ver<0.0.5>:auth<github:Kaiepi>:api<0> to /mnt/data/zef-data/tmp/1643559551.197857.2464.5238277799176/Kind-Subset-Parametric-0.0.5.tar.gz
  ===> Extraction [OK]: Kind::Subset::Parametric to /mnt/data/zef-data/tmp/Kind-Subset-Parametric-0.0.5.tar.gz
  ===> Testing: Kind::Subset::Parametric:ver<0.0.5>:auth<github:Kaiepi>:api<0>
  [Kind::Subset::Parametric] t/01-metamodel.t .. ok
  [Kind::Subset::Parametric]     # Failed test 'typechecking with an unparameterized Identity throws'
  [Kind::Subset::Parametric]     # at t/02-will.t line 14
  [Kind::Subset::Parametric]     # You failed 1 test of 3
  [Kind::Subset::Parametric] # Failed test 'identity'
  [Kind::Subset::Parametric] # at t/02-will.t line 7
  [Kind::Subset::Parametric]     # Failed test 'typechecking with an unparameterized TypedArray throws'
  [Kind::Subset::Parametric]     # at t/02-will.t line 32
  [Kind::Subset::Parametric]     # You failed 1 test of 5
  [Kind::Subset::Parametric] # Failed test 'typed arrays'
  [Kind::Subset::Parametric] # at t/02-will.t line 25
  [Kind::Subset::Parametric]     # Failed test 'typechecking with an unparameterized Failable throws'
  [Kind::Subset::Parametric]     # at t/02-will.t line 57
  [Kind::Subset::Parametric]     # You failed 1 test of 4
  [Kind::Subset::Parametric] # Failed test 'failable'
  [Kind::Subset::Parametric] # at t/02-will.t line 50
  [Kind::Subset::Parametric]     # Failed test 'typechecking with an unparameterized Contravariant throws'
  [Kind::Subset::Parametric]     # at t/02-will.t line 92
  [Kind::Subset::Parametric]     # You failed 1 test of 7
  [Kind::Subset::Parametric] # Failed test 'contravariance'
  [Kind::Subset::Parametric] # at t/02-will.t line 75
  [Kind::Subset::Parametric] # You failed 4 tests of 4
  [Kind::Subset::Parametric] t/02-will.t ....... 
  [Kind::Subset::Parametric] Dubious, test returned 4 (wstat 1024, 0x400)
  [Kind::Subset::Parametric] Failed 4/4 subtests 
  [Kind::Subset::Parametric] Test Summary Report
  [Kind::Subset::Parametric] -------------------
  [Kind::Subset::Parametric] t/02-will.t     (Wstat: 1024 Tests: 4 Failed: 4)
  [Kind::Subset::Parametric]   Failed tests:  1-4
  [Kind::Subset::Parametric]   Non-zero exit status: 4
  [Kind::Subset::Parametric] Files=2, Tests=12,  5 wallclock secs ( 0.02 usr  0.01 sys +  4.61 cusr  0.21 csys =  4.85 CPU)
  [Kind::Subset::Parametric] Result: FAIL
  ===> Testing [FAIL]: Kind::Subset::Parametric:ver<0.0.5>:auth<github:Kaiepi>:api<0>
  [Kind::Subset::Parametric] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Kind::Subset::Parametric:ver<0.0.5>:auth<github:Kaiepi>:api<0>
  ===> Install [OK] for Kind::Subset::Parametric:ver<0.0.5>:auth<github:Kaiepi>:api<0>

  ```
  </details>
* [ ] [Pod::Contents](https://modules.raku.org/dist/Pod::Contents) – Fail, Bisected: [abfb9f8](https://github.com/rakudo/rakudo/commit/abfb9f861d457c4c9a6e6a2cd3b5fba1912790e7)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Pod::Contents
  ===> Found: Pod::Contents:ver<0.1.0>:auth<zef:CIAvash> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: Pod::Contents:ver<0.1.0>:auth<zef:CIAvash> to /mnt/data/zef-data/tmp/1643558716.114204.8820.079696345789/1ddcf55e43d2b3d51480ec7132e438b5b70f38fa.tar.gz
  ===> Extraction [OK]: Pod::Contents to /mnt/data/zef-data/tmp/1ddcf55e43d2b3d51480ec7132e438b5b70f38fa.tar.gz
  ===> Testing: Pod::Contents:ver<0.1.0>:auth<zef:CIAvash>
  [Pod::Contents] t/00-load.rakutest .......... ok
  [Pod::Contents] t/01-pod-contents.rakutest .. ok
  [Pod::Contents] All tests successful.
  [Pod::Contents] Files=2, Tests=51,  9 wallclock secs ( 0.04 usr  0.01 sys + 10.06 cusr  0.35 csys = 10.46 CPU)
  [Pod::Contents] Result: PASS
  ===> Testing [OK] for Pod::Contents:ver<0.1.0>:auth<zef:CIAvash>
  ===> Installing: Pod::Contents:ver<0.1.0>:auth<zef:CIAvash>
  ===> Install [OK] for Pod::Contents:ver<0.1.0>:auth<zef:CIAvash>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Pod::Contents
  ===> Found: Pod::Contents:ver<0.1.0>:auth<zef:CIAvash> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: Pod::Contents:ver<0.1.0>:auth<zef:CIAvash> to /mnt/data/zef-data/tmp/1643558645.107179.654.8304125573657/1ddcf55e43d2b3d51480ec7132e438b5b70f38fa.tar.gz
  ===> Extraction [OK]: Pod::Contents to /mnt/data/zef-data/tmp/1ddcf55e43d2b3d51480ec7132e438b5b70f38fa.tar.gz
  ===> Testing: Pod::Contents:ver<0.1.0>:auth<zef:CIAvash>
  [Pod::Contents] t/00-load.rakutest .......... ok
  [Pod::Contents] t/01-pod-contents.rakutest .. 
  [Pod::Contents] Failed 49/50 subtests 
  [Pod::Contents] Test Summary Report
  [Pod::Contents] -------------------
  [Pod::Contents] t/01-pod-contents.rakutest (Wstat: 139 Tests: 1 Failed: 0)
  [Pod::Contents]   Non-zero wait status: 139
  [Pod::Contents]   Parse errors: Bad plan.  You planned 50 tests but ran 1.
  [Pod::Contents] Files=2, Tests=2,  4 wallclock secs ( 0.02 usr  0.00 sys +  4.19 cusr  0.27 csys =  4.48 CPU)
  [Pod::Contents] Result: FAIL
  ===> Testing [FAIL]: Pod::Contents:ver<0.1.0>:auth<zef:CIAvash>
  [Pod::Contents] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Pod::Contents:ver<0.1.0>:auth<zef:CIAvash>
  ===> Install [OK] for Pod::Contents:ver<0.1.0>:auth<zef:CIAvash>

  ```
  </details>
* [ ] [BSON::Simple](https://modules.raku.org/dist/BSON::Simple) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: BSON::Simple
  ===> Found: BSON::Simple:ver<0.0.1>:auth<zef:japhb> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: BSON::Simple:ver<0.0.1>:auth<zef:japhb> to /mnt/data/zef-data/tmp/1643561102.342235.2477.091278196646/c4b7309e010116e6083141a0d866c0f16a868f16.tar.gz
  ===> Extraction [OK]: BSON::Simple to /mnt/data/zef-data/tmp/c4b7309e010116e6083141a0d866c0f16a868f16.tar.gz
  ===> Testing: BSON::Simple:ver<0.0.1>:auth<zef:japhb>
  [BSON::Simple] t/00-use.rakutest ...... ok
  [BSON::Simple] t/01-basic.rakutest .... ok
  [BSON::Simple] t/02-special.rakutest .. ok
  [BSON::Simple] All tests successful.
  [BSON::Simple] Files=3, Tests=194, 169 wallclock secs ( 0.11 usr  0.00 sys + 163.29 cusr  1.82 csys = 165.22 CPU)
  [BSON::Simple] Result: PASS
  ===> Testing [OK] for BSON::Simple:ver<0.0.1>:auth<zef:japhb>
  ===> Installing: BSON::Simple:ver<0.0.1>:auth<zef:japhb>
  ===> Install [OK] for BSON::Simple:ver<0.0.1>:auth<zef:japhb>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: BSON::Simple
  ===> Found: BSON::Simple:ver<0.0.1>:auth<zef:japhb> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: BSON::Simple:ver<0.0.1>:auth<zef:japhb> to /mnt/data/zef-data/tmp/1643560916.326140.8511.142805373918/c4b7309e010116e6083141a0d866c0f16a868f16.tar.gz
  ===> Extraction [OK]: BSON::Simple to /mnt/data/zef-data/tmp/c4b7309e010116e6083141a0d866c0f16a868f16.tar.gz
  ===> Testing: BSON::Simple:ver<0.0.1>:auth<zef:japhb>
  [BSON::Simple] t/00-use.rakutest ...... ok
  [BSON::Simple] t/01-basic.rakutest .... ok
  [BSON::Simple] This representation (P6int) cannot unbox to a native string (for type uint8)
  [BSON::Simple]   in block  at /mnt/installed/Hash::Ordered_0.0.2/sources/29C089071391B231B486BB78C7F4FD8E362E3C9F (Hash::Ordered) line 79
  [BSON::Simple]   in method raku at /mnt/installed/Hash::Ordered_0.0.2/sources/29C089071391B231B486BB78C7F4FD8E362E3C9F (Hash::Ordered) line 76
  [BSON::Simple]   in sub matches at /mnt/data/zef-data/tmp/c4b7309e010116e6083141a0d866c0f16a868f16.tar.gz/t/lib/CodecMatches.rakumod (CodecMatches) line 17
  [BSON::Simple]   in sub matches at /mnt/data/zef-data/tmp/c4b7309e010116e6083141a0d866c0f16a868f16.tar.gz/t/lib/CodecMatches.rakumod (CodecMatches) line 12
  [BSON::Simple]   in block <unit> at t/02-special.rakutest line 19
  [BSON::Simple] t/02-special.rakutest .. 
  [BSON::Simple] Dubious, test returned 255 (wstat 65280, 0xff00)
  [BSON::Simple] Failed 101/101 subtests 
  [BSON::Simple] Test Summary Report
  [BSON::Simple] -------------------
  [BSON::Simple] t/02-special.rakutest (Wstat: 65280 Tests: 0 Failed: 0)
  [BSON::Simple]   Non-zero exit status: 255
  [BSON::Simple]   Parse errors: Bad plan.  You planned 101 tests but ran 0.
  [BSON::Simple] Files=3, Tests=93, 116 wallclock secs ( 0.06 usr  0.01 sys + 111.87 cusr  0.86 csys = 112.80 CPU)
  [BSON::Simple] Result: FAIL
  ===> Testing [FAIL]: BSON::Simple:ver<0.0.1>:auth<zef:japhb>
  [BSON::Simple] Failed to get passing tests, but continuing with --force-test
  ===> Installing: BSON::Simple:ver<0.0.1>:auth<zef:japhb>
  ===> Install [OK] for BSON::Simple:ver<0.0.1>:auth<zef:japhb>

  ```
  </details>
* [ ] [Bailador](https://modules.raku.org/dist/Bailador) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Bailador
  ===> Found: Bailador:ver<0.0.19>:auth<github:Bailador> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Bailador:ver<0.0.19>:auth<github:Bailador> to /mnt/data/zef-data/tmp/1643563077.520961.1138.8788620595335/Bailador-0.0.19.tar.gz
  ===> Extraction [OK]: Bailador to /mnt/data/zef-data/tmp/Bailador-0.0.19.tar.gz
  ===> Testing: Bailador:ver<0.0.19>:auth<github:Bailador>
  [Bailador] # Skipping author test. Set AUTHOR_TESTING to enable.
  [Bailador] t/00-lint.t .................................... ok
  [Bailador] t/00-load.t .................................... ok
  [Bailador] t/00-test-meta.t ............................... ok
  [Bailador] t/00-tidy.t .................................... ok
  [Bailador] t/01-OO-route-existence.t ...................... ok
  [Bailador] t/01-route-existence.t ......................... ok
  [Bailador] t/02-request.t ................................. ok
  [Bailador] t/03-OO-response-content.t ..................... ok
  [Bailador] t/03-response-content.t ........................ ok
  [Bailador] t/04-OO-templates-mustache.t ................... ok
  [Bailador] t/04-OO-templates.t ............................ ok
  [Bailador] t/04-templates-mustache.t ...................... ok
  [Bailador] t/04-templates.t ............................... ok
  [Bailador] t/05-post-content.t ............................ ok
  [Bailador] t/06-OO-cookies.t .............................. ok
  [Bailador] t/06-cookies.t ................................. ok
  [Bailador] t/07-OO-errors.t ............................... ok
  [Bailador] t/07-errors.t .................................. ok
  [Bailador] t/08-OO-sessions.t ............................. ok
  [Bailador] t/08-sessions.t ................................ ok
  [Bailador] t/09-OO-nested-routes.t ........................ ok
  [Bailador] t/09-prefix.t .................................. ok
  [Bailador] t/10-request-multipart.t ....................... ok
  [Bailador] t/11-error-templates.t ......................... ok
  [Bailador] t/12-duplicate.t ............................... ok
  [Bailador] t/13-configuration.t ........................... ok
  [Bailador] t/14-auto-head-generation-in-core.t ............ ok
  [Bailador] t/15-file-serving.t ............................ ok
  [Bailador] t/16-test-headers.t ............................ ok
  [Bailador] t/17-test-content-type-handling-with-config.t .. ok
  [Bailador] t/17-test-content-type-handling.t .............. ok
  [Bailador] t/18-serve-single-file.t ....................... ok
  [Bailador] t/19-logging.t ................................. ok
  [Bailador] t/30-examples-api.t ............................ ok
  [Bailador] t/30-examples-app.t ............................ ok
  [Bailador] t/30-examples-class-app.t ...................... ok
  [Bailador] t/30-examples-controllers.t .................... ok
  [Bailador] t/30-examples-echo.t ........................... ok
  [Bailador] t/30-examples-err.t ............................ ok
  [Bailador] t/30-examples-gradual.t ........................ ok
  [Bailador] t/30-examples-layout.t ......................... ok
  [Bailador] t/30-examples-pastebin.t ....................... ok
  [Bailador] t/30-examples-postapp.t ........................ ok
  [Bailador] t/30-examples-prefix.t ......................... ok
  [Bailador] t/30-examples-request.t ........................ ok
  [Bailador] t/30-examples-reuse-inherit-app.t .............. ok
  [Bailador] t/30-examples-reuse-mixed-app.t ................ ok
  [Bailador] t/30-examples-reuse-shared-app.t ............... ok
  [Bailador] t/30-examples-templates.t ...................... ok
  [Bailador] All tests successful.
  [Bailador] Files=49, Tests=1305,  352 wallclock secs
  [Bailador] Result: PASS
  ===> Testing [OK] for Bailador:ver<0.0.19>:auth<github:Bailador>
  ===> Installing: Bailador:ver<0.0.19>:auth<github:Bailador>
  ===> Install [OK] for Bailador:ver<0.0.19>:auth<github:Bailador>

  1 bin/ script [bailador] installed to:
  /tmp/cYBcqapuXS/bin

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Bailador
  ===> Found: Bailador:ver<0.0.19>:auth<github:Bailador> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Bailador:ver<0.0.19>:auth<github:Bailador> to /mnt/data/zef-data/tmp/1643562627.483915.1426.0197862972057/Bailador-0.0.19.tar.gz
  ===> Extraction [OK]: Bailador to /mnt/data/zef-data/tmp/Bailador-0.0.19.tar.gz
  ===> Testing: Bailador:ver<0.0.19>:auth<github:Bailador>
  [Bailador] # Skipping author test. Set AUTHOR_TESTING to enable.
  [Bailador] t/00-lint.t .................................... ok
  [Bailador] t/00-load.t .................................... ok
  [Bailador] t/00-test-meta.t ............................... ok
  [Bailador] t/00-tidy.t .................................... ok
  [Bailador] t/01-OO-route-existence.t ...................... ok
  [Bailador] t/01-route-existence.t ......................... ok
  [Bailador] t/02-request.t ................................. ok
  [Bailador] t/03-OO-response-content.t ..................... ok
  [Bailador] t/03-response-content.t ........................ ok
  [Bailador] t/04-OO-templates-mustache.t ................... ok
  [Bailador] t/04-OO-templates.t ............................ ok
  [Bailador] t/04-templates-mustache.t ...................... ok
  [Bailador] t/04-templates.t ............................... ok
  [Bailador] t/05-post-content.t ............................ ok
  [Bailador] t/06-OO-cookies.t .............................. ok
  [Bailador] t/06-cookies.t ................................. ok
  [Bailador] t/07-OO-errors.t ............................... ok
  [Bailador] t/07-errors.t .................................. ok
  [Bailador] t/08-OO-sessions.t ............................. Dubious, test returned 2
  [Bailador] All 5 subtests passed 
  [Bailador] t/08-sessions.t ................................ Dubious, test returned 2
  [Bailador] All 5 subtests passed 
  [Bailador] t/09-OO-nested-routes.t ........................ Dubious, test returned 3
  [Bailador] Failed 3/10 subtests 
  [Bailador] t/09-prefix.t .................................. ok
  [Bailador] t/10-request-multipart.t ....................... ok
  [Bailador] t/11-error-templates.t ......................... ok
  [Bailador] t/12-duplicate.t ............................... ok
  [Bailador] t/13-configuration.t ........................... ok
  [Bailador] t/14-auto-head-generation-in-core.t ............ ok
  [Bailador] t/15-file-serving.t ............................ ok
  [Bailador] t/16-test-headers.t ............................ ok
  [Bailador] t/17-test-content-type-handling-with-config.t .. ok
  [Bailador] t/17-test-content-type-handling.t .............. ok
  [Bailador] t/18-serve-single-file.t ....................... ok
  [Bailador] t/19-logging.t ................................. ok
  [Bailador] t/30-examples-api.t ............................ ok
  [Bailador] t/30-examples-app.t ............................ ok
  [Bailador] t/30-examples-class-app.t ...................... ok
  [Bailador] t/30-examples-controllers.t .................... ok
  [Bailador] t/30-examples-echo.t ........................... ok
  [Bailador] t/30-examples-err.t ............................ ok
  [Bailador] t/30-examples-gradual.t ........................ ok
  [Bailador] t/30-examples-layout.t ......................... ok
  [Bailador] t/30-examples-pastebin.t ....................... ok
  [Bailador] t/30-examples-postapp.t ........................ ok
  [Bailador] t/30-examples-prefix.t ......................... ok
  [Bailador] t/30-examples-request.t ........................ ok
  [Bailador] t/30-examples-reuse-inherit-app.t .............. ok
  [Bailador] t/30-examples-reuse-mixed-app.t ................ ok
  [Bailador] t/30-examples-reuse-shared-app.t ............... ok
  [Bailador] t/30-examples-templates.t ...................... ok
  [Bailador] 
  [Bailador] Test Summary Report
  [Bailador] -------------------
  [Bailador] t/08-OO-sessions.t  (Wstat: 512 Tests: 0 Failed: 0)
  [Bailador] Non-zero exit status: 2
  [Bailador]   Parse errors: Bad plan.  You planned 5 tests but ran 0.
  [Bailador] t/08-sessions.t  (Wstat: 512 Tests: 0 Failed: 0)
  [Bailador] Non-zero exit status: 2
  [Bailador]   Parse errors: Bad plan.  You planned 5 tests but ran 0.
  [Bailador] t/09-OO-nested-routes.t  (Wstat: 768 Tests: 3 Failed: 3)
  [Bailador]   Failed tests:  1 2 3
  [Bailador] Non-zero exit status: 3
  [Bailador]   Parse errors: Bad plan.  You planned 10 tests but ran 3.
  [Bailador] Files=49, Tests=1288,  324 wallclock secs
  [Bailador] Result: FAILED
  ===> Testing [FAIL]: Bailador:ver<0.0.19>:auth<github:Bailador>
  [Bailador] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Bailador:ver<0.0.19>:auth<github:Bailador>
  ===> Install [OK] for Bailador:ver<0.0.19>:auth<github:Bailador>

  1 bin/ script [bailador] installed to:
  /mnt/installed/Bailador_0.0.19/bin

  ```
  </details>
* [ ] [Binary::Structured](https://modules.raku.org/dist/Binary::Structured) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Binary::Structured
  ===> Found: Binary::Structured:ver<0.0.2> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Binary::Structured:ver<0.0.2> to /mnt/data/zef-data/tmp/1643557681.20577.9287.835339414885/perl6-binary-structured.git
  ===> Extraction [OK]: Binary::Structured to /mnt/data/zef-data/tmp/perl6-binary-structured.git
  ===> Testing: Binary::Structured:ver<0.0.2>
  [Binary::Structured] t/010-basic-numeric.t .... ok
  [Binary::Structured] t/020-buf-terminator.t ... ok
  [Binary::Structured] t/021-buf-length.t ....... ok
  [Binary::Structured] t/030-inline.t ........... ok
  [Binary::Structured] t/040-array.t ............ ok
  [Binary::Structured] t/041-array-bytes.t ...... ok
  [Binary::Structured] t/050-stream-position.t .. ok
  [Binary::Structured] t/051-deferred-write.t ... ok
  [Binary::Structured] All tests successful.
  [Binary::Structured] Files=8, Tests=29, 14 wallclock secs ( 0.06 usr  0.01 sys + 13.74 cusr  0.74 csys = 14.55 CPU)
  [Binary::Structured] Result: PASS
  ===> Testing [OK] for Binary::Structured:ver<0.0.2>
  ===> Installing: Binary::Structured:ver<0.0.2>
  ===> Install [OK] for Binary::Structured:ver<0.0.2>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Binary::Structured
  ===> Found: Binary::Structured:ver<0.0.2> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Binary::Structured:ver<0.0.2> to /mnt/data/zef-data/tmp/1643557586.12649.3680.378436214582/perl6-binary-structured.git
  ===> Extraction [OK]: Binary::Structured to /mnt/data/zef-data/tmp/perl6-binary-structured.git
  ===> Testing: Binary::Structured:ver<0.0.2>
  [Binary::Structured] This type cannot unbox to a native string: P6opaque, Int
  [Binary::Structured]   in method set-attr-value-rw at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 361
  [Binary::Structured]   in block  at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 401
  [Binary::Structured]   in method parse at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 397
  [Binary::Structured]   in method parse at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 379
  [Binary::Structured]   in block <unit> at t/010-basic-numeric.t line 20
  [Binary::Structured] t/010-basic-numeric.t .... 
  [Binary::Structured] Dubious, test returned 1 (wstat 256, 0x100)
  [Binary::Structured] No subtests run 
  [Binary::Structured] t/020-buf-terminator.t ... ok
  [Binary::Structured] This type cannot unbox to a native string: P6opaque, Int
  [Binary::Structured]   in method set-attr-value-rw at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 361
  [Binary::Structured]   in block  at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 401
  [Binary::Structured]   in method parse at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 397
  [Binary::Structured]   in method parse at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 379
  [Binary::Structured]   in block <unit> at t/021-buf-length.t line 16
  [Binary::Structured] t/021-buf-length.t ....... 
  [Binary::Structured] Dubious, test returned 1 (wstat 256, 0x100)
  [Binary::Structured] No subtests run 
  [Binary::Structured] t/030-inline.t ........... ok
  [Binary::Structured] This type cannot unbox to a native string: P6opaque, Int
  [Binary::Structured]   in method set-attr-value-rw at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 361
  [Binary::Structured]   in block  at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 401
  [Binary::Structured]   in method parse at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 397
  [Binary::Structured]   in method parse at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 379
  [Binary::Structured]   in block <unit> at t/040-array.t line 24
  [Binary::Structured] t/040-array.t ............ 
  [Binary::Structured] Dubious, test returned 1 (wstat 256, 0x100)
  [Binary::Structured] No subtests run 
  [Binary::Structured] This type cannot unbox to a native string: P6opaque, Int
  [Binary::Structured]   in method set-attr-value-rw at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 361
  [Binary::Structured]   in block  at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 401
  [Binary::Structured]   in method parse at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 397
  [Binary::Structured]   in method parse at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 379
  [Binary::Structured]   in block <unit> at t/041-array-bytes.t line 24
  [Binary::Structured] t/041-array-bytes.t ...... 
  [Binary::Structured] Dubious, test returned 1 (wstat 256, 0x100)
  [Binary::Structured] No subtests run 
  [Binary::Structured] This type cannot unbox to a native string: P6opaque, Int
  [Binary::Structured]   in method set-attr-value-rw at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 361
  [Binary::Structured]   in block  at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 401
  [Binary::Structured]   in method parse at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 397
  [Binary::Structured]   in method parse at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 379
  [Binary::Structured]   in block <unit> at t/050-stream-position.t line 22
  [Binary::Structured] t/050-stream-position.t .. 
  [Binary::Structured] Dubious, test returned 1 (wstat 256, 0x100)
  [Binary::Structured] No subtests run 
  [Binary::Structured] This representation (P6int) cannot unbox to a native string (for type uint8)
  [Binary::Structured]   in method get-attr-value at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 519
  [Binary::Structured]   in block  at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 560
  [Binary::Structured]   in method build-attribute at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 558
  [Binary::Structured]   in method build at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 539
  [Binary::Structured]   in method build at /mnt/data/zef-data/tmp/perl6-binary-structured.git/ca12905a688d927c5df143cf1de4ce38ddbb2724/lib/Binary/Structured.pm6 (Binary::Structured) line 524
  [Binary::Structured]   in block <unit> at t/051-deferred-write.t line 23
  [Binary::Structured] t/051-deferred-write.t ... 
  [Binary::Structured] Dubious, test returned 1 (wstat 256, 0x100)
  [Binary::Structured] No subtests run 
  [Binary::Structured] Test Summary Report
  [Binary::Structured] -------------------
  [Binary::Structured] t/010-basic-numeric.t  (Wstat: 256 Tests: 0 Failed: 0)
  [Binary::Structured]   Non-zero exit status: 1
  [Binary::Structured]   Parse errors: No plan found in TAP output
  [Binary::Structured] t/021-buf-length.t     (Wstat: 256 Tests: 0 Failed: 0)
  [Binary::Structured]   Non-zero exit status: 1
  [Binary::Structured]   Parse errors: No plan found in TAP output
  [Binary::Structured] t/040-array.t          (Wstat: 256 Tests: 0 Failed: 0)
  [Binary::Structured]   Non-zero exit status: 1
  [Binary::Structured]   Parse errors: No plan found in TAP output
  [Binary::Structured] t/041-array-bytes.t    (Wstat: 256 Tests: 0 Failed: 0)
  [Binary::Structured]   Non-zero exit status: 1
  [Binary::Structured]   Parse errors: No plan found in TAP output
  [Binary::Structured] t/050-stream-position.t (Wstat: 256 Tests: 0 Failed: 0)
  [Binary::Structured]   Non-zero exit status: 1
  [Binary::Structured]   Parse errors: No plan found in TAP output
  [Binary::Structured] t/051-deferred-write.t (Wstat: 256 Tests: 0 Failed: 0)
  [Binary::Structured]   Non-zero exit status: 1
  [Binary::Structured]   Parse errors: No plan found in TAP output
  [Binary::Structured] Files=8, Tests=7, 12 wallclock secs ( 0.04 usr  0.01 sys + 12.64 cusr  0.40 csys = 13.09 CPU)
  [Binary::Structured] Result: FAIL
  ===> Testing [FAIL]: Binary::Structured:ver<0.0.2>
  [Binary::Structured] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Binary::Structured:ver<0.0.2>
  ===> Install [OK] for Binary::Structured:ver<0.0.2>

  ```
  </details>
* [ ] [Compress::Snappy](https://modules.raku.org/dist/Compress::Snappy) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Compress::Snappy
  ===> Found: Compress::Snappy:ver<0.0.3> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Compress::Snappy:ver<0.0.3> to /mnt/data/zef-data/tmp/1643557745.25339.6534.731980071006/perl6-compress-snappy.git
  ===> Extraction [OK]: Compress::Snappy to /mnt/data/zef-data/tmp/perl6-compress-snappy.git
  ===> Testing: Compress::Snappy:ver<0.0.3>
  [Compress::Snappy] t/encoding.t .. ok
  [Compress::Snappy] t/invalid.t ... ok
  [Compress::Snappy] t/snappy.t .... ok
  [Compress::Snappy] All tests successful.
  [Compress::Snappy] Files=3, Tests=28,  4 wallclock secs ( 0.03 usr  0.00 sys +  4.87 cusr  0.28 csys =  5.18 CPU)
  [Compress::Snappy] Result: PASS
  ===> Testing [OK] for Compress::Snappy:ver<0.0.3>
  ===> Installing: Compress::Snappy:ver<0.0.3>
  ===> Install [OK] for Compress::Snappy:ver<0.0.3>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Compress::Snappy
  ===> Found: Compress::Snappy:ver<0.0.3> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Compress::Snappy:ver<0.0.3> to /mnt/data/zef-data/tmp/1643557660.19029.9232.097660277306/perl6-compress-snappy.git
  ===> Extraction [OK]: Compress::Snappy to /mnt/data/zef-data/tmp/perl6-compress-snappy.git
  ===> Testing: Compress::Snappy:ver<0.0.3>
  [Compress::Snappy] Native call expected argument 3 to reference a native integer, but got NativeRef
  [Compress::Snappy]   in sub compress at /mnt/data/zef-data/tmp/perl6-compress-snappy.git/6f0eea0b175043ccb5eca1899165ccc3dd5c539b/lib/Compress/Snappy.pm6 (Compress::Snappy) line 37
  [Compress::Snappy]   in sub compress at /mnt/data/zef-data/tmp/perl6-compress-snappy.git/6f0eea0b175043ccb5eca1899165ccc3dd5c539b/lib/Compress/Snappy.pm6 (Compress::Snappy) line 47
  [Compress::Snappy]   in sub roundtrip-test at t/encoding.t line 7
  [Compress::Snappy]   in block <unit> at t/encoding.t line 13
  [Compress::Snappy] t/encoding.t .. 
  [Compress::Snappy] Dubious, test returned 1 (wstat 256, 0x100)
  [Compress::Snappy] No subtests run 
  [Compress::Snappy] Native call expected argument 3 to reference a native integer, but got NativeRef
  [Compress::Snappy]   in sub compress at /mnt/data/zef-data/tmp/perl6-compress-snappy.git/6f0eea0b175043ccb5eca1899165ccc3dd5c539b/lib/Compress/Snappy.pm6 (Compress::Snappy) line 37
  [Compress::Snappy]   in sub compress at /mnt/data/zef-data/tmp/perl6-compress-snappy.git/6f0eea0b175043ccb5eca1899165ccc3dd5c539b/lib/Compress/Snappy.pm6 (Compress::Snappy) line 47
  [Compress::Snappy]   in block <unit> at t/invalid.t line 9
  [Compress::Snappy] t/invalid.t ... 
  [Compress::Snappy] Dubious, test returned 1 (wstat 256, 0x100)
  [Compress::Snappy] All 2 subtests passed 
  [Compress::Snappy] Native call expected argument 3 to reference a native integer, but got NativeRef
  [Compress::Snappy]   in sub compress at /mnt/data/zef-data/tmp/perl6-compress-snappy.git/6f0eea0b175043ccb5eca1899165ccc3dd5c539b/lib/Compress/Snappy.pm6 (Compress::Snappy) line 37
  [Compress::Snappy]   in sub compress at /mnt/data/zef-data/tmp/perl6-compress-snappy.git/6f0eea0b175043ccb5eca1899165ccc3dd5c539b/lib/Compress/Snappy.pm6 (Compress::Snappy) line 47
  [Compress::Snappy]   in sub roundtrip-test at t/snappy.t line 7
  [Compress::Snappy]   in block <unit> at t/snappy.t line 20
  [Compress::Snappy] t/snappy.t .... 
  [Compress::Snappy] Dubious, test returned 1 (wstat 256, 0x100)
  [Compress::Snappy] No subtests run 
  [Compress::Snappy] Test Summary Report
  [Compress::Snappy] -------------------
  [Compress::Snappy] t/encoding.t (Wstat: 256 Tests: 0 Failed: 0)
  [Compress::Snappy]   Non-zero exit status: 1
  [Compress::Snappy]   Parse errors: No plan found in TAP output
  [Compress::Snappy] t/invalid.t (Wstat: 256 Tests: 2 Failed: 0)
  [Compress::Snappy]   Non-zero exit status: 1
  [Compress::Snappy]   Parse errors: No plan found in TAP output
  [Compress::Snappy] t/snappy.t  (Wstat: 256 Tests: 0 Failed: 0)
  [Compress::Snappy]   Non-zero exit status: 1
  [Compress::Snappy]   Parse errors: No plan found in TAP output
  [Compress::Snappy] Files=3, Tests=2,  4 wallclock secs ( 0.02 usr  0.01 sys +  3.86 cusr  0.21 csys =  4.10 CPU)
  [Compress::Snappy] Result: FAIL
  ===> Testing [FAIL]: Compress::Snappy:ver<0.0.3>
  [Compress::Snappy] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Compress::Snappy:ver<0.0.3>
  ===> Install [OK] for Compress::Snappy:ver<0.0.3>

  ```
  </details>
* [ ] [Crypt::Argon2](https://modules.raku.org/dist/Crypt::Argon2) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Crypt::Argon2
  ===> Found: Crypt::Argon2:ver<0.2.1> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Crypt::Argon2:ver<0.2.1> to /mnt/data/zef-data/tmp/1643560796.311795.7032.6233020642885/p6-crypt-argon2.git
  ===> Extraction [OK]: Crypt::Argon2 to /mnt/data/zef-data/tmp/p6-crypt-argon2.git
  ===> Building: Crypt::Argon2:ver<0.2.1>
  [Crypt::Argon2] Command: /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/bin/perl6 -e require '/mnt/data/zef-data/tmp/p6-crypt-argon2.git/70b041bdf7ac6d68e7c010d3581e075f9a704d4c/Build.pm'; ::('Build').new.build('/mnt/data/zef-data/tmp/p6-crypt-argon2.git/70b041bdf7ac6d68e7c010d3581e075f9a704d4c') ?? exit(0) !! exit(1);
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native -shared -fPIC -fvisibility=hidden -DA2_VISCTL=1  -Wl,-soname,libargon2.so.0 src/argon2.c src/core.c src/blake2/blake2b.c src/thread.c src/encoding.c src/opt.c -o libargon2.so
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native   -c -o src/argon2.o src/argon2.c
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native   -c -o src/core.o src/core.c
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native   -c -o src/blake2/blake2b.o src/blake2/blake2b.c
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native   -c -o src/thread.o src/thread.c
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native   -c -o src/encoding.o src/encoding.c
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native   -c -o src/opt.o src/opt.c
  [Crypt::Argon2] ar rcs libargon2.a src/argon2.o src/core.o src/blake2/blake2b.o src/thread.o src/encoding.o src/opt.o
  ===> Building [OK] for Crypt::Argon2:ver<0.2.1>
  ===> Testing: Crypt::Argon2:ver<0.2.1>
  [Crypt::Argon2] t/01-compare.t ..... ok
  [Crypt::Argon2] t/02-derive-key.t .. ok
  [Crypt::Argon2] All tests successful.
  [Crypt::Argon2] Files=2, Tests=5, 10 wallclock secs ( 0.02 usr  0.01 sys + 10.73 cusr  0.91 csys = 11.67 CPU)
  [Crypt::Argon2] Result: PASS
  ===> Testing [OK] for Crypt::Argon2:ver<0.2.1>
  ===> Installing: Crypt::Argon2:ver<0.2.1>
  ===> Install [OK] for Crypt::Argon2:ver<0.2.1>

  1 bin/ script [argon2-benchmark.p6] installed to:
  /tmp/cFrtLkjJsX/bin

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Crypt::Argon2
  ===SORRY!=== Error while compiling /mnt/installed/Crypt::Argon2_0.2.1/sources/5E72E8C8E1725D0B976D2A7D1C996E309139C8C7 (Crypt::Argon2::DeriveKey)
  Invalid Crypt::Argon2::DeriveKey::Argon2-meta.BUILDALL plan: 24
  at /mnt/installed/Crypt::Argon2_0.2.1/sources/5E72E8C8E1725D0B976D2A7D1C996E309139C8C7 (Crypt::Argon2::DeriveKey):10

  ===> Found: Crypt::Argon2:ver<0.2.1> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Crypt::Argon2:ver<0.2.1> to /mnt/data/zef-data/tmp/1643560705.303786.5601.168972074191/p6-crypt-argon2.git
  ===> Extraction [OK]: Crypt::Argon2 to /mnt/data/zef-data/tmp/p6-crypt-argon2.git
  ===> Building: Crypt::Argon2:ver<0.2.1>
  [Crypt::Argon2] Command: /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/bin/perl6 -e require '/mnt/data/zef-data/tmp/p6-crypt-argon2.git/70b041bdf7ac6d68e7c010d3581e075f9a704d4c/Build.pm'; ::('Build').new.build('/mnt/data/zef-data/tmp/p6-crypt-argon2.git/70b041bdf7ac6d68e7c010d3581e075f9a704d4c') ?? exit(0) !! exit(1);
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native -shared -fPIC -fvisibility=hidden -DA2_VISCTL=1  -Wl,-soname,libargon2.so.0 src/argon2.c src/core.c src/blake2/blake2b.c src/thread.c src/encoding.c src/opt.c -o libargon2.so
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native   -c -o src/argon2.o src/argon2.c
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native   -c -o src/core.o src/core.c
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native   -c -o src/blake2/blake2b.o src/blake2/blake2b.c
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native   -c -o src/thread.o src/thread.c
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native   -c -o src/encoding.o src/encoding.c
  [Crypt::Argon2] cc -std=c89 -pthread -O3 -Wall -g -Iinclude -Isrc -march=native   -c -o src/opt.o src/opt.c
  [Crypt::Argon2] ar rcs libargon2.a src/argon2.o src/core.o src/blake2/blake2b.o src/thread.o src/encoding.o src/opt.o
  ===> Building [OK] for Crypt::Argon2:ver<0.2.1>
  ===> Testing: Crypt::Argon2:ver<0.2.1>
  [Crypt::Argon2] t/01-compare.t ..... ok
  [Crypt::Argon2] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/p6-crypt-argon2.git/70b041bdf7ac6d68e7c010d3581e075f9a704d4c/t/02-derive-key.t
  [Crypt::Argon2] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/p6-crypt-argon2.git/70b041bdf7ac6d68e7c010d3581e075f9a704d4c/lib/Crypt/Argon2/DeriveKey.pm6 (Crypt::Argon2::DeriveKey)
  [Crypt::Argon2] Invalid Crypt::Argon2::DeriveKey::Argon2-meta.BUILDALL plan: 24
  [Crypt::Argon2] at /mnt/data/zef-data/tmp/p6-crypt-argon2.git/70b041bdf7ac6d68e7c010d3581e075f9a704d4c/lib/Crypt/Argon2/DeriveKey.pm6 (Crypt::Argon2::DeriveKey):10
  [Crypt::Argon2] at /mnt/data/zef-data/tmp/p6-crypt-argon2.git/70b041bdf7ac6d68e7c010d3581e075f9a704d4c/t/02-derive-key.t:5
  [Crypt::Argon2] t/02-derive-key.t .. 
  [Crypt::Argon2] Dubious, test returned 1 (wstat 256, 0x100)
  [Crypt::Argon2] No subtests run 
  [Crypt::Argon2] Test Summary Report
  [Crypt::Argon2] -------------------
  [Crypt::Argon2] t/02-derive-key.t (Wstat: 256 Tests: 0 Failed: 0)
  [Crypt::Argon2]   Non-zero exit status: 1
  [Crypt::Argon2]   Parse errors: No plan found in TAP output
  [Crypt::Argon2] Files=2, Tests=4,  6 wallclock secs ( 0.02 usr  0.01 sys +  6.07 cusr  0.45 csys =  6.55 CPU)
  [Crypt::Argon2] Result: FAIL
  ===> Testing [FAIL]: Crypt::Argon2:ver<0.2.1>
  [Crypt::Argon2] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Crypt::Argon2:ver<0.2.1>
  ===> Install [FAIL] for Crypt::Argon2:ver<0.2.1>: ===SORRY!=== Error while compiling /mnt/installed/Crypt::Argon2_0.2.1/sources/5E72E8C8E1725D0B976D2A7D1C996E309139C8C7 (Crypt::Argon2::DeriveKey)
  Invalid Crypt::Argon2::DeriveKey::Argon2-meta.BUILDALL plan: 24
  at /mnt/installed/Crypt::Argon2_0.2.1/sources/5E72E8C8E1725D0B976D2A7D1C996E309139C8C7 (Crypt::Argon2::DeriveKey):10


  ```
  </details>
* [ ] [Crypt::RC4](https://modules.raku.org/dist/Crypt::RC4) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Crypt::RC4
  ===> Found: Crypt::RC4:ver<0.0.4>:auth<github:pdf-raku> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Crypt::RC4:ver<0.0.4>:auth<github:pdf-raku> to /mnt/data/zef-data/tmp/1643557773.28026.3450.608448665534/Crypt-RC4-0.0.4.tar.gz
  ===> Extraction [OK]: Crypt::RC4 to /mnt/data/zef-data/tmp/Crypt-RC4-0.0.4.tar.gz
  ===> Testing: Crypt::RC4:ver<0.0.4>:auth<github:pdf-raku>
  [Crypt::RC4] t/00basic.t .. ok
  [Crypt::RC4] All tests successful.
  [Crypt::RC4] Files=1, Tests=12,  3 wallclock secs ( 0.02 usr  0.01 sys +  3.13 cusr  0.13 csys =  3.29 CPU)
  [Crypt::RC4] Result: PASS
  ===> Testing [OK] for Crypt::RC4:ver<0.0.4>:auth<github:pdf-raku>
  ===> Installing: Crypt::RC4:ver<0.0.4>:auth<github:pdf-raku>
  ===> Install [OK] for Crypt::RC4:ver<0.0.4>:auth<github:pdf-raku>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Crypt::RC4
  ===> Found: Crypt::RC4:ver<0.0.4>:auth<github:pdf-raku> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Crypt::RC4:ver<0.0.4>:auth<github:pdf-raku> to /mnt/data/zef-data/tmp/1643557690.22033.9401.751820693602/Crypt-RC4-0.0.4.tar.gz
  ===> Extraction [OK]: Crypt::RC4 to /mnt/data/zef-data/tmp/Crypt-RC4-0.0.4.tar.gz
  ===> Testing: Crypt::RC4:ver<0.0.4>:auth<github:pdf-raku>
  [Crypt::RC4] This container does not reference a native integer
  [Crypt::RC4]   in submethod TWEAK at /mnt/data/zef-data/tmp/Crypt-RC4-0.0.4.tar.gz/Crypt-RC4-0.0.4/lib/Crypt/RC4.rakumod (Crypt::RC4) line 28
  [Crypt::RC4]   in sub RC4 at /mnt/data/zef-data/tmp/Crypt-RC4-0.0.4.tar.gz/Crypt-RC4-0.0.4/lib/Crypt/RC4.rakumod (Crypt::RC4) line 59
  [Crypt::RC4]   in block <unit> at t/00basic.t line 6
  [Crypt::RC4] t/00basic.t .. 
  [Crypt::RC4] Dubious, test returned 1 (wstat 256, 0x100)
  [Crypt::RC4] No subtests run 
  [Crypt::RC4] Test Summary Report
  [Crypt::RC4] -------------------
  [Crypt::RC4] t/00basic.t (Wstat: 256 Tests: 0 Failed: 0)
  [Crypt::RC4]   Non-zero exit status: 1
  [Crypt::RC4]   Parse errors: No plan found in TAP output
  [Crypt::RC4] Files=1, Tests=0,  2 wallclock secs ( 0.02 usr  0.00 sys +  2.48 cusr  0.11 csys =  2.61 CPU)
  [Crypt::RC4] Result: FAIL
  ===> Testing [FAIL]: Crypt::RC4:ver<0.0.4>:auth<github:pdf-raku>
  [Crypt::RC4] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Crypt::RC4:ver<0.0.4>:auth<github:pdf-raku>
  ===> Install [OK] for Crypt::RC4:ver<0.0.4>:auth<github:pdf-raku>

  ```
  </details>
* [ ] [Crypt::TweetNacl](https://modules.raku.org/dist/Crypt::TweetNacl) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Crypt::TweetNacl
  ===> Found: Crypt::TweetNacl:ver<0.0.3> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Crypt::TweetNacl:ver<0.0.3> to /mnt/data/zef-data/tmp/1643560722.305149.4193.78952288941/perl6-tweetnacl.git
  ===> Extraction [OK]: Crypt::TweetNacl to /mnt/data/zef-data/tmp/perl6-tweetnacl.git
  ===> Building: Crypt::TweetNacl:ver<0.0.3>
  [Crypt::TweetNacl] Command: /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/bin/perl6 -e require '/mnt/data/zef-data/tmp/perl6-tweetnacl.git/8bcf5477a6f445a0abb3f2ee3f77fb65c5561a12/Build.pm'; ::('Build').new.build('/mnt/data/zef-data/tmp/perl6-tweetnacl.git/8bcf5477a6f445a0abb3f2ee3f77fb65c5561a12') ?? exit(0) !! exit(1);
  [Crypt::TweetNacl] gcc -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3 -DNDEBUG  -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o  tweetnacl.o tweetnacl/src/tweetnacl.c
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c: In function ‘vn’:
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:9:31: warning: comparison of integer expressions of different signedness: ‘u32’ {aka ‘long unsigned int’} and ‘int’ [-Wsign-compare]
  [Crypt::TweetNacl]  #define FOR(i,n) for (i = 0;i < n;++i)
  [Crypt::TweetNacl]                                ^
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:66:3: note: in expansion of macro ‘FOR’
  [Crypt::TweetNacl]    FOR(i,n) d |= x[i]^y[i];
  [Crypt::TweetNacl]    ^~~
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c: In function ‘crypto_sign’:
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:9:31: warning: comparison of integer expressions of different signedness: ‘i64’ {aka ‘long long int’} and ‘u64’ {aka ‘long long unsigned int’} [-Wsign-compare]
  [Crypt::TweetNacl]  #define FOR(i,n) for (i = 0;i < n;++i)
  [Crypt::TweetNacl]                                ^
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:732:3: note: in expansion of macro ‘FOR’
  [Crypt::TweetNacl]    FOR(i,n) sm[64 + i] = m[i];
  [Crypt::TweetNacl]    ^~~
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c: In function ‘crypto_sign_open’:
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:9:31: warning: comparison of integer expressions of different signedness: ‘int’ and ‘u64’ {aka ‘long long unsigned int’} [-Wsign-compare]
  [Crypt::TweetNacl]  #define FOR(i,n) for (i = 0;i < n;++i)
  [Crypt::TweetNacl]                                ^
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:799:3: note: in expansion of macro ‘FOR’
  [Crypt::TweetNacl]    FOR(i,n) m[i] = sm[i];
  [Crypt::TweetNacl]    ^~~
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:9:31: warning: comparison of integer expressions of different signedness: ‘int’ and ‘u64’ {aka ‘long long unsigned int’} [-Wsign-compare]
  [Crypt::TweetNacl]  #define FOR(i,n) for (i = 0;i < n;++i)
  [Crypt::TweetNacl]                                ^
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:811:5: note: in expansion of macro ‘FOR’
  [Crypt::TweetNacl]      FOR(i,n) m[i] = 0;
  [Crypt::TweetNacl]      ^~~
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:9:31: warning: comparison of integer expressions of different signedness: ‘int’ and ‘u64’ {aka ‘long long unsigned int’} [-Wsign-compare]
  [Crypt::TweetNacl]  #define FOR(i,n) for (i = 0;i < n;++i)
  [Crypt::TweetNacl]                                ^
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:815:3: note: in expansion of macro ‘FOR’
  [Crypt::TweetNacl]    FOR(i,n) m[i] = sm[i + 64];
  [Crypt::TweetNacl]    ^~~
  [Crypt::TweetNacl] gcc -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3 -DNDEBUG  -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o  devurandom.o tweetnacl/contrib/randombytes/devurandom.c
  [Crypt::TweetNacl] gcc -shared -fPIC  -O3 -DNDEBUG -Wl,-rpath,"//tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/lib"  -lm -lpthread -lrt -ldl -o /mnt/data/zef-data/tmp/perl6-tweetnacl.git/8bcf5477a6f445a0abb3f2ee3f77fb65c5561a12/resources/libraries/libtweetnacl.so tweetnacl.o devurandom.o
  ===> Building [OK] for Crypt::TweetNacl:ver<0.0.3>
  ===> Testing: Crypt::TweetNacl:ver<0.0.3>
  [Crypt::TweetNacl] t/00-load.t ............... ok
  [Crypt::TweetNacl] t/01-basic.t .............. ok
  [Crypt::TweetNacl] t/02-random.t ............. ok
  [Crypt::TweetNacl] t/03-crypto_box.t ......... ok
  [Crypt::TweetNacl] t/04-box.t ................ ok
  [Crypt::TweetNacl] t/05-helpers.t ............ ok
  [Crypt::TweetNacl] t/06-sign.t ............... ok
  [Crypt::TweetNacl] t/07-crypto_secret_box.t .. ok
  [Crypt::TweetNacl] t/08-CryptoSecretBox.t .... ok
  [Crypt::TweetNacl] All tests successful.
  [Crypt::TweetNacl] Files=9, Tests=35, 17 wallclock secs ( 0.03 usr  0.02 sys + 19.16 cusr  1.11 csys = 20.32 CPU)
  [Crypt::TweetNacl] Result: PASS
  ===> Testing [OK] for Crypt::TweetNacl:ver<0.0.3>
  ===> Installing: Crypt::TweetNacl:ver<0.0.3>
  ===> Install [OK] for Crypt::TweetNacl:ver<0.0.3>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Crypt::TweetNacl
  ===> Found: Crypt::TweetNacl:ver<0.0.3> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Crypt::TweetNacl:ver<0.0.3> to /mnt/data/zef-data/tmp/1643560619.295961.2201.4517052476003/perl6-tweetnacl.git
  ===> Extraction [OK]: Crypt::TweetNacl to /mnt/data/zef-data/tmp/perl6-tweetnacl.git
  ===> Building: Crypt::TweetNacl:ver<0.0.3>
  [Crypt::TweetNacl] Command: /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/bin/perl6 -e require '/mnt/data/zef-data/tmp/perl6-tweetnacl.git/8bcf5477a6f445a0abb3f2ee3f77fb65c5561a12/Build.pm'; ::('Build').new.build('/mnt/data/zef-data/tmp/perl6-tweetnacl.git/8bcf5477a6f445a0abb3f2ee3f77fb65c5561a12') ?? exit(0) !! exit(1);
  [Crypt::TweetNacl] gcc -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3 -DNDEBUG  -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o  tweetnacl.o tweetnacl/src/tweetnacl.c
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c: In function ‘vn’:
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:9:31: warning: comparison of integer expressions of different signedness: ‘u32’ {aka ‘long unsigned int’} and ‘int’ [-Wsign-compare]
  [Crypt::TweetNacl]  #define FOR(i,n) for (i = 0;i < n;++i)
  [Crypt::TweetNacl]                                ^
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:66:3: note: in expansion of macro ‘FOR’
  [Crypt::TweetNacl]    FOR(i,n) d |= x[i]^y[i];
  [Crypt::TweetNacl]    ^~~
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c: In function ‘crypto_sign’:
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:9:31: warning: comparison of integer expressions of different signedness: ‘i64’ {aka ‘long long int’} and ‘u64’ {aka ‘long long unsigned int’} [-Wsign-compare]
  [Crypt::TweetNacl]  #define FOR(i,n) for (i = 0;i < n;++i)
  [Crypt::TweetNacl]                                ^
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:732:3: note: in expansion of macro ‘FOR’
  [Crypt::TweetNacl]    FOR(i,n) sm[64 + i] = m[i];
  [Crypt::TweetNacl]    ^~~
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c: In function ‘crypto_sign_open’:
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:9:31: warning: comparison of integer expressions of different signedness: ‘int’ and ‘u64’ {aka ‘long long unsigned int’} [-Wsign-compare]
  [Crypt::TweetNacl]  #define FOR(i,n) for (i = 0;i < n;++i)
  [Crypt::TweetNacl]                                ^
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:799:3: note: in expansion of macro ‘FOR’
  [Crypt::TweetNacl]    FOR(i,n) m[i] = sm[i];
  [Crypt::TweetNacl]    ^~~
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:9:31: warning: comparison of integer expressions of different signedness: ‘int’ and ‘u64’ {aka ‘long long unsigned int’} [-Wsign-compare]
  [Crypt::TweetNacl]  #define FOR(i,n) for (i = 0;i < n;++i)
  [Crypt::TweetNacl]                                ^
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:811:5: note: in expansion of macro ‘FOR’
  [Crypt::TweetNacl]      FOR(i,n) m[i] = 0;
  [Crypt::TweetNacl]      ^~~
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:9:31: warning: comparison of integer expressions of different signedness: ‘int’ and ‘u64’ {aka ‘long long unsigned int’} [-Wsign-compare]
  [Crypt::TweetNacl]  #define FOR(i,n) for (i = 0;i < n;++i)
  [Crypt::TweetNacl]                                ^
  [Crypt::TweetNacl] tweetnacl/src/tweetnacl.c:815:3: note: in expansion of macro ‘FOR’
  [Crypt::TweetNacl]    FOR(i,n) m[i] = sm[i + 64];
  [Crypt::TweetNacl]    ^~~
  [Crypt::TweetNacl] gcc -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3 -DNDEBUG  -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o  devurandom.o tweetnacl/contrib/randombytes/devurandom.c
  [Crypt::TweetNacl] gcc -shared -fPIC  -O3 -DNDEBUG -Wl,-rpath,"//tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/lib"  -lm -lpthread -lrt -ldl -o /mnt/data/zef-data/tmp/perl6-tweetnacl.git/8bcf5477a6f445a0abb3f2ee3f77fb65c5561a12/resources/libraries/libtweetnacl.so tweetnacl.o devurandom.o
  ===> Building [OK] for Crypt::TweetNacl:ver<0.0.3>
  ===> Testing: Crypt::TweetNacl:ver<0.0.3>
  [Crypt::TweetNacl] t/00-load.t ............... ok
  [Crypt::TweetNacl] t/01-basic.t .............. ok
  [Crypt::TweetNacl] t/02-random.t ............. ok
  [Crypt::TweetNacl] This container does not reference a native unsigned integer
  [Crypt::TweetNacl]   in sub remove_leading_elems at /mnt/data/zef-data/tmp/perl6-tweetnacl.git/8bcf5477a6f445a0abb3f2ee3f77fb65c5561a12/lib/Crypt/TweetNacl/Basics.pm6 (Crypt::TweetNacl::Basics) line 16
  [Crypt::TweetNacl]   in sub crypto_box_open at /mnt/data/zef-data/tmp/perl6-tweetnacl.git/8bcf5477a6f445a0abb3f2ee3f77fb65c5561a12/lib/Crypt/TweetNacl/PublicKey.pm6 (Crypt::TweetNacl::PublicKey) line 325
  [Crypt::TweetNacl]   in block <unit> at t/03-crypto_box.t line 14
  [Crypt::TweetNacl] t/03-crypto_box.t ......... 
  [Crypt::TweetNacl] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Crypt::TweetNacl] Failed 8/8 subtests 
  [Crypt::TweetNacl] t/04-box.t ................ ok
  [Crypt::TweetNacl] t/05-helpers.t ............ ok
  [Crypt::TweetNacl] This container does not reference a native unsigned integer
  [Crypt::TweetNacl]   in submethod BUILD at /mnt/data/zef-data/tmp/perl6-tweetnacl.git/8bcf5477a6f445a0abb3f2ee3f77fb65c5561a12/lib/Crypt/TweetNacl/Sign.pm6 (Crypt::TweetNacl::Sign) line 199
  [Crypt::TweetNacl]   in block <unit> at t/06-sign.t line 22
  [Crypt::TweetNacl] # You planned 7 tests, but ran 6
  [Crypt::TweetNacl] t/06-sign.t ............... 
  [Crypt::TweetNacl] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Crypt::TweetNacl] Failed 1/7 subtests 
  [Crypt::TweetNacl] t/07-crypto_secret_box.t .. ok
  [Crypt::TweetNacl] This container does not reference a native unsigned integer
  [Crypt::TweetNacl]   in sub remove_leading_elems at /mnt/data/zef-data/tmp/perl6-tweetnacl.git/8bcf5477a6f445a0abb3f2ee3f77fb65c5561a12/lib/Crypt/TweetNacl/Basics.pm6 (Crypt::TweetNacl::Basics) line 16
  [Crypt::TweetNacl]   in method decrypt at /mnt/data/zef-data/tmp/perl6-tweetnacl.git/8bcf5477a6f445a0abb3f2ee3f77fb65c5561a12/lib/Crypt/TweetNacl/SecretKey.pm6 (Crypt::TweetNacl::SecretKey) line 222
  [Crypt::TweetNacl]   in method decrypt at /mnt/data/zef-data/tmp/perl6-tweetnacl.git/8bcf5477a6f445a0abb3f2ee3f77fb65c5561a12/lib/Crypt/TweetNacl/SecretKey.pm6 (Crypt::TweetNacl::SecretKey) line 227
  [Crypt::TweetNacl]   in block <unit> at t/08-CryptoSecretBox.t line 23
  [Crypt::TweetNacl] t/08-CryptoSecretBox.t .... 
  [Crypt::TweetNacl] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Crypt::TweetNacl] Failed 1/1 subtests 
  [Crypt::TweetNacl] Test Summary Report
  [Crypt::TweetNacl] -------------------
  [Crypt::TweetNacl] t/03-crypto_box.t       (Wstat: 65280 Tests: 0 Failed: 0)
  [Crypt::TweetNacl]   Non-zero exit status: 255
  [Crypt::TweetNacl]   Parse errors: Bad plan.  You planned 8 tests but ran 0.
  [Crypt::TweetNacl] t/06-sign.t             (Wstat: 65280 Tests: 6 Failed: 0)
  [Crypt::TweetNacl]   Non-zero exit status: 255
  [Crypt::TweetNacl]   Parse errors: Bad plan.  You planned 7 tests but ran 6.
  [Crypt::TweetNacl] t/08-CryptoSecretBox.t  (Wstat: 65280 Tests: 0 Failed: 0)
  [Crypt::TweetNacl]   Non-zero exit status: 255
  [Crypt::TweetNacl]   Parse errors: Bad plan.  You planned 1 tests but ran 0.
  [Crypt::TweetNacl] Files=9, Tests=25, 15 wallclock secs ( 0.05 usr  0.00 sys + 16.41 cusr  0.84 csys = 17.30 CPU)
  [Crypt::TweetNacl] Result: FAIL
  ===> Testing [FAIL]: Crypt::TweetNacl:ver<0.0.3>
  [Crypt::TweetNacl] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Crypt::TweetNacl:ver<0.0.3>
  ===> Install [OK] for Crypt::TweetNacl:ver<0.0.3>

  ```
  </details>
* [ ] [Data::TextOrBinary](https://modules.raku.org/dist/Data::TextOrBinary) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Data::TextOrBinary
  ===> Found: Data::TextOrBinary:ver<1.0> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Data::TextOrBinary:ver<1.0> to /mnt/data/zef-data/tmp/1643557822.31904.3542.195914442523/p6-data-textorbinary.git
  ===> Extraction [OK]: Data::TextOrBinary to /mnt/data/zef-data/tmp/p6-data-textorbinary.git
  ===> Testing: Data::TextOrBinary:ver<1.0>
  [Data::TextOrBinary] t/blob.t .. ok
  [Data::TextOrBinary] t/file.t .. ok
  [Data::TextOrBinary] All tests successful.
  [Data::TextOrBinary] Files=2, Tests=9,  4 wallclock secs ( 0.03 usr  0.01 sys +  2.97 cusr  0.20 csys =  3.21 CPU)
  [Data::TextOrBinary] Result: PASS
  ===> Testing [OK] for Data::TextOrBinary:ver<1.0>
  ===> Installing: Data::TextOrBinary:ver<1.0>
  ===> Install [OK] for Data::TextOrBinary:ver<1.0>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Data::TextOrBinary
  ===SORRY!=== Error while compiling /mnt/installed/Data::TextOrBinary_1.0/sources/67B0D0DC00768407663BB93EF5C85FCBA1409669 (Data::TextOrBinary)
  An exception occurred while evaluating a constant
  at /mnt/installed/Data::TextOrBinary_1.0/sources/67B0D0DC00768407663BB93EF5C85FCBA1409669 (Data::TextOrBinary):1
  Exception details:
    ===SORRY!=== Error while compiling 
    This container does not reference a native integer
    at :

  ===> Found: Data::TextOrBinary:ver<1.0> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Data::TextOrBinary:ver<1.0> to /mnt/data/zef-data/tmp/1643557741.25742.932.5132110664325/p6-data-textorbinary.git
  ===> Extraction [OK]: Data::TextOrBinary to /mnt/data/zef-data/tmp/p6-data-textorbinary.git
  ===> Testing: Data::TextOrBinary:ver<1.0>
  [Data::TextOrBinary] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/p6-data-textorbinary.git/138289584f63ed522f20aeda26d974e3aa85a43f/t/blob.t
  [Data::TextOrBinary] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/p6-data-textorbinary.git/138289584f63ed522f20aeda26d974e3aa85a43f/lib/Data/TextOrBinary.pm6 (Data::TextOrBinary)
  [Data::TextOrBinary] An exception occurred while evaluating a constant
  [Data::TextOrBinary] at /mnt/data/zef-data/tmp/p6-data-textorbinary.git/138289584f63ed522f20aeda26d974e3aa85a43f/lib/Data/TextOrBinary.pm6 (Data::TextOrBinary):1
  [Data::TextOrBinary] Exception details:
  [Data::TextOrBinary]   ===SORRY!=== Error while compiling 
  [Data::TextOrBinary]   This container does not reference a native integer
  [Data::TextOrBinary]   at :
  [Data::TextOrBinary] at /mnt/data/zef-data/tmp/p6-data-textorbinary.git/138289584f63ed522f20aeda26d974e3aa85a43f/t/blob.t:2
  [Data::TextOrBinary] t/blob.t .. 
  [Data::TextOrBinary] Dubious, test returned 1 (wstat 256, 0x100)
  [Data::TextOrBinary] No subtests run 
  [Data::TextOrBinary] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/p6-data-textorbinary.git/138289584f63ed522f20aeda26d974e3aa85a43f/t/file.t
  [Data::TextOrBinary] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/p6-data-textorbinary.git/138289584f63ed522f20aeda26d974e3aa85a43f/lib/Data/TextOrBinary.pm6 (Data::TextOrBinary)
  [Data::TextOrBinary] An exception occurred while evaluating a constant
  [Data::TextOrBinary] at /mnt/data/zef-data/tmp/p6-data-textorbinary.git/138289584f63ed522f20aeda26d974e3aa85a43f/lib/Data/TextOrBinary.pm6 (Data::TextOrBinary):1
  [Data::TextOrBinary] Exception details:
  [Data::TextOrBinary]   ===SORRY!=== Error while compiling 
  [Data::TextOrBinary]   This container does not reference a native integer
  [Data::TextOrBinary]   at :
  [Data::TextOrBinary] at /mnt/data/zef-data/tmp/p6-data-textorbinary.git/138289584f63ed522f20aeda26d974e3aa85a43f/t/file.t:2
  [Data::TextOrBinary] t/file.t .. 
  [Data::TextOrBinary] Dubious, test returned 1 (wstat 256, 0x100)
  [Data::TextOrBinary] No subtests run 
  [Data::TextOrBinary] Test Summary Report
  [Data::TextOrBinary] -------------------
  [Data::TextOrBinary] t/blob.t (Wstat: 256 Tests: 0 Failed: 0)
  [Data::TextOrBinary]   Non-zero exit status: 1
  [Data::TextOrBinary]   Parse errors: No plan found in TAP output
  [Data::TextOrBinary] t/file.t (Wstat: 256 Tests: 0 Failed: 0)
  [Data::TextOrBinary]   Non-zero exit status: 1
  [Data::TextOrBinary]   Parse errors: No plan found in TAP output
  [Data::TextOrBinary] Files=2, Tests=0,  2 wallclock secs ( 0.01 usr  0.01 sys +  2.07 cusr  0.19 csys =  2.28 CPU)
  [Data::TextOrBinary] Result: FAIL
  ===> Testing [FAIL]: Data::TextOrBinary:ver<1.0>
  [Data::TextOrBinary] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Data::TextOrBinary:ver<1.0>
  ===> Install [FAIL] for Data::TextOrBinary:ver<1.0>: ===SORRY!=== Error while compiling /mnt/installed/Data::TextOrBinary_1.0/sources/67B0D0DC00768407663BB93EF5C85FCBA1409669 (Data::TextOrBinary)
  An exception occurred while evaluating a constant
  at /mnt/installed/Data::TextOrBinary_1.0/sources/67B0D0DC00768407663BB93EF5C85FCBA1409669 (Data::TextOrBinary):1
  Exception details:
    ===SORRY!=== Error while compiling 
    This container does not reference a native integer
    at :


  ```
  </details>
* [ ] [Digest](https://modules.raku.org/dist/Digest) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Digest
  ===> Found: Digest:ver<0.4.0> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Digest:ver<0.4.0> to /mnt/data/zef-data/tmp/1643557857.34696.6512.245911646321/libdigest-raku.git
  ===> Extraction [OK]: Digest to /mnt/data/zef-data/tmp/libdigest-raku.git
  ===> Testing: Digest:ver<0.4.0>
  [Digest] t/digest.t .. ok
  [Digest] t/ripemd.t .. ok
  [Digest] t/sha.t ..... ok
  [Digest] All tests successful.
  [Digest] Files=3, Tests=20, 11 wallclock secs ( 0.03 usr  0.01 sys +  9.83 cusr  0.53 csys = 10.40 CPU)
  [Digest] Result: PASS
  ===> Testing [OK] for Digest:ver<0.4.0>
  ===> Installing: Digest:ver<0.4.0>
  compiling...
  ===> Install [OK] for Digest:ver<0.4.0>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Digest
  ===> Found: Digest:ver<0.4.0> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Digest:ver<0.4.0> to /mnt/data/zef-data/tmp/1643557762.27827.6709.030742500547/libdigest-raku.git
  ===> Extraction [OK]: Digest to /mnt/data/zef-data/tmp/libdigest-raku.git
  ===> Testing: Digest:ver<0.4.0>
  [Digest] Cannot unbox negative bigint into native unsigned integer
  [Digest]   in sub  at /mnt/data/zef-data/tmp/libdigest-raku.git/19692e4f71cec4b966a9d583a9a9c8a510671b51/lib/Digest.rakumod (Digest) line 9
  [Digest]   in sub md5-block at /mnt/data/zef-data/tmp/libdigest-raku.git/19692e4f71cec4b966a9d583a9a9c8a510671b51/lib/Digest.rakumod (Digest) line 37
  [Digest]   in sub md5 at /mnt/data/zef-data/tmp/libdigest-raku.git/19692e4f71cec4b966a9d583a9a9c8a510671b51/lib/Digest.rakumod (Digest) line 49
  [Digest]   in block <unit> at t/digest.t line 6
  [Digest] t/digest.t .. 
  [Digest] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Digest] Failed 10/10 subtests 
  [Digest] Cannot unbox negative bigint into native unsigned integer
  [Digest]   in sub rotl at /mnt/data/zef-data/tmp/libdigest-raku.git/19692e4f71cec4b966a9d583a9a9c8a510671b51/lib/Digest/RIPEMD.rakumod (Digest::RIPEMD) line 11
  [Digest]   in block  at /mnt/data/zef-data/tmp/libdigest-raku.git/19692e4f71cec4b966a9d583a9a9c8a510671b51/lib/Digest/RIPEMD.rakumod (Digest::RIPEMD) line 73
  [Digest]   in sub rmd160 at /mnt/data/zef-data/tmp/libdigest-raku.git/19692e4f71cec4b966a9d583a9a9c8a510671b51/lib/Digest/RIPEMD.rakumod (Digest::RIPEMD) line 64
  [Digest]   in sub rmd160 at /mnt/data/zef-data/tmp/libdigest-raku.git/19692e4f71cec4b966a9d583a9a9c8a510671b51/lib/Digest/RIPEMD.rakumod (Digest::RIPEMD) line 52
  [Digest]   in block <unit> at t/ripemd.t line 17
  [Digest] t/ripemd.t .. 
  [Digest] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Digest] Failed 8/8 subtests 
  [Digest] t/sha.t ..... ok
  [Digest] Test Summary Report
  [Digest] -------------------
  [Digest] t/digest.t (Wstat: 65280 Tests: 0 Failed: 0)
  [Digest]   Non-zero exit status: 255
  [Digest]   Parse errors: Bad plan.  You planned 10 tests but ran 0.
  [Digest] t/ripemd.t (Wstat: 65280 Tests: 0 Failed: 0)
  [Digest]   Non-zero exit status: 255
  [Digest]   Parse errors: Bad plan.  You planned 8 tests but ran 0.
  [Digest] Files=3, Tests=2,  9 wallclock secs ( 0.03 usr  0.00 sys +  7.91 cusr  0.38 csys =  8.32 CPU)
  [Digest] Result: FAIL
  ===> Testing [FAIL]: Digest:ver<0.4.0>
  [Digest] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Digest:ver<0.4.0>
  compiling...
  ===> Install [OK] for Digest:ver<0.4.0>

  ```
  </details>
* [ ] [Digest::HMAC](https://modules.raku.org/dist/Digest::HMAC) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Digest::HMAC
  ===> Found: Digest::HMAC:ver<1.0.2>:auth<github:retupmoca> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Digest::HMAC:ver<1.0.2>:auth<github:retupmoca> to /mnt/data/zef-data/tmp/1643560440.279487.3753.0857600906043/Raku-Digest-HMAC.git
  ===> Extraction [OK]: Digest::HMAC to /mnt/data/zef-data/tmp/Raku-Digest-HMAC.git
  ===> Testing: Digest::HMAC:ver<1.0.2>:auth<github:retupmoca>
  [Digest::HMAC] t/01-basic.t .. ok
  [Digest::HMAC] All tests successful.
  [Digest::HMAC] Files=1, Tests=6,  7 wallclock secs ( 0.02 usr  0.00 sys +  7.06 cusr  0.38 csys =  7.46 CPU)
  [Digest::HMAC] Result: PASS
  ===> Testing [OK] for Digest::HMAC:ver<1.0.2>:auth<github:retupmoca>
  ===> Installing: Digest::HMAC:ver<1.0.2>:auth<github:retupmoca>
  ===> Install [OK] for Digest::HMAC:ver<1.0.2>:auth<github:retupmoca>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Digest::HMAC
  ===> Found: Digest::HMAC:ver<1.0.2>:auth<github:retupmoca> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Digest::HMAC:ver<1.0.2>:auth<github:retupmoca> to /mnt/data/zef-data/tmp/1643560362.273049.2751.7700193594965/Raku-Digest-HMAC.git
  ===> Extraction [OK]: Digest::HMAC to /mnt/data/zef-data/tmp/Raku-Digest-HMAC.git
  ===> Testing: Digest::HMAC:ver<1.0.2>:auth<github:retupmoca>
  [Digest::HMAC] Cannot unbox negative bigint into native unsigned integer
  [Digest::HMAC]   in sub  at /mnt/installed/Digest_0.4.0/sources/5A8D494FB2AE06FC0FAA8252FB8F0D20D35390A5 (Digest) line 9
  [Digest::HMAC]   in sub md5-block at /mnt/installed/Digest_0.4.0/sources/5A8D494FB2AE06FC0FAA8252FB8F0D20D35390A5 (Digest) line 37
  [Digest::HMAC]   in sub md5 at /mnt/installed/Digest_0.4.0/sources/5A8D494FB2AE06FC0FAA8252FB8F0D20D35390A5 (Digest) line 49
  [Digest::HMAC]   in sub hmac at /mnt/data/zef-data/tmp/Raku-Digest-HMAC.git/3d631fdb0c294ef45c16aba5105fd0a79b730718/lib/Digest/HMAC.pm6 (Digest::HMAC) line 15
  [Digest::HMAC]   in sub hmac-hex at /mnt/data/zef-data/tmp/Raku-Digest-HMAC.git/3d631fdb0c294ef45c16aba5105fd0a79b730718/lib/Digest/HMAC.pm6 (Digest::HMAC) line 22
  [Digest::HMAC]   in block <unit> at t/01-basic.t line 11
  [Digest::HMAC] t/01-basic.t .. 
  [Digest::HMAC] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Digest::HMAC] Failed 6/6 subtests 
  [Digest::HMAC] Test Summary Report
  [Digest::HMAC] -------------------
  [Digest::HMAC] t/01-basic.t (Wstat: 65280 Tests: 0 Failed: 0)
  [Digest::HMAC]   Non-zero exit status: 255
  [Digest::HMAC]   Parse errors: Bad plan.  You planned 6 tests but ran 0.
  [Digest::HMAC] Files=1, Tests=0,  1 wallclock secs ( 0.01 usr  0.00 sys +  1.41 cusr  0.15 csys =  1.57 CPU)
  [Digest::HMAC] Result: FAIL
  ===> Testing [FAIL]: Digest::HMAC:ver<1.0.2>:auth<github:retupmoca>
  [Digest::HMAC] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Digest::HMAC:ver<1.0.2>:auth<github:retupmoca>
  ===> Install [OK] for Digest::HMAC:ver<1.0.2>:auth<github:retupmoca>

  ```
  </details>
* [ ] [File::Find::Duplicates](https://modules.raku.org/dist/File::Find::Duplicates) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: File::Find::Duplicates
  ===> Found: File::Find::Duplicates [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: File::Find::Duplicates to /mnt/data/zef-data/tmp/1643560444.279770.8519.297968285515/perl6-File-Find-Duplicates.git
  ===> Extraction [OK]: File::Find::Duplicates to /mnt/data/zef-data/tmp/perl6-File-Find-Duplicates.git
  ===> Testing: File::Find::Duplicates
  [File::Find::Duplicates] t/00-basic.t .. ok
  [File::Find::Duplicates] All tests successful.
  [File::Find::Duplicates] Files=1, Tests=7,  8 wallclock secs ( 0.02 usr  0.00 sys +  7.76 cusr  0.56 csys =  8.34 CPU)
  [File::Find::Duplicates] Result: PASS
  ===> Testing [OK] for File::Find::Duplicates
  ===> Installing: File::Find::Duplicates
  ===> Install [OK] for File::Find::Duplicates

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: File::Find::Duplicates
  ===> Found: File::Find::Duplicates [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: File::Find::Duplicates to /mnt/data/zef-data/tmp/1643560364.273152.3468.7538500278292/perl6-File-Find-Duplicates.git
  ===> Extraction [OK]: File::Find::Duplicates to /mnt/data/zef-data/tmp/perl6-File-Find-Duplicates.git
  ===> Testing: File::Find::Duplicates
  [File::Find::Duplicates] Cannot unbox negative bigint into native unsigned integer
  [File::Find::Duplicates]   in sub  at /mnt/installed/Digest_0.4.0/sources/5A8D494FB2AE06FC0FAA8252FB8F0D20D35390A5 (Digest) line 9
  [File::Find::Duplicates]   in sub md5-block at /mnt/installed/Digest_0.4.0/sources/5A8D494FB2AE06FC0FAA8252FB8F0D20D35390A5 (Digest) line 37
  [File::Find::Duplicates]   in sub md5 at /mnt/installed/Digest_0.4.0/sources/5A8D494FB2AE06FC0FAA8252FB8F0D20D35390A5 (Digest) line 49
  [File::Find::Duplicates]   in sub computeMD5 at /mnt/data/zef-data/tmp/perl6-File-Find-Duplicates.git/bb592644b1c9ba926980bc4159ba17a1a23551c5/lib/File/Find/Duplicates.pm6 (File::Find::Duplicates) line 55
  [File::Find::Duplicates]   in block  at /mnt/data/zef-data/tmp/perl6-File-Find-Duplicates.git/bb592644b1c9ba926980bc4159ba17a1a23551c5/lib/File/Find/Duplicates.pm6 (File::Find::Duplicates) line 31
  [File::Find::Duplicates]   in sub find_duplicates at /mnt/data/zef-data/tmp/perl6-File-Find-Duplicates.git/bb592644b1c9ba926980bc4159ba17a1a23551c5/lib/File/Find/Duplicates.pm6 (File::Find::Duplicates) line 21
  [File::Find::Duplicates]   in block <unit> at t/00-basic.t line 7
  [File::Find::Duplicates] t/00-basic.t .. 
  [File::Find::Duplicates] Dubious, test returned 255 (wstat 65280, 0xff00)
  [File::Find::Duplicates] Failed 7/7 subtests 
  [File::Find::Duplicates] Test Summary Report
  [File::Find::Duplicates] -------------------
  [File::Find::Duplicates] t/00-basic.t (Wstat: 65280 Tests: 0 Failed: 0)
  [File::Find::Duplicates]   Non-zero exit status: 255
  [File::Find::Duplicates]   Parse errors: Bad plan.  You planned 7 tests but ran 0.
  [File::Find::Duplicates] Files=1, Tests=0,  3 wallclock secs ( 0.02 usr  0.01 sys +  2.32 cusr  0.07 csys =  2.42 CPU)
  [File::Find::Duplicates] Result: FAIL
  ===> Testing [FAIL]: File::Find::Duplicates
  [File::Find::Duplicates] Failed to get passing tests, but continuing with --force-test
  ===> Installing: File::Find::Duplicates
  ===> Install [OK] for File::Find::Duplicates

  ```
  </details>
* [ ] [Font::FreeType](https://modules.raku.org/dist/Font::FreeType) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Font::FreeType
  ===> Found: Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643560769.309509.6807.022882249637/Font-FreeType-0.3.8.tar.gz
  ===> Extraction [OK]: Font::FreeType to /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz
  ===> Building: Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD>
  [Font::FreeType] Command: /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/bin/perl6 -e require '/mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/Build.pm'; ::('Build').new.build('/mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8') ?? exit(0) !! exit(1);
  [Font::FreeType] make: Nothing to be done for 'all'.
  [Font::FreeType] make: Nothing to be done for 'all'.
  ===> Building [OK] for Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD>
  ===> Testing: Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD>
  [Font::FreeType] FreeType2 version is 2.9.1
  [Font::FreeType] t/00-basic.t ............... ok
  [Font::FreeType] t/01-face.t ................ ok
  [Font::FreeType] t/10metrics_5x7bdf.t ....... ok
  [Font::FreeType] t/10metrics_oldstandart.t .. ok
  [Font::FreeType] t/10metrics_postscript.t ... ok
  [Font::FreeType] t/10metrics_verasans.t ..... ok
  [Font::FreeType] t/20bitmap.t ............... ok
  [Font::FreeType] t/30render.t ............... ok
  [Font::FreeType] t/tt_sfnt.t ................ ok
  [Font::FreeType] All tests successful.
  [Font::FreeType] Files=9, Tests=3549, 41 wallclock secs ( 0.27 usr  0.03 sys + 47.68 cusr  2.54 csys = 50.52 CPU)
  [Font::FreeType] Result: PASS
  ===> Testing [OK] for Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD>
  ===> Installing: Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD>
  ===> Install [OK] for Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD>

  1 bin/ script [font-say] installed to:
  /tmp/PDz2g1QI8v/bin

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Font::FreeType
  ===> Found: Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643560633.297463.7634.964391986749/Font-FreeType-0.3.8.tar.gz
  ===> Extraction [OK]: Font::FreeType to /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz
  ===> Building: Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD>
  [Font::FreeType] Command: /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/bin/perl6 -e require '/mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/Build.pm'; ::('Build').new.build('/mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8') ?? exit(0) !! exit(1);
  [Font::FreeType] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3 -DNDEBUG  -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/ft6_outline.o src/ft6_outline.c -I/usr/include/freetype2 
  [Font::FreeType] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3 -DNDEBUG  -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/ft6_glyph.o src/ft6_glyph.c -I/usr/include/freetype2 
  [Font::FreeType] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3 -DNDEBUG  -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/ft6_glyphslot.o src/ft6_glyphslot.c -I/usr/include/freetype2 
  [Font::FreeType] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3 -DNDEBUG  -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -o src/ft6_bitmap.o src/ft6_bitmap.c -I/usr/include/freetype2 
  [Font::FreeType] gcc -shared -fPIC  -O3 -DNDEBUG -Wl,-rpath,"//tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/lib" -o resources/libraries/libft6.so \
  [Font::FreeType]         src/ft6_outline.o src/ft6_glyph.o src/ft6_glyphslot.o src/ft6_bitmap.o \
  [Font::FreeType]         -lfreetype 
  [Font::FreeType] make: Nothing to be done for 'all'.
  ===> Building [OK] for Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD>
  ===> Testing: Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD>
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/00-basic.t
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap)
  [Font::FreeType] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap):2
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face):11
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType):5
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/00-basic.t:3
  [Font::FreeType] t/00-basic.t ............... 
  [Font::FreeType] Dubious, test returned 1 (wstat 256, 0x100)
  [Font::FreeType] No subtests run 
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/01-face.t
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap)
  [Font::FreeType] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap):2
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face):11
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType):5
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/01-face.t:3
  [Font::FreeType] t/01-face.t ................ 
  [Font::FreeType] Dubious, test returned 1 (wstat 256, 0x100)
  [Font::FreeType] No subtests run 
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/10metrics_5x7bdf.t
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap)
  [Font::FreeType] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap):2
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face):11
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType):5
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/10metrics_5x7bdf.t:5
  [Font::FreeType] t/10metrics_5x7bdf.t ....... 
  [Font::FreeType] Dubious, test returned 1 (wstat 256, 0x100)
  [Font::FreeType] No subtests run 
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/10metrics_oldstandart.t
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap)
  [Font::FreeType] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap):2
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face):11
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType):5
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/10metrics_oldstandart.t:7
  [Font::FreeType] t/10metrics_oldstandart.t .. 
  [Font::FreeType] Dubious, test returned 1 (wstat 256, 0x100)
  [Font::FreeType] No subtests run 
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/10metrics_postscript.t
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap)
  [Font::FreeType] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap):2
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face):11
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType):5
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/10metrics_postscript.t:4
  [Font::FreeType] t/10metrics_postscript.t ... 
  [Font::FreeType] Dubious, test returned 1 (wstat 256, 0x100)
  [Font::FreeType] No subtests run 
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/10metrics_verasans.t
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap)
  [Font::FreeType] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap):2
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face):11
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType):5
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/10metrics_verasans.t:11
  [Font::FreeType] t/10metrics_verasans.t ..... 
  [Font::FreeType] Dubious, test returned 1 (wstat 256, 0x100)
  [Font::FreeType] No subtests run 
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/20bitmap.t
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap)
  [Font::FreeType] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap):2
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face):11
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType):5
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/20bitmap.t:7
  [Font::FreeType] t/20bitmap.t ............... 
  [Font::FreeType] Dubious, test returned 1 (wstat 256, 0x100)
  [Font::FreeType] No subtests run 
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/30render.t
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap)
  [Font::FreeType] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap):2
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face):11
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType):5
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/30render.t:3
  [Font::FreeType] t/30render.t ............... 
  [Font::FreeType] Dubious, test returned 1 (wstat 256, 0x100)
  [Font::FreeType] No subtests run 
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/tt_sfnt.t
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face)
  [Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap)
  [Font::FreeType] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/BitMap.rakumod (Font::FreeType::BitMap):2
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType/Face.rakumod (Font::FreeType::Face):11
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/lib/Font/FreeType.rakumod (Font::FreeType):5
  [Font::FreeType] at /mnt/data/zef-data/tmp/Font-FreeType-0.3.8.tar.gz/Font-FreeType-0.3.8/t/tt_sfnt.t:4
  [Font::FreeType] t/tt_sfnt.t ................ 
  [Font::FreeType] Dubious, test returned 1 (wstat 256, 0x100)
  [Font::FreeType] No subtests run 
  [Font::FreeType] Test Summary Report
  [Font::FreeType] -------------------
  [Font::FreeType] t/00-basic.t             (Wstat: 256 Tests: 0 Failed: 0)
  [Font::FreeType]   Non-zero exit status: 1
  [Font::FreeType]   Parse errors: No plan found in TAP output
  [Font::FreeType] t/01-face.t              (Wstat: 256 Tests: 0 Failed: 0)
  [Font::FreeType]   Non-zero exit status: 1
  [Font::FreeType]   Parse errors: No plan found in TAP output
  [Font::FreeType] t/10metrics_5x7bdf.t     (Wstat: 256 Tests: 0 Failed: 0)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2

  at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11

  at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5

  [Font::FreeType]   Non-zero exit status: 1
  [Font::FreeType]   Parse errors: No plan found in TAP output
  [Font::FreeType] t/10metrics_oldstandart.t (Wstat: 256 Tests: 0 Failed: 0)
  [Font::FreeType]   Non-zero exit status: 1
  [Font::FreeType]   Parse errors: No plan found in TAP output
  [Font::FreeType] t/10metrics_postscript.t (Wstat: 256 Tests: 0 Failed: 0)
  [Font::FreeType]   Non-zero exit status: 1
  [Font::FreeType]   Parse errors: No plan found in TAP output
  [Font::FreeType] t/10metrics_verasans.t   (Wstat: 256 Tests: 0 Failed: 0)
  [Font::FreeType]   Non-zero exit status: 1
  [Font::FreeType]   Parse errors: No plan found in TAP output
  [Font::FreeType] t/20bitmap.t             (Wstat: 256 Tests: 0 Failed: 0)
  [Font::FreeType]   Non-zero exit status: 1
  [Font::FreeType]   Parse errors: No plan found in TAP output
  [Font::FreeType] t/30render.t             (Wstat: 256 Tests: 0 Failed: 0)
  [Font::FreeType]   Non-zero exit status: 1
  [Font::FreeType]   Parse errors: No plan found in TAP output
  [Font::FreeType] t/tt_sfnt.t              (Wstat: 256 Tests: 0 Failed: 0)
  [Font::FreeType]   Non-zero exit status: 1
  [Font::FreeType]   Parse errors: No plan found in TAP output
  [Font::FreeType] Files=9, Tests=0, 46 wallclock secs ( 0.04 usr  0.01 sys + 50.20 cusr  2.88 csys = 53.13 CPU)
  [Font::FreeType] Result: FAIL
  ===> Testing [FAIL]: Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD>
  [Font::FreeType] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD>
  ===> Install [FAIL] for Font::FreeType:ver<0.3.8>:auth<cpan:WARRINGD>: ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2

  at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11

  at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5


  ```
  </details>
* [ ] [HTTP::HPACK](https://modules.raku.org/dist/HTTP::HPACK) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: HTTP::HPACK
  ===> Found: HTTP::HPACK:ver<0.9.2> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: HTTP::HPACK:ver<0.9.2> to /mnt/data/zef-data/tmp/1643558076.52807.4338.335901030731/p6-http-hpack.git
  ===> Extraction [OK]: HTTP::HPACK to /mnt/data/zef-data/tmp/p6-http-hpack.git
  ===> Testing: HTTP::HPACK:ver<0.9.2>
  [HTTP::HPACK] t/examples.t .. ok
  [HTTP::HPACK] All tests successful.
  [HTTP::HPACK] Files=1, Tests=55,  6 wallclock secs ( 0.03 usr  0.00 sys +  5.61 cusr  0.17 csys =  5.81 CPU)
  [HTTP::HPACK] Result: PASS
  ===> Testing [OK] for HTTP::HPACK:ver<0.9.2>
  ===> Installing: HTTP::HPACK:ver<0.9.2>
  ===> Install [OK] for HTTP::HPACK:ver<0.9.2>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: HTTP::HPACK
  ===> Found: HTTP::HPACK:ver<0.9.2> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: HTTP::HPACK:ver<0.9.2> to /mnt/data/zef-data/tmp/1643557991.46665.3243.6062600650594/p6-http-hpack.git
  ===> Extraction [OK]: HTTP::HPACK to /mnt/data/zef-data/tmp/p6-http-hpack.git
  ===> Testing: HTTP::HPACK:ver<0.9.2>
  [HTTP::HPACK] This container does not reference a native integer
  [HTTP::HPACK]   in block  at /mnt/data/zef-data/tmp/p6-http-hpack.git/608a74c5f56d76891ce9c7f9422320e9fdd5b6af/lib/HTTP/HPACK.pm6 (HTTP::HPACK) line 475
  [HTTP::HPACK]   in sub decode-int at /mnt/data/zef-data/tmp/p6-http-hpack.git/608a74c5f56d76891ce9c7f9422320e9fdd5b6af/lib/HTTP/HPACK.pm6 (HTTP::HPACK) line 471
  [HTTP::HPACK]   in block <unit> at t/examples.t line 24
  [HTTP::HPACK] t/examples.t .. 
  [HTTP::HPACK] Dubious, test returned 1 (wstat 256, 0x100)
  [HTTP::HPACK] All 4 subtests passed 
  [HTTP::HPACK] Test Summary Report
  [HTTP::HPACK] -------------------
  [HTTP::HPACK] t/examples.t (Wstat: 256 Tests: 4 Failed: 0)
  [HTTP::HPACK]   Non-zero exit status: 1
  [HTTP::HPACK]   Parse errors: No plan found in TAP output
  [HTTP::HPACK] Files=1, Tests=4,  5 wallclock secs ( 0.02 usr  0.00 sys +  4.59 cusr  0.16 csys =  4.77 CPU)
  [HTTP::HPACK] Result: FAIL
  ===> Testing [FAIL]: HTTP::HPACK:ver<0.9.2>
  [HTTP::HPACK] Failed to get passing tests, but continuing with --force-test
  ===> Installing: HTTP::HPACK:ver<0.9.2>
  ===> Install [OK] for HTTP::HPACK:ver<0.9.2>

  ```
  </details>
* [ ] [HTTP::Signature](https://modules.raku.org/dist/HTTP::Signature) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: HTTP::Signature
  ===> Found: HTTP::Signature:ver<0.1.1> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: HTTP::Signature:ver<0.1.1> to /mnt/data/zef-data/tmp/1643562739.492238.6246.44864874058/Perl6-HTTP-Signature.git
  ===> Extraction [OK]: HTTP::Signature to /mnt/data/zef-data/tmp/Perl6-HTTP-Signature.git
  ===> Testing: HTTP::Signature:ver<0.1.1>
  [HTTP::Signature] t/010-load.t .... ok
  [HTTP::Signature] t/020-basic.t ... ok
  [HTTP::Signature] t/030-verify.t .. ok
  [HTTP::Signature] All tests successful.
  [HTTP::Signature] Files=3, Tests=10, 62 wallclock secs ( 0.02 usr  0.00 sys + 59.66 cusr  3.80 csys = 63.48 CPU)
  [HTTP::Signature] Result: PASS
  ===> Testing [OK] for HTTP::Signature:ver<0.1.1>
  ===> Installing: HTTP::Signature:ver<0.1.1>
  ===> Install [OK] for HTTP::Signature:ver<0.1.1>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: HTTP::Signature
  ===> Found: HTTP::Signature:ver<0.1.1> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: HTTP::Signature:ver<0.1.1> to /mnt/data/zef-data/tmp/1643562635.484673.8490.128873485284/Perl6-HTTP-Signature.git
  ===> Extraction [OK]: HTTP::Signature to /mnt/data/zef-data/tmp/Perl6-HTTP-Signature.git
  ===> Testing: HTTP::Signature:ver<0.1.1>
  [HTTP::Signature] t/010-load.t .... ok
  [HTTP::Signature] t/020-basic.t ... ok
  [HTTP::Signature] Cannot unbox negative bigint into native unsigned integer
  [HTTP::Signature]   in sub  at /mnt/installed/Digest_0.4.0/sources/5A8D494FB2AE06FC0FAA8252FB8F0D20D35390A5 (Digest) line 9
  [HTTP::Signature]   in sub md5-block at /mnt/installed/Digest_0.4.0/sources/5A8D494FB2AE06FC0FAA8252FB8F0D20D35390A5 (Digest) line 37
  [HTTP::Signature]   in sub md5 at /mnt/installed/Digest_0.4.0/sources/5A8D494FB2AE06FC0FAA8252FB8F0D20D35390A5 (Digest) line 49
  [HTTP::Signature]   in sub hmac at /mnt/installed/Digest::HMAC_1.0.2/sources/1CA1F6BF265ABA065F66E4523180621AFFE58981 (Digest::HMAC) line 15
  [HTTP::Signature]   in method sign at /mnt/data/zef-data/tmp/Perl6-HTTP-Signature.git/b154f95ef1e4485a47d92ad8e875f3f74b616378/lib/HTTP/Signature.pm6 (HTTP::Signature) line 95
  [HTTP::Signature]   in method sign-request at /mnt/data/zef-data/tmp/Perl6-HTTP-Signature.git/b154f95ef1e4485a47d92ad8e875f3f74b616378/lib/HTTP/Signature.pm6 (HTTP::Signature) line 64
  [HTTP::Signature]   in block <unit> at t/030-verify.t line 96
  [HTTP::Signature] # You planned 7 tests, but ran 6
  [HTTP::Signature] t/030-verify.t .. 
  [HTTP::Signature] Dubious, test returned 255 (wstat 65280, 0xff00)
  [HTTP::Signature] Failed 1/7 subtests 
  [HTTP::Signature] Test Summary Report
  [HTTP::Signature] -------------------
  [HTTP::Signature] t/030-verify.t (Wstat: 65280 Tests: 6 Failed: 0)
  [HTTP::Signature]   Non-zero exit status: 255
  [HTTP::Signature]   Parse errors: Bad plan.  You planned 7 tests but ran 6.
  [HTTP::Signature] Files=3, Tests=9,  8 wallclock secs ( 0.02 usr  0.01 sys +  8.09 cusr  0.29 csys =  8.41 CPU)
  [HTTP::Signature] Result: FAIL
  ===> Testing [FAIL]: HTTP::Signature:ver<0.1.1>
  [HTTP::Signature] Failed to get passing tests, but continuing with --force-test
  ===> Installing: HTTP::Signature:ver<0.1.1>
  ===> Install [OK] for HTTP::Signature:ver<0.1.1>

  ```
  </details>
* [ ] [HarfBuzz::Font::FreeType](https://modules.raku.org/dist/HarfBuzz::Font::FreeType) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: HarfBuzz::Font::FreeType
  ===> Found: HarfBuzz::Font::FreeType:ver<0.0.6>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: HarfBuzz::Font::FreeType:ver<0.0.6>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643563054.518557.3507.162514744634/HarfBuzz-Font-FreeType-0.0.6.tar.gz
  ===> Extraction [OK]: HarfBuzz::Font::FreeType to /mnt/data/zef-data/tmp/HarfBuzz-Font-FreeType-0.0.6.tar.gz
  ===> Testing: HarfBuzz::Font::FreeType:ver<0.0.6>:auth<cpan:WARRINGD>
  [HarfBuzz::Font::FreeType] t/basic.t .. ok
  [HarfBuzz::Font::FreeType] All tests successful.
  [HarfBuzz::Font::FreeType] Files=1, Tests=10, 32 wallclock secs ( 0.01 usr  0.02 sys + 48.10 cusr  2.90 csys = 51.03 CPU)
  [HarfBuzz::Font::FreeType] Result: PASS
  ===> Testing [OK] for HarfBuzz::Font::FreeType:ver<0.0.6>:auth<cpan:WARRINGD>
  ===> Installing: HarfBuzz::Font::FreeType:ver<0.0.6>:auth<cpan:WARRINGD>
  ===> Install [OK] for HarfBuzz::Font::FreeType:ver<0.0.6>:auth<cpan:WARRINGD>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: HarfBuzz::Font::FreeType
  ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2

  at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11

  at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9

  ===> Found: HarfBuzz::Font::FreeType:ver<0.0.6>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: HarfBuzz::Font::FreeType:ver<0.0.6>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643562966.511507.8581.741253888731/HarfBuzz-Font-FreeType-0.0.6.tar.gz
  ===> Extraction [OK]: HarfBuzz::Font::FreeType to /mnt/data/zef-data/tmp/HarfBuzz-Font-FreeType-0.0.6.tar.gz
  ===> Testing: HarfBuzz::Font::FreeType:ver<0.0.6>:auth<cpan:WARRINGD>
  [HarfBuzz::Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HarfBuzz-Font-FreeType-0.0.6.tar.gz/HarfBuzz-Font-FreeType-0.0.6/t/basic.t
  [HarfBuzz::Font::FreeType] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HarfBuzz-Font-FreeType-0.0.6.tar.gz/HarfBuzz-Font-FreeType-0.0.6/lib/HarfBuzz/Font/FreeType.rakumod (HarfBuzz::Font::FreeType)
  [HarfBuzz::Font::FreeType] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HarfBuzz::Font::FreeType] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HarfBuzz::Font::FreeType] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HarfBuzz::Font::FreeType] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HarfBuzz::Font::FreeType] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HarfBuzz::Font::FreeType] at /mnt/data/zef-data/tmp/HarfBuzz-Font-FreeType-0.0.6.tar.gz/HarfBuzz-Font-FreeType-0.0.6/lib/HarfBuzz/Font/FreeType.rakumod (HarfBuzz::Font::FreeType):9
  [HarfBuzz::Font::FreeType] at /mnt/data/zef-data/tmp/HarfBuzz-Font-FreeType-0.0.6.tar.gz/HarfBuzz-Font-FreeType-0.0.6/t/basic.t:3
  [HarfBuzz::Font::FreeType] t/basic.t .. 
  [HarfBuzz::Font::FreeType] Dubious, test returned 1 (wstat 256, 0x100)
  [HarfBuzz::Font::FreeType] No subtests run 
  [HarfBuzz::Font::FreeType] Test Summary Report
  [HarfBuzz::Font::FreeType] -------------------
  [HarfBuzz::Font::FreeType] t/basic.t (Wstat: 256 Tests: 0 Failed: 0)
  [HarfBuzz::Font::FreeType]   Non-zero exit status: 1
  [HarfBuzz::Font::FreeType]   Parse errors: No plan found in TAP output
  [HarfBuzz::Font::FreeType] Files=1, Tests=0,  6 wallclock secs ( 0.02 usr  0.01 sys +  7.52 cusr  0.33 csys =  7.88 CPU)
  [HarfBuzz::Font::FreeType] Result: FAIL
  ===> Testing [FAIL]: HarfBuzz::Font::FreeType:ver<0.0.6>:auth<cpan:WARRINGD>
  [HarfBuzz::Font::FreeType] Failed to get passing tests, but continuing with --force-test
  ===> Installing: HarfBuzz::Font::FreeType:ver<0.0.6>:auth<cpan:WARRINGD>
  ===> Install [FAIL] for HarfBuzz::Font::FreeType:ver<0.0.6>:auth<cpan:WARRINGD>: ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2

  at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11

  at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9


  ```
  </details>
* [ ] [HarfBuzz::Shaper::Cairo](https://modules.raku.org/dist/HarfBuzz::Shaper::Cairo) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: HarfBuzz::Shaper::Cairo
  ===> Found: HarfBuzz::Shaper::Cairo:ver<0.0.1>:auth<github:pdf-raku> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: HarfBuzz::Shaper::Cairo:ver<0.0.1>:auth<github:pdf-raku> to /mnt/data/zef-data/tmp/1643565112.641261.844.6039529723015/HarfBuzz-Shaper-Cairo-0.0.1.tar.gz
  ===> Extraction [OK]: HarfBuzz::Shaper::Cairo to /mnt/data/zef-data/tmp/HarfBuzz-Shaper-Cairo-0.0.1.tar.gz
  ===> Testing: HarfBuzz::Shaper::Cairo:ver<0.0.1>:auth<github:pdf-raku>
  [HarfBuzz::Shaper::Cairo] t/basic.t ......... ok
  [HarfBuzz::Shaper::Cairo] t/freetype-ttf.t .. ok
  [HarfBuzz::Shaper::Cairo] All tests successful.
  [HarfBuzz::Shaper::Cairo] Files=2, Tests=49, 29 wallclock secs ( 0.02 usr  0.00 sys + 43.02 cusr  2.57 csys = 45.61 CPU)
  [HarfBuzz::Shaper::Cairo] Result: PASS
  ===> Testing [OK] for HarfBuzz::Shaper::Cairo:ver<0.0.1>:auth<github:pdf-raku>
  ===> Installing: HarfBuzz::Shaper::Cairo:ver<0.0.1>:auth<github:pdf-raku>
  ===> Install [OK] for HarfBuzz::Shaper::Cairo:ver<0.0.1>:auth<github:pdf-raku>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: HarfBuzz::Shaper::Cairo
  ===> Found: HarfBuzz::Shaper::Cairo:ver<0.0.1>:auth<github:pdf-raku> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: HarfBuzz::Shaper::Cairo:ver<0.0.1>:auth<github:pdf-raku> to /mnt/data/zef-data/tmp/1643565073.639762.962.0294112519723/HarfBuzz-Shaper-Cairo-0.0.1.tar.gz
  ===> Extraction [OK]: HarfBuzz::Shaper::Cairo to /mnt/data/zef-data/tmp/HarfBuzz-Shaper-Cairo-0.0.1.tar.gz
  ===> Testing: HarfBuzz::Shaper::Cairo:ver<0.0.1>:auth<github:pdf-raku>
  [HarfBuzz::Shaper::Cairo] Native call expected argument 1 to reference a native integer, but got NativeRef
  [HarfBuzz::Shaper::Cairo]   in submethod TWEAK at /mnt/installed/HarfBuzz_0.0.7/sources/562D5A6192EDAD484C4FDD46B4C067D4F9C5BE7A (HarfBuzz::Font) line 39
  [HarfBuzz::Shaper::Cairo]   in method COERCE at /mnt/installed/HarfBuzz_0.0.7/sources/562D5A6192EDAD484C4FDD46B4C067D4F9C5BE7A (HarfBuzz::Font) line 58
  [HarfBuzz::Shaper::Cairo]   in submethod TWEAK at /mnt/installed/HarfBuzz_0.0.7/sources/10F24BFEE4196EAD45D3BF57FB976208EFAE8150 (HarfBuzz::Shaper) line 20
  [HarfBuzz::Shaper::Cairo]   in block <unit> at t/basic.t line 18
  [HarfBuzz::Shaper::Cairo] t/basic.t ......... 
  [HarfBuzz::Shaper::Cairo] Dubious, test returned 255 (wstat 65280, 0xff00)
  [HarfBuzz::Shaper::Cairo] Failed 42/42 subtests 
  [HarfBuzz::Shaper::Cairo] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/HarfBuzz-Shaper-Cairo-0.0.1.tar.gz/HarfBuzz-Shaper-Cairo-0.0.1/t/freetype-ttf.t
  [HarfBuzz::Shaper::Cairo] ===SORRY!=== Error while compiling /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType)
  [HarfBuzz::Shaper::Cairo] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [HarfBuzz::Shaper::Cairo] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [HarfBuzz::Shaper::Cairo] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [HarfBuzz::Shaper::Cairo] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [HarfBuzz::Shaper::Cairo] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [HarfBuzz::Shaper::Cairo] at /mnt/installed/HarfBuzz::Font::FreeType_0.0.6/sources/B2BBBDA617DE2A97FE7D99DE4A3866A0D9846E34 (HarfBuzz::Font::FreeType):9
  [HarfBuzz::Shaper::Cairo] at /mnt/data/zef-data/tmp/HarfBuzz-Shaper-Cairo-0.0.1.tar.gz/HarfBuzz-Shaper-Cairo-0.0.1/t/freetype-ttf.t:2
  [HarfBuzz::Shaper::Cairo] t/freetype-ttf.t .. 
  [HarfBuzz::Shaper::Cairo] Dubious, test returned 1 (wstat 256, 0x100)
  [HarfBuzz::Shaper::Cairo] No subtests run 
  [HarfBuzz::Shaper::Cairo] Test Summary Report
  [HarfBuzz::Shaper::Cairo] -------------------
  [HarfBuzz::Shaper::Cairo] t/basic.t       (Wstat: 65280 Tests: 0 Failed: 0)
  [HarfBuzz::Shaper::Cairo]   Non-zero exit status: 255
  [HarfBuzz::Shaper::Cairo]   Parse errors: Bad plan.  You planned 42 tests but ran 0.
  [HarfBuzz::Shaper::Cairo] t/freetype-ttf.t (Wstat: 256 Tests: 0 Failed: 0)
  [HarfBuzz::Shaper::Cairo]   Non-zero exit status: 1
  [HarfBuzz::Shaper::Cairo]   Parse errors: No plan found in TAP output
  [HarfBuzz::Shaper::Cairo] Files=2, Tests=0,  4 wallclock secs ( 0.02 usr  0.00 sys +  5.81 cusr  0.34 csys =  6.17 CPU)
  [HarfBuzz::Shaper::Cairo] Result: FAIL
  ===> Testing [FAIL]: HarfBuzz::Shaper::Cairo:ver<0.0.1>:auth<github:pdf-raku>
  [HarfBuzz::Shaper::Cairo] Failed to get passing tests, but continuing with --force-test
  ===> Installing: HarfBuzz::Shaper::Cairo:ver<0.0.1>:auth<github:pdf-raku>
  ===> Install [OK] for HarfBuzz::Shaper::Cairo:ver<0.0.1>:auth<github:pdf-raku>

  ```
  </details>
* [ ] [IConv](https://modules.raku.org/dist/IConv) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: IConv
  ===> Found: IConv:ver<0.0.2>:auth<github:araraloren> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: IConv:ver<0.0.2>:auth<github:araraloren> to /mnt/data/zef-data/tmp/1643558136.57645.5084.849227362027/IConv-0.0.2.tar.gz
  ===> Extraction [OK]: IConv to /mnt/data/zef-data/tmp/IConv-0.0.2.tar.gz
  ===> Testing: IConv:ver<0.0.2>:auth<github:araraloren>
  [IConv] t/01-load.t ........ ok
  [IConv] t/02-conversion.t .. ok
  [IConv] t/03-iconv.t ....... ok
  [IConv] All tests successful.
  [IConv] Files=3, Tests=5,  5 wallclock secs ( 0.02 usr  0.00 sys +  4.60 cusr  0.33 csys =  4.95 CPU)
  [IConv] Result: PASS
  ===> Testing [OK] for IConv:ver<0.0.2>:auth<github:araraloren>
  ===> Installing: IConv:ver<0.0.2>:auth<github:araraloren>
  ===> Install [OK] for IConv:ver<0.0.2>:auth<github:araraloren>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: IConv
  ===> Found: IConv:ver<0.0.2>:auth<github:araraloren> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: IConv:ver<0.0.2>:auth<github:araraloren> to /mnt/data/zef-data/tmp/1643558055.51698.543.7779051347935/IConv-0.0.2.tar.gz
  ===> Extraction [OK]: IConv to /mnt/data/zef-data/tmp/IConv-0.0.2.tar.gz
  ===> Testing: IConv:ver<0.0.2>:auth<github:araraloren>
  [IConv] t/01-load.t ........ ok
  [IConv] Native call expected argument 2 to reference a native integer, but got NativeRef
  [IConv]   in method CALL-ME at /mnt/data/zef-data/tmp/IConv-0.0.2.tar.gz/IConv-0.0.1/lib/IConv.pm6 (IConv) line 72
  [IConv]   in block <unit> at t/02-conversion.t line 12
  [IConv] t/02-conversion.t .. 
  [IConv] Dubious, test returned 255 (wstat 65280, 0xff00)
  [IConv] Failed 3/3 subtests 
  [IConv] Native call expected argument 2 to reference a native integer, but got NativeRef
  [IConv]   in method CALL-ME at /mnt/data/zef-data/tmp/IConv-0.0.2.tar.gz/IConv-0.0.1/lib/IConv.pm6 (IConv) line 72
  [IConv]   in sub iconv at /mnt/data/zef-data/tmp/IConv-0.0.2.tar.gz/IConv-0.0.1/lib/IConv.pm6 (IConv) line 213
  [IConv]   in block <unit> at t/03-iconv.t line 8
  [IConv] t/03-iconv.t ....... 
  [IConv] Dubious, test returned 255 (wstat 65280, 0xff00)
  [IConv] Failed 1/1 subtests 
  [IConv] Test Summary Report
  [IConv] -------------------
  [IConv] t/02-conversion.t (Wstat: 65280 Tests: 0 Failed: 0)
  [IConv]   Non-zero exit status: 255
  [IConv]   Parse errors: Bad plan.  You planned 3 tests but ran 0.
  [IConv] t/03-iconv.t     (Wstat: 65280 Tests: 0 Failed: 0)
  [IConv]   Non-zero exit status: 255
  [IConv]   Parse errors: Bad plan.  You planned 1 tests but ran 0.
  [IConv] Files=3, Tests=1,  4 wallclock secs ( 0.02 usr  0.01 sys +  4.20 cusr  0.21 csys =  4.44 CPU)
  [IConv] Result: FAIL
  ===> Testing [FAIL]: IConv:ver<0.0.2>:auth<github:araraloren>
  [IConv] Failed to get passing tests, but continuing with --force-test
  ===> Installing: IConv:ver<0.0.2>:auth<github:araraloren>
  ===> Install [OK] for IConv:ver<0.0.2>:auth<github:araraloren>

  ```
  </details>
* [ ] [Image::RGBA](https://modules.raku.org/dist/Image::RGBA) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Image::RGBA
  ===> Found: Image::RGBA:ver<0.2.1>:auth<github:cygx> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Image::RGBA:ver<0.2.1>:auth<github:cygx> to /mnt/data/zef-data/tmp/1643558181.61749.2783.321477888889/p6-image-rgba.git
  ===> Extraction [OK]: Image::RGBA to /mnt/data/zef-data/tmp/p6-image-rgba.git
  ===> Testing: Image::RGBA:ver<0.2.1>:auth<github:cygx>
  [Image::RGBA] t/01-sanity.t .. ok
  [Image::RGBA] All tests successful.
  [Image::RGBA] Files=1, Tests=2,  4 wallclock secs ( 0.02 usr  0.01 sys +  4.31 cusr  0.29 csys =  4.63 CPU)
  [Image::RGBA] Result: PASS
  ===> Testing [OK] for Image::RGBA:ver<0.2.1>:auth<github:cygx>
  ===> Installing: Image::RGBA:ver<0.2.1>:auth<github:cygx>
  ===> Install [OK] for Image::RGBA:ver<0.2.1>:auth<github:cygx>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Image::RGBA
  ===SORRY!=== Error while compiling /mnt/installed/Image::RGBA_0.2.1/sources/E9DD3D92F3553E02E242055BB384632D56492C8A (Image::RGBA)
  Invalid Image::RGBA.BUILDALL plan: 24
  at /mnt/installed/Image::RGBA_0.2.1/sources/E9DD3D92F3553E02E242055BB384632D56492C8A (Image::RGBA):31

  ===> Found: Image::RGBA:ver<0.2.1>:auth<github:cygx> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Image::RGBA:ver<0.2.1>:auth<github:cygx> to /mnt/data/zef-data/tmp/1643558104.55455.6678.534227713048/p6-image-rgba.git
  ===> Extraction [OK]: Image::RGBA to /mnt/data/zef-data/tmp/p6-image-rgba.git
  ===> Testing: Image::RGBA:ver<0.2.1>:auth<github:cygx>
  [Image::RGBA] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/p6-image-rgba.git/a9f689fa689bec9cf902cf35e6a8375c07f8d529/t/01-sanity.t
  [Image::RGBA] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/p6-image-rgba.git/a9f689fa689bec9cf902cf35e6a8375c07f8d529/lib/Image/RGBA/Fun.pm6 (Image::RGBA::Fun)
  [Image::RGBA] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/p6-image-rgba.git/a9f689fa689bec9cf902cf35e6a8375c07f8d529/lib/Image/RGBA.pm6 (Image::RGBA)
  [Image::RGBA] Invalid Image::RGBA.BUILDALL plan: 24
  [Image::RGBA] at /mnt/data/zef-data/tmp/p6-image-rgba.git/a9f689fa689bec9cf902cf35e6a8375c07f8d529/lib/Image/RGBA.pm6 (Image::RGBA):31
  [Image::RGBA] at /mnt/data/zef-data/tmp/p6-image-rgba.git/a9f689fa689bec9cf902cf35e6a8375c07f8d529/lib/Image/RGBA/Fun.pm6 (Image::RGBA::Fun):4
  [Image::RGBA] at /mnt/data/zef-data/tmp/p6-image-rgba.git/a9f689fa689bec9cf902cf35e6a8375c07f8d529/t/01-sanity.t:2
  [Image::RGBA] t/01-sanity.t .. 
  [Image::RGBA] Dubious, test returned 1 (wstat 256, 0x100)
  [Image::RGBA] No subtests run 
  [Image::RGBA] Test Summary Report
  [Image::RGBA] -------------------
  [Image::RGBA] t/01-sanity.t (Wstat: 256 Tests: 0 Failed: 0)
  [Image::RGBA]   Non-zero exit status: 1
  [Image::RGBA]   Parse errors: No plan found in TAP output
  [Image::RGBA] Files=1, Tests=0,  2 wallclock secs ( 0.02 usr  0.00 sys +  1.54 cusr  0.18 csys =  1.74 CPU)
  [Image::RGBA] Result: FAIL
  ===> Testing [FAIL]: Image::RGBA:ver<0.2.1>:auth<github:cygx>
  [Image::RGBA] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Image::RGBA:ver<0.2.1>:auth<github:cygx>
  ===> Install [FAIL] for Image::RGBA:ver<0.2.1>:auth<github:cygx>: ===SORRY!=== Error while compiling /mnt/installed/Image::RGBA_0.2.1/sources/E9DD3D92F3553E02E242055BB384632D56492C8A (Image::RGBA)
  Invalid Image::RGBA.BUILDALL plan: 24
  at /mnt/installed/Image::RGBA_0.2.1/sources/E9DD3D92F3553E02E242055BB384632D56492C8A (Image::RGBA):31


  ```
  </details>
* [ ] [Intl::Format::Number](https://modules.raku.org/dist/Intl::Format::Number) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Intl::Format::Number
  ===> Found: Intl::Format::Number:ver<0.1.1>:auth<github:alabamenhu> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Intl::Format::Number:ver<0.1.1>:auth<github:alabamenhu> to /mnt/data/zef-data/tmp/1643562434.466367.8992.762571668169/IntlFormatNumber.git
  ===> Extraction [OK]: Intl::Format::Number to /mnt/data/zef-data/tmp/IntlFormatNumber.git
  ===> Testing: Intl::Format::Number:ver<0.1.1>:auth<github:alabamenhu>
  [Intl::Format::Number] t/00-sanity.t .......... ok
  [Intl::Format::Number] t/01-decimal.rakutest .. ok
  [Intl::Format::Number] All tests successful.
  [Intl::Format::Number] Files=2, Tests=30, 180 wallclock secs ( 0.03 usr  0.00 sys + 189.19 cusr 13.14 csys = 202.36 CPU)
  [Intl::Format::Number] Result: PASS
  ===> Testing [OK] for Intl::Format::Number:ver<0.1.1>:auth<github:alabamenhu>
  ===> Installing: Intl::Format::Number:ver<0.1.1>:auth<github:alabamenhu>
  ===> Install [OK] for Intl::Format::Number:ver<0.1.1>:auth<github:alabamenhu>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Intl::Format::Number
  ===> Found: Intl::Format::Number:ver<0.1.1>:auth<github:alabamenhu> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Intl::Format::Number:ver<0.1.1>:auth<github:alabamenhu> to /mnt/data/zef-data/tmp/1643562334.458769.8413.537569616381/IntlFormatNumber.git
  ===> Extraction [OK]: Intl::Format::Number to /mnt/data/zef-data/tmp/IntlFormatNumber.git
  ===> Testing: Intl::Format::Number:ver<0.1.1>:auth<github:alabamenhu>
  [Intl::Format::Number] t/00-sanity.t .......... ok
  [Intl::Format::Number] This container does not reference a native integer
  [Intl::Format::Number]   in submethod bind-init at /mnt/installed/Intl::CLDR_0.6.0/sources/3301B2F55BC9C4CCFA3CD85A573FC51EABE6B919 (Intl::CLDR::Types::DecimalFormatSystem) line 32
  [Intl::Format::Number]   in method new at /mnt/installed/Intl::CLDR_0.6.0/sources/3301B2F55BC9C4CCFA3CD85A573FC51EABE6B919 (Intl::CLDR::Types::DecimalFormatSystem) line 25
  [Intl::Format::Number]   in submethod bind-init at /mnt/installed/Intl::CLDR_0.6.0/sources/00CBEF633F187DD283BBF0D4BCEB60FE3D85C72C (Intl::CLDR::Types::DecimalFormats) line 30
  [Intl::Format::Number]   in method new at /mnt/installed/Intl::CLDR_0.6.0/sources/00CBEF633F187DD283BBF0D4BCEB60FE3D85C72C (Intl::CLDR::Types::DecimalFormats) line 22
  [Intl::Format::Number]   in submethod bind-init at /mnt/installed/Intl::CLDR_0.6.0/sources/B768D65C72911FBB562C5500D4B5EF74B91267E0 (Intl::CLDR::Types::Numbers) line 37
  [Intl::Format::Number]   in method new at /mnt/installed/Intl::CLDR_0.6.0/sources/B768D65C72911FBB562C5500D4B5EF74B91267E0 (Intl::CLDR::Types::Numbers) line 31
  [Intl::Format::Number]   in method <anon> at /mnt/installed/Intl::CLDR_0.6.0/sources/4321F2242E5A78B8FC535F0194675F490F8DA8E4 (Intl::CLDR::Core) line 102
  [Intl::Format::Number]   in sub get-number-formatter at /mnt/data/zef-data/tmp/IntlFormatNumber.git/2c38668e7a106556db64b816be4eaf6c7810409f/lib/Intl/Format/Number.pm6 (Intl::Format::Number) line 22
  [Intl::Format::Number]   in sub format-number at /mnt/data/zef-data/tmp/IntlFormatNumber.git/2c38668e7a106556db64b816be4eaf6c7810409f/lib/Intl/Format/Number.pm6 (Intl::Format::Number) line 207
  [Intl::Format::Number]   in block <unit> at t/01-decimal.rakutest line 10
  [Intl::Format::Number] t/01-decimal.rakutest .. 
  [Intl::Format::Number] Dubious, test returned 1 (wstat 256, 0x100)
  [Intl::Format::Number] No subtests run 
  [Intl::Format::Number] Test Summary Report
  [Intl::Format::Number] -------------------
  [Intl::Format::Number] t/01-decimal.rakutest (Wstat: 256 Tests: 0 Failed: 0)
  [Intl::Format::Number]   Non-zero exit status: 1
  [Intl::Format::Number]   Parse errors: No plan found in TAP output
  [Intl::Format::Number] Files=2, Tests=1, 10 wallclock secs ( 0.01 usr  0.01 sys + 10.81 cusr  0.42 csys = 11.25 CPU)
  [Intl::Format::Number] Result: FAIL
  ===> Testing [FAIL]: Intl::Format::Number:ver<0.1.1>:auth<github:alabamenhu>
  [Intl::Format::Number] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Intl::Format::Number:ver<0.1.1>:auth<github:alabamenhu>
  ===> Install [OK] for Intl::Format::Number:ver<0.1.1>:auth<github:alabamenhu>

  ```
  </details>
* [ ] [LEB128](https://modules.raku.org/dist/LEB128) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: LEB128
  ===> Found: LEB128:ver<0.1>:auth<jnthn> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: LEB128:ver<0.1>:auth<jnthn> to /mnt/data/zef-data/tmp/1643558219.65624.2137.9250462610066/LEB128-0.1.tar.gz
  ===> Extraction [OK]: LEB128 to /mnt/data/zef-data/tmp/LEB128-0.1.tar.gz
  ===> Testing: LEB128:ver<0.1>:auth<jnthn>
  [LEB128] t/decoding.t ... ok
  [LEB128] t/encoding.t ... ok
  [LEB128] t/roundtrip.t .. ok
  [LEB128] All tests successful.
  [LEB128] Files=3, Tests=25,  3 wallclock secs ( 0.04 usr  0.00 sys +  3.74 cusr  0.25 csys =  4.03 CPU)
  [LEB128] Result: PASS
  ===> Testing [OK] for LEB128:ver<0.1>:auth<jnthn>
  ===> Installing: LEB128:ver<0.1>:auth<jnthn>
  ===> Install [OK] for LEB128:ver<0.1>:auth<jnthn>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: LEB128
  ===> Found: LEB128:ver<0.1>:auth<jnthn> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: LEB128:ver<0.1>:auth<jnthn> to /mnt/data/zef-data/tmp/1643558146.59327.6545.035042795971/LEB128-0.1.tar.gz
  ===> Extraction [OK]: LEB128 to /mnt/data/zef-data/tmp/LEB128-0.1.tar.gz
  ===> Testing: LEB128:ver<0.1>:auth<jnthn>
  [LEB128] This container does not reference a native integer
  [LEB128]   in sub decode-leb128-unsigned at /mnt/data/zef-data/tmp/LEB128-0.1.tar.gz/LEB128/lib/LEB128.pm6 (LEB128) line 62
  [LEB128]   in sub decode-leb128-unsigned at /mnt/data/zef-data/tmp/LEB128-0.1.tar.gz/LEB128/lib/LEB128.pm6 (LEB128) line 76
  [LEB128]   in block <unit> at t/decoding.t line 5
  [LEB128] t/decoding.t ... 
  [LEB128] Dubious, test returned 1 (wstat 256, 0x100)
  [LEB128] No subtests run 
  [LEB128] This container does not reference a native unsigned integer
  [LEB128]   in sub encode-leb128-unsigned at /mnt/data/zef-data/tmp/LEB128-0.1.tar.gz/LEB128/lib/LEB128.pm6 (LEB128) line 32
  [LEB128]   in sub encode-leb128-unsigned at /mnt/data/zef-data/tmp/LEB128-0.1.tar.gz/LEB128/lib/LEB128.pm6 (LEB128) line 40
  [LEB128]   in block <unit> at t/encoding.t line 5
  [LEB128] t/encoding.t ... 
  [LEB128] Dubious, test returned 1 (wstat 256, 0x100)
  [LEB128] No subtests run 
  [LEB128] This container does not reference a native unsigned integer
  [LEB128]   in sub encode-leb128-unsigned at /mnt/data/zef-data/tmp/LEB128-0.1.tar.gz/LEB128/lib/LEB128.pm6 (LEB128) line 32
  [LEB128]   in sub encode-leb128-unsigned at /mnt/data/zef-data/tmp/LEB128-0.1.tar.gz/LEB128/lib/LEB128.pm6 (LEB128) line 40
  [LEB128]   in block  at t/roundtrip.t line 6
  [LEB128]   in block <unit> at t/roundtrip.t line 4
  [LEB128] t/roundtrip.t .. 
  [LEB128] Dubious, test returned 1 (wstat 256, 0x100)
  [LEB128] No subtests run 
  [LEB128] Test Summary Report
  [LEB128] -------------------
  [LEB128] t/decoding.t (Wstat: 256 Tests: 0 Failed: 0)
  [LEB128]   Non-zero exit status: 1
  [LEB128]   Parse errors: No plan found in TAP output
  [LEB128] t/encoding.t (Wstat: 256 Tests: 0 Failed: 0)
  [LEB128]   Non-zero exit status: 1
  [LEB128]   Parse errors: No plan found in TAP output
  [LEB128] t/roundtrip.t (Wstat: 256 Tests: 0 Failed: 0)
  [LEB128]   Non-zero exit status: 1
  [LEB128]   Parse errors: No plan found in TAP output
  [LEB128] Files=3, Tests=0,  3 wallclock secs ( 0.02 usr  0.01 sys +  3.35 cusr  0.21 csys =  3.59 CPU)
  [LEB128] Result: FAIL
  ===> Testing [FAIL]: LEB128:ver<0.1>:auth<jnthn>
  [LEB128] Failed to get passing tests, but continuing with --force-test
  ===> Installing: LEB128:ver<0.1>:auth<jnthn>
  ===> Install [OK] for LEB128:ver<0.1>:auth<jnthn>

  ```
  </details>
* [ ] [LMDB](https://modules.raku.org/dist/LMDB) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: LMDB
  ===> Found: LMDB:ver<0.0.4>:auth<github:salortiz> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: LMDB:ver<0.0.4>:auth<github:salortiz> to /mnt/data/zef-data/tmp/1643560301.266400.7401.264841527002/p6-LMDB.git
  ===> Extraction [OK]: LMDB to /mnt/data/zef-data/tmp/p6-LMDB.git
  ===> Testing: LMDB:ver<0.0.4>:auth<github:salortiz>
  [LMDB] # To be continued...
  [LMDB] t/01-basic.t .... ok
  [LMDB] t/02-quick.t .... ok
  [LMDB] t/03-custom.t ... ok
  [LMDB] t/99.my-meta.t .. ok
  [LMDB] All tests successful.
  [LMDB] Files=4, Tests=112, 12 wallclock secs ( 0.05 usr  0.00 sys + 13.71 cusr  0.65 csys = 14.41 CPU)
  [LMDB] Result: PASS
  ===> Testing [OK] for LMDB:ver<0.0.4>:auth<github:salortiz>
  ===> Installing: LMDB:ver<0.0.4>:auth<github:salortiz>
  ===> Install [OK] for LMDB:ver<0.0.4>:auth<github:salortiz>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: LMDB
  ===> Found: LMDB:ver<0.0.4>:auth<github:salortiz> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: LMDB:ver<0.0.4>:auth<github:salortiz> to /mnt/data/zef-data/tmp/1643560204.258303.4624.009733561659/p6-LMDB.git
  ===> Extraction [OK]: LMDB to /mnt/data/zef-data/tmp/p6-LMDB.git
  ===> Testing: LMDB:ver<0.0.4>:auth<github:salortiz>
  [LMDB] This representation (P6int) cannot unbox to a native string (for type NativeCall::Types::size_t)
  [LMDB]   in method info at /mnt/data/zef-data/tmp/p6-LMDB.git/fd8da0c20cc5295ddd8dad2678d2e0b4953d30fd/lib/LMDB.pm6 (LMDB) line 287
  [LMDB]   in block <unit> at t/01-basic.t line 41
  [LMDB] # You planned 78 tests, but ran 11
  [LMDB] t/01-basic.t .... 
  [LMDB] Dubious, test returned 255 (wstat 65280, 0xff00)
  [LMDB] Failed 67/78 subtests 
  [LMDB] t/02-quick.t .... ok
  [LMDB] This representation (P6int) cannot unbox to a native string (for type uint32)
  [LMDB]   in method stat at /mnt/data/zef-data/tmp/p6-LMDB.git/fd8da0c20cc5295ddd8dad2678d2e0b4953d30fd/lib/LMDB.pm6 (LMDB) line 486
  [LMDB]   in method stat at /mnt/data/zef-data/tmp/p6-LMDB.git/fd8da0c20cc5295ddd8dad2678d2e0b4953d30fd/lib/LMDB.pm6 (LMDB) line 631
  [LMDB]   in block <unit> at t/03-custom.t line 14
  [LMDB] t/03-custom.t ... 
  [LMDB] Dubious, test returned 255 (wstat 65280, 0xff00)
  [LMDB] Failed 19/19 subtests 
  [LMDB] t/99.my-meta.t .. ok
  [LMDB] Test Summary Report
  [LMDB] -------------------
  [LMDB] t/01-basic.t  (Wstat: 65280 Tests: 11 Failed: 0)
  [LMDB]   Non-zero exit status: 255
  [LMDB]   Parse errors: Bad plan.  You planned 78 tests but ran 11.
  [LMDB] t/03-custom.t (Wstat: 65280 Tests: 0 Failed: 0)
  [LMDB]   Non-zero exit status: 255
  [LMDB]   Parse errors: Bad plan.  You planned 19 tests but ran 0.
  [LMDB] Files=4, Tests=26, 10 wallclock secs ( 0.04 usr  0.00 sys + 10.01 cusr  0.35 csys = 10.40 CPU)
  [LMDB] Result: FAIL
  ===> Testing [FAIL]: LMDB:ver<0.0.4>:auth<github:salortiz>
  [LMDB] Failed to get passing tests, but continuing with --force-test
  ===> Installing: LMDB:ver<0.0.4>:auth<github:salortiz>
  ===> Install [OK] for LMDB:ver<0.0.4>:auth<github:salortiz>

  ```
  </details>
* [ ] [Math::Libgsl::DigitalFiltering](https://modules.raku.org/dist/Math::Libgsl::DigitalFiltering) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Math::Libgsl::DigitalFiltering
  ===> Found: Math::Libgsl::DigitalFiltering:ver<0.0.1>:auth<cpan:FRITH> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Math::Libgsl::DigitalFiltering:ver<0.0.1>:auth<cpan:FRITH> to /mnt/data/zef-data/tmp/1643565505.658170.5964.015516728864/Math-Libgsl-DigitalFiltering-0.0.1.tar.gz
  ===> Extraction [OK]: Math::Libgsl::DigitalFiltering to /mnt/data/zef-data/tmp/Math-Libgsl-DigitalFiltering-0.0.1.tar.gz
  ===> Testing: Math::Libgsl::DigitalFiltering:ver<0.0.1>:auth<cpan:FRITH>
  [Math::Libgsl::DigitalFiltering] t/00-use.rakutest ...... ok
  [Math::Libgsl::DigitalFiltering] t/01-raw.rakutest ...... ok
  [Math::Libgsl::DigitalFiltering] t/02-gauss.rakutest .... ok
  [Math::Libgsl::DigitalFiltering] t/03-median.rakutest ... ok
  [Math::Libgsl::DigitalFiltering] t/04-rmedian.rakutest .. ok
  [Math::Libgsl::DigitalFiltering] t/05-impulse.rakutest .. ok
  [Math::Libgsl::DigitalFiltering] t/99-meta.rakutest ..... ok
  [Math::Libgsl::DigitalFiltering] All tests successful.
  [Math::Libgsl::DigitalFiltering] Files=7, Tests=25, 53 wallclock secs ( 0.02 usr  0.01 sys + 71.41 cusr  4.67 csys = 76.11 CPU)
  [Math::Libgsl::DigitalFiltering] Result: PASS
  ===> Testing [OK] for Math::Libgsl::DigitalFiltering:ver<0.0.1>:auth<cpan:FRITH>
  ===> Installing: Math::Libgsl::DigitalFiltering:ver<0.0.1>:auth<cpan:FRITH>
  ===> Install [OK] for Math::Libgsl::DigitalFiltering:ver<0.0.1>:auth<cpan:FRITH>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Math::Libgsl::DigitalFiltering
  ===> Found: Math::Libgsl::DigitalFiltering:ver<0.0.1>:auth<cpan:FRITH> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Math::Libgsl::DigitalFiltering:ver<0.0.1>:auth<cpan:FRITH> to /mnt/data/zef-data/tmp/1643565461.656259.6029.235998716284/Math-Libgsl-DigitalFiltering-0.0.1.tar.gz
  ===> Extraction [OK]: Math::Libgsl::DigitalFiltering to /mnt/data/zef-data/tmp/Math-Libgsl-DigitalFiltering-0.0.1.tar.gz
  ===> Testing: Math::Libgsl::DigitalFiltering:ver<0.0.1>:auth<cpan:FRITH>
  [Math::Libgsl::DigitalFiltering] t/00-use.rakutest ...... ok
  [Math::Libgsl::DigitalFiltering] Native call expected argument 7 to reference a native integer, but got NativeRef
  [Math::Libgsl::DigitalFiltering]   in block <unit> at t/01-raw.rakutest line 119
  [Math::Libgsl::DigitalFiltering] t/01-raw.rakutest ...... 
  [Math::Libgsl::DigitalFiltering] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::DigitalFiltering] All 3 subtests passed 
  [Math::Libgsl::DigitalFiltering] t/02-gauss.rakutest .... ok
  [Math::Libgsl::DigitalFiltering] t/03-median.rakutest ... ok
  [Math::Libgsl::DigitalFiltering] t/04-rmedian.rakutest .. ok
  [Math::Libgsl::DigitalFiltering] Native call expected argument 7 to reference a native integer, but got NativeRef
  [Math::Libgsl::DigitalFiltering]   in method filter at /mnt/data/zef-data/tmp/Math-Libgsl-DigitalFiltering-0.0.1.tar.gz/Math-Libgsl-DigitalFiltering-0.0.1/lib/Math/Libgsl/DigitalFiltering.rakumod (Math::Libgsl::DigitalFiltering) line 106
  [Math::Libgsl::DigitalFiltering]   in block <unit> at t/05-impulse.rakutest line 42
  [Math::Libgsl::DigitalFiltering] t/05-impulse.rakutest .. 
  [Math::Libgsl::DigitalFiltering] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::DigitalFiltering] All 2 subtests passed 
  [Math::Libgsl::DigitalFiltering] t/99-meta.rakutest ..... ok
  [Math::Libgsl::DigitalFiltering] Test Summary Report
  [Math::Libgsl::DigitalFiltering] -------------------
  [Math::Libgsl::DigitalFiltering] t/01-raw.rakutest    (Wstat: 256 Tests: 3 Failed: 0)
  [Math::Libgsl::DigitalFiltering]   Non-zero exit status: 1
  [Math::Libgsl::DigitalFiltering]   Parse errors: No plan found in TAP output
  [Math::Libgsl::DigitalFiltering] t/05-impulse.rakutest (Wstat: 256 Tests: 2 Failed: 0)
  [Math::Libgsl::DigitalFiltering]   Non-zero exit status: 1
  [Math::Libgsl::DigitalFiltering]   Parse errors: No plan found in TAP output
  [Math::Libgsl::DigitalFiltering] Files=7, Tests=21,  8 wallclock secs ( 0.03 usr  0.00 sys + 11.00 cusr  1.08 csys = 12.11 CPU)
  [Math::Libgsl::DigitalFiltering] Result: FAIL
  ===> Testing [FAIL]: Math::Libgsl::DigitalFiltering:ver<0.0.1>:auth<cpan:FRITH>
  [Math::Libgsl::DigitalFiltering] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Math::Libgsl::DigitalFiltering:ver<0.0.1>:auth<cpan:FRITH>
  ===> Install [OK] for Math::Libgsl::DigitalFiltering:ver<0.0.1>:auth<cpan:FRITH>

  ```
  </details>
* [ ] [Math::Libgsl::Histogram](https://modules.raku.org/dist/Math::Libgsl::Histogram) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Math::Libgsl::Histogram
  ===> Found: Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH> to /mnt/data/zef-data/tmp/1643560891.322989.4275.381344364872/Math-Libgsl-Histogram-0.0.1.tar.gz
  ===> Extraction [OK]: Math::Libgsl::Histogram to /mnt/data/zef-data/tmp/Math-Libgsl-Histogram-0.0.1.tar.gz
  ===> Building: Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH>
  [Math::Libgsl::Histogram] Command: /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/bin/perl6 -MMONKEY-SEE-NO-EVAL -e exit((require ::(q|Distribution::Builder::MakeFromJSON|)).new(:meta(EVAL($*IN.slurp(:close)))).build(q|/mnt/data/zef-data/tmp/Math-Libgsl-Histogram-0.0.1.tar.gz/Math-Libgsl-Histogram-0.0.1|)??0!!1)
  [Math::Libgsl::Histogram] make: Nothing to be done for 'all'.
  ===> Building [OK] for Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH>
  ===> Testing: Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH>
  [Math::Libgsl::Histogram] t/00-use.rakutest ....... ok
  [Math::Libgsl::Histogram] t/01-raw-1d.rakutest .... ok
  [Math::Libgsl::Histogram] t/02-raw-2d.rakutest .... ok
  [Math::Libgsl::Histogram] t/03-oo-1d.rakutest ..... ok
  [Math::Libgsl::Histogram] t/04-oo-1dPDF.rakutest .. ok
  [Math::Libgsl::Histogram] t/05-oo-2d.rakutest ..... ok
  [Math::Libgsl::Histogram] t/06-oo-2dPDF.rakutest .. ok
  [Math::Libgsl::Histogram] t/99-meta.rakutest ...... ok
  [Math::Libgsl::Histogram] All tests successful.
  [Math::Libgsl::Histogram] Files=8, Tests=35, 38 wallclock secs ( 0.06 usr  0.02 sys + 39.88 cusr  3.89 csys = 43.85 CPU)
  [Math::Libgsl::Histogram] Result: PASS
  ===> Testing [OK] for Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH>
  ===> Installing: Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH>
  ===> Install [OK] for Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Math::Libgsl::Histogram
  ===> Found: Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH> to /mnt/data/zef-data/tmp/1643560775.310687.4210.4739206922895/Math-Libgsl-Histogram-0.0.1.tar.gz
  ===> Extraction [OK]: Math::Libgsl::Histogram to /mnt/data/zef-data/tmp/Math-Libgsl-Histogram-0.0.1.tar.gz
  ===> Building: Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH>
  [Math::Libgsl::Histogram] Command: /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/bin/perl6 -MMONKEY-SEE-NO-EVAL -e exit((require ::(q|Distribution::Builder::MakeFromJSON|)).new(:meta(EVAL($*IN.slurp(:close)))).build(q|/mnt/data/zef-data/tmp/Math-Libgsl-Histogram-0.0.1.tar.gz/Math-Libgsl-Histogram-0.0.1|)??0!!1)
  [Math::Libgsl::Histogram] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3 -DNDEBUG  -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -I/usr/include/gsl  -o src/histogram.o src/histogram.c
  [Math::Libgsl::Histogram] gcc -shared -fPIC  -O3 -DNDEBUG -Wl,-rpath,"//tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/lib" -o resources/libraries/libgslhelper.so src/histogram.o -lgsl
  ===> Building [OK] for Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH>
  ===> Testing: Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH>
  [Math::Libgsl::Histogram] t/00-use.rakutest ....... ok
  [Math::Libgsl::Histogram] t/01-raw-1d.rakutest .... ok
  [Math::Libgsl::Histogram] Native call expected argument 1 to reference a native integer, but got NativeRef
  [Math::Libgsl::Histogram]   in block <unit> at t/02-raw-2d.rakutest line 83
  [Math::Libgsl::Histogram] t/02-raw-2d.rakutest .... 
  [Math::Libgsl::Histogram] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Histogram] All 3 subtests passed 
  [Math::Libgsl::Histogram] This representation (P6int) cannot unbox to a native string (for type NativeCall::Types::size_t)
  [Math::Libgsl::Histogram]   in block  at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [Math::Libgsl::Histogram]   in block  at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [Math::Libgsl::Histogram]   in any  at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [Math::Libgsl::Histogram]   in method copy at /mnt/data/zef-data/tmp/Math-Libgsl-Histogram-0.0.1.tar.gz/Math-Libgsl-Histogram-0.0.1/lib/Math/Libgsl/Histogram.rakumod (Math::Libgsl::Histogram) line 62
  [Math::Libgsl::Histogram]   in block  at t/03-oo-1d.rakutest line 39
  [Math::Libgsl::Histogram]   in sub subtest at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 437
  [Math::Libgsl::Histogram]   in sub subtest at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 425
  [Math::Libgsl::Histogram]   in block <unit> at t/03-oo-1d.rakutest line 31
  [Math::Libgsl::Histogram]         # You planned 3 tests, but ran 2
  [Math::Libgsl::Histogram] t/03-oo-1d.rakutest ..... 
  [Math::Libgsl::Histogram] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Math::Libgsl::Histogram] All 2 subtests passed 
  [Math::Libgsl::Histogram] t/04-oo-1dPDF.rakutest .. ok
  [Math::Libgsl::Histogram] This representation (P6int) cannot unbox to a native string (for type NativeCall::Types::size_t)
  [Math::Libgsl::Histogram]   in block  at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [Math::Libgsl::Histogram]   in block  at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [Math::Libgsl::Histogram]   in any  at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [Math::Libgsl::Histogram]   in method copy at /mnt/data/zef-data/tmp/Math-Libgsl-Histogram-0.0.1.tar.gz/Math-Libgsl-Histogram-0.0.1/lib/Math/Libgsl/Histogram2D.rakumod (Math::Libgsl::Histogram2D) line 74
  [Math::Libgsl::Histogram]   in block  at t/05-oo-2d.rakutest line 45
  [Math::Libgsl::Histogram]   in sub subtest at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 437
  [Math::Libgsl::Histogram]   in sub subtest at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 425
  [Math::Libgsl::Histogram]   in block <unit> at t/05-oo-2d.rakutest line 37
  [Math::Libgsl::Histogram]         # You planned 3 tests, but ran 2
  [Math::Libgsl::Histogram] t/05-oo-2d.rakutest ..... 
  [Math::Libgsl::Histogram] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Math::Libgsl::Histogram] All 2 subtests passed 
  [Math::Libgsl::Histogram] t/06-oo-2dPDF.rakutest .. ok
  [Math::Libgsl::Histogram] t/99-meta.rakutest ...... ok
  [Math::Libgsl::Histogram] Test Summary Report
  [Math::Libgsl::Histogram] -------------------
  [Math::Libgsl::Histogram] t/02-raw-2d.rakutest  (Wstat: 256 Tests: 3 Failed: 0)
  [Math::Libgsl::Histogram]   Non-zero exit status: 1
  [Math::Libgsl::Histogram]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Histogram] t/03-oo-1d.rakutest   (Wstat: 65280 Tests: 2 Failed: 0)
  [Math::Libgsl::Histogram]   Non-zero exit status: 255
  [Math::Libgsl::Histogram]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Histogram] t/05-oo-2d.rakutest   (Wstat: 65280 Tests: 2 Failed: 0)
  [Math::Libgsl::Histogram]   Non-zero exit status: 255
  [Math::Libgsl::Histogram]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Histogram] Files=8, Tests=23, 30 wallclock secs ( 0.05 usr  0.01 sys + 30.39 cusr  2.77 csys = 33.22 CPU)
  [Math::Libgsl::Histogram] Result: FAIL
  ===> Testing [FAIL]: Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH>
  [Math::Libgsl::Histogram] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH>
  ===> Install [OK] for Math::Libgsl::Histogram:ver<0.0.1>:auth<cpan:FRITH>

  ```
  </details>
* [ ] [Math::Libgsl::Matrix](https://modules.raku.org/dist/Math::Libgsl::Matrix) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Math::Libgsl::Matrix
  ===> Found: Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH> to /mnt/data/zef-data/tmp/1643561343.365201.6555.822788197441/864e55860cef31e61050ebc5095549d5f3b74826.tar.gz
  ===> Extraction [OK]: Math::Libgsl::Matrix to /mnt/data/zef-data/tmp/864e55860cef31e61050ebc5095549d5f3b74826.tar.gz
  ===> Building: Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH>
  [Math::Libgsl::Matrix] Command: /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/bin/perl6 -MMONKEY-SEE-NO-EVAL -e exit((require ::(q|Distribution::Builder::MakeFromJSON|)).new(:meta(EVAL($*IN.slurp(:close)))).build(q|/mnt/data/zef-data/tmp/864e55860cef31e61050ebc5095549d5f3b74826.tar.gz/Math-Libgsl-Matrix-0.4.3|)??0!!1)
  [Math::Libgsl::Matrix] make: Nothing to be done for 'all'.
  ===> Building [OK] for Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH>
  ===> Testing: Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH>
  [Math::Libgsl::Matrix] t/00-use.rakutest ......... ok
  [Math::Libgsl::Matrix] t/01-raw-matrix.rakutest .. ok
  [Math::Libgsl::Matrix] t/02-block.rakutest ....... ok
  [Math::Libgsl::Matrix] t/03-vector.rakutest ...... ok
  [Math::Libgsl::Matrix] t/04-matrix.rakutest ...... ok
  [Math::Libgsl::Matrix] t/99-meta.rakutest ........ ok
  [Math::Libgsl::Matrix] All tests successful.
  [Math::Libgsl::Matrix] Files=6, Tests=85, 212 wallclock secs ( 0.13 usr  0.01 sys + 239.18 cusr 14.32 csys = 253.64 CPU)
  [Math::Libgsl::Matrix] Result: PASS
  ===> Testing [OK] for Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH>
  ===> Installing: Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH>
  ===> Install [OK] for Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Math::Libgsl::Matrix
  ===> Found: Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH> to /mnt/data/zef-data/tmp/1643560927.326991.2892.9164277337372/864e55860cef31e61050ebc5095549d5f3b74826.tar.gz
  ===> Extraction [OK]: Math::Libgsl::Matrix to /mnt/data/zef-data/tmp/864e55860cef31e61050ebc5095549d5f3b74826.tar.gz
  ===> Building: Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH>
  [Math::Libgsl::Matrix] Command: /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/bin/perl6 -MMONKEY-SEE-NO-EVAL -e exit((require ::(q|Distribution::Builder::MakeFromJSON|)).new(:meta(EVAL($*IN.slurp(:close)))).build(q|/mnt/data/zef-data/tmp/864e55860cef31e61050ebc5095549d5f3b74826.tar.gz/Math-Libgsl-Matrix-0.4.3|)??0!!1)
  [Math::Libgsl::Matrix] gcc -I src -c -fPIC -std=gnu99 -Wextra -Wall -Wno-unused-parameter -Wno-unused-function -Wno-missing-braces -Werror=pointer-arith -Werror=vla -O3 -DNDEBUG  -D_REENTRANT -D_FILE_OFFSET_BITS=64 -fPIC -DMVM_HEAPSNAPSHOT_FORMAT=2 -D_GNU_SOURCE -I/usr/include/gsl  -o src/matrix.o src/matrix.c
  [Math::Libgsl::Matrix] gcc -shared -fPIC  -O3 -DNDEBUG -Wl,-rpath,"//tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/lib" -o resources/libraries/libgslhelper.so src/matrix.o -lgsl
  ===> Building [OK] for Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH>
  ===> Testing: Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH>
  [Math::Libgsl::Matrix] t/00-use.rakutest ......... ok
  [Math::Libgsl::Matrix]     # Failed test 'can find index of min and max element'
  [Math::Libgsl::Matrix]     # at t/01-raw-matrix.rakutest line 156
  [Math::Libgsl::Matrix]     # Native call expected argument 1 to reference a native integer, but got NativeRef
  [Math::Libgsl::Matrix]     # Failed test 'index of max found'
  [Math::Libgsl::Matrix]     # at t/01-raw-matrix.rakutest line 158
  [Math::Libgsl::Matrix]     # You failed 2 tests of 10
  [Math::Libgsl::Matrix] # Failed test 'vector min and max'
  [Math::Libgsl::Matrix] # at t/01-raw-matrix.rakutest line 141
  [Math::Libgsl::Matrix]     # Failed test 'can find max indices'
  [Math::Libgsl::Matrix]     # at t/01-raw-matrix.rakutest line 374
  [Math::Libgsl::Matrix]     # Native call expected argument 1 to reference a native integer, but got NativeRef
  [Math::Libgsl::Matrix]     # Failed test 'can find min indices'
  [Math::Libgsl::Matrix]     # at t/01-raw-matrix.rakutest line 377
  [Math::Libgsl::Matrix]     # Native call expected argument 1 to reference a native integer, but got NativeRef
  [Math::Libgsl::Matrix]     # Failed test 'can find min and max indices'
  [Math::Libgsl::Matrix]     # at t/01-raw-matrix.rakutest line 379
  [Math::Libgsl::Matrix]     # Native call expected argument 1 to reference a native integer, but got NativeRef
  [Math::Libgsl::Matrix]     # You failed 3 tests of 10
  [Math::Libgsl::Matrix] # Failed test 'matrix min & max'
  [Math::Libgsl::Matrix] # at t/01-raw-matrix.rakutest line 365
  [Math::Libgsl::Matrix] # You failed 2 tests of 15
  [Math::Libgsl::Matrix] t/01-raw-matrix.rakutest .. 
  [Math::Libgsl::Matrix] Dubious, test returned 2 (wstat 512, 0x200)
  [Math::Libgsl::Matrix] Failed 2/15 subtests 
  [Math::Libgsl::Matrix] t/02-block.rakutest ....... ok
  [Math::Libgsl::Matrix] Native call expected argument 1 to reference a native integer, but got NativeRef
  [Math::Libgsl::Matrix]   in method minmax-index at /mnt/data/zef-data/tmp/864e55860cef31e61050ebc5095549d5f3b74826.tar.gz/Math-Libgsl-Matrix-0.4.3/lib/Math/Libgsl/Vector.rakumod (Math::Libgsl::Vector) line 186
  [Math::Libgsl::Matrix]   in block <unit> at t/03-vector.rakutest line 167
  [Math::Libgsl::Matrix] t/03-vector.rakutest ...... 
  [Math::Libgsl::Matrix] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Matrix] All 7 subtests passed 
  [Math::Libgsl::Matrix] Native call expected argument 1 to reference a native integer, but got NativeRef
  [Math::Libgsl::Matrix]   in method max-index at /mnt/data/zef-data/tmp/864e55860cef31e61050ebc5095549d5f3b74826.tar.gz/Math-Libgsl-Matrix-0.4.3/lib/Math/Libgsl/Matrix.rakumod (Math::Libgsl::Matrix) line 291
  [Math::Libgsl::Matrix]   in block <unit> at t/04-matrix.rakutest line 211
  [Math::Libgsl::Matrix] t/04-matrix.rakutest ...... 
  [Math::Libgsl::Matrix] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Matrix] All 8 subtests passed 
  [Math::Libgsl::Matrix] t/99-meta.rakutest ........ ok
  [Math::Libgsl::Matrix] Test Summary Report
  [Math::Libgsl::Matrix] -------------------
  [Math::Libgsl::Matrix] t/01-raw-matrix.rakutest (Wstat: 512 Tests: 15 Failed: 2)
  [Math::Libgsl::Matrix]   Failed tests:  7, 14
  [Math::Libgsl::Matrix]   Non-zero exit status: 2
  [Math::Libgsl::Matrix] t/03-vector.rakutest    (Wstat: 256 Tests: 7 Failed: 0)
  [Math::Libgsl::Matrix]   Non-zero exit status: 1
  [Math::Libgsl::Matrix]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Matrix] t/04-matrix.rakutest    (Wstat: 256 Tests: 8 Failed: 0)
  [Math::Libgsl::Matrix]   Non-zero exit status: 1
  [Math::Libgsl::Matrix]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Matrix] Files=6, Tests=81, 186 wallclock secs ( 0.12 usr  0.02 sys + 206.01 cusr 11.30 csys = 217.45 CPU)
  [Math::Libgsl::Matrix] Result: FAIL
  ===> Testing [FAIL]: Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH>
  [Math::Libgsl::Matrix] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH>
  ===> Install [OK] for Math::Libgsl::Matrix:ver<0.4.3>:auth<zef:FRITH>

  ```
  </details>
* [ ] [Math::Libgsl::Statistics](https://modules.raku.org/dist/Math::Libgsl::Statistics) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Math::Libgsl::Statistics
  ===> Found: Math::Libgsl::Statistics:ver<0.0.1>:auth<cpan:FRITH> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Math::Libgsl::Statistics:ver<0.0.1>:auth<cpan:FRITH> to /mnt/data/zef-data/tmp/1643558550.96807.2340.967080959713/Math-Libgsl-Statistics-0.0.1.tar.gz
  ===> Extraction [OK]: Math::Libgsl::Statistics to /mnt/data/zef-data/tmp/Math-Libgsl-Statistics-0.0.1.tar.gz
  ===> Testing: Math::Libgsl::Statistics:ver<0.0.1>:auth<cpan:FRITH>
  [Math::Libgsl::Statistics] t/00-use.rakutest ......... ok
  [Math::Libgsl::Statistics] t/01-raw-num64.rakutest ... ok
  [Math::Libgsl::Statistics] t/02-raw-num32.rakutest ... ok
  [Math::Libgsl::Statistics] t/03-raw-int32.rakutest ... ok
  [Math::Libgsl::Statistics] t/04-raw-uint32.rakutest .. ok
  [Math::Libgsl::Statistics] t/05-raw-int64.rakutest ... ok
  [Math::Libgsl::Statistics] t/06-raw-uint64.rakutest .. ok
  [Math::Libgsl::Statistics] t/07-raw-int16.rakutest ... ok
  [Math::Libgsl::Statistics] t/08-raw-uint16.rakutest .. ok
  [Math::Libgsl::Statistics] t/09-raw-int8.rakutest .... ok
  [Math::Libgsl::Statistics] t/10-raw-uint8.rakutest ... ok
  [Math::Libgsl::Statistics] t/11-num64.rakutest ....... ok
  [Math::Libgsl::Statistics] t/12-num32.rakutest ....... ok
  [Math::Libgsl::Statistics] t/13-int32.rakutest ....... ok
  [Math::Libgsl::Statistics] t/14-uint32.rakutest ...... ok
  [Math::Libgsl::Statistics] t/15-int64.rakutest ....... ok
  [Math::Libgsl::Statistics] t/16-uint64.rakutest ...... ok
  [Math::Libgsl::Statistics] t/17-int16.rakutest ....... ok
  [Math::Libgsl::Statistics] t/18-uint16.rakutest ...... ok
  [Math::Libgsl::Statistics] t/19-int8.rakutest ........ ok
  [Math::Libgsl::Statistics] t/20-uint8.rakutest ....... ok
  [Math::Libgsl::Statistics] t/99-meta.rakutest ........ ok
  [Math::Libgsl::Statistics] All tests successful.
  [Math::Libgsl::Statistics] Files=22, Tests=245, 152 wallclock secs ( 0.34 usr  0.05 sys + 148.84 cusr 19.08 csys = 168.31 CPU)
  [Math::Libgsl::Statistics] Result: PASS
  ===> Testing [OK] for Math::Libgsl::Statistics:ver<0.0.1>:auth<cpan:FRITH>
  ===> Installing: Math::Libgsl::Statistics:ver<0.0.1>:auth<cpan:FRITH>
  ===> Install [OK] for Math::Libgsl::Statistics:ver<0.0.1>:auth<cpan:FRITH>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Math::Libgsl::Statistics
  ===> Found: Math::Libgsl::Statistics:ver<0.0.1>:auth<cpan:FRITH> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Math::Libgsl::Statistics:ver<0.0.1>:auth<cpan:FRITH> to /mnt/data/zef-data/tmp/1643558296.73466.3373.301996523234/Math-Libgsl-Statistics-0.0.1.tar.gz
  ===> Extraction [OK]: Math::Libgsl::Statistics to /mnt/data/zef-data/tmp/Math-Libgsl-Statistics-0.0.1.tar.gz
  ===> Testing: Math::Libgsl::Statistics:ver<0.0.1>:auth<cpan:FRITH>
  [Math::Libgsl::Statistics] t/00-use.rakutest ......... ok
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in block <unit> at t/01-raw-num64.rakutest line 101
  [Math::Libgsl::Statistics] t/01-raw-num64.rakutest ... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 7 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in block <unit> at t/02-raw-num32.rakutest line 101
  [Math::Libgsl::Statistics] t/02-raw-num32.rakutest ... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 7 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in block <unit> at t/03-raw-int32.rakutest line 76
  [Math::Libgsl::Statistics] t/03-raw-int32.rakutest ... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in block <unit> at t/04-raw-uint32.rakutest line 76
  [Math::Libgsl::Statistics] t/04-raw-uint32.rakutest .. 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in block <unit> at t/05-raw-int64.rakutest line 76
  [Math::Libgsl::Statistics] t/05-raw-int64.rakutest ... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in block <unit> at t/06-raw-uint64.rakutest line 76
  [Math::Libgsl::Statistics] t/06-raw-uint64.rakutest .. 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in block <unit> at t/07-raw-int16.rakutest line 76
  [Math::Libgsl::Statistics] t/07-raw-int16.rakutest ... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in block <unit> at t/08-raw-uint16.rakutest line 76
  [Math::Libgsl::Statistics] t/08-raw-uint16.rakutest .. 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in block <unit> at t/09-raw-int8.rakutest line 76
  [Math::Libgsl::Statistics] t/09-raw-int8.rakutest .... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in block <unit> at t/10-raw-uint8.rakutest line 76
  [Math::Libgsl::Statistics] t/10-raw-uint8.rakutest ... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in sub sminmax-index at /mnt/data/zef-data/tmp/Math-Libgsl-Statistics-0.0.1.tar.gz/Math-Libgsl-Statistics-0.0.1/lib/Math/Libgsl/Statistics.rakumod (Math::Libgsl::Statistics) line 311
  [Math::Libgsl::Statistics]   in block <unit> at t/11-num64.rakutest line 99
  [Math::Libgsl::Statistics] t/11-num64.rakutest ....... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 7 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in sub sminmax-index at /mnt/data/zef-data/tmp/Math-Libgsl-Statistics-0.0.1.tar.gz/Math-Libgsl-Statistics-0.0.1/lib/Math/Libgsl/Statistics/Num32.rakumod (Math::Libgsl::Statistics::Num32) line 311
  [Math::Libgsl::Statistics]   in block <unit> at t/12-num32.rakutest line 99
  [Math::Libgsl::Statistics] t/12-num32.rakutest ....... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 7 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in sub sminmax-index at /mnt/data/zef-data/tmp/Math-Libgsl-Statistics-0.0.1.tar.gz/Math-Libgsl-Statistics-0.0.1/lib/Math/Libgsl/Statistics/Int32.rakumod (Math::Libgsl::Statistics::Int32) line 195
  [Math::Libgsl::Statistics]   in block <unit> at t/13-int32.rakutest line 76
  [Math::Libgsl::Statistics] t/13-int32.rakutest ....... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in sub sminmax-index at /mnt/data/zef-data/tmp/Math-Libgsl-Statistics-0.0.1.tar.gz/Math-Libgsl-Statistics-0.0.1/lib/Math/Libgsl/Statistics/UInt32.rakumod (Math::Libgsl::Statistics::UInt32) line 195
  [Math::Libgsl::Statistics]   in block <unit> at t/14-uint32.rakutest line 76
  [Math::Libgsl::Statistics] t/14-uint32.rakutest ...... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in sub sminmax-index at /mnt/data/zef-data/tmp/Math-Libgsl-Statistics-0.0.1.tar.gz/Math-Libgsl-Statistics-0.0.1/lib/Math/Libgsl/Statistics/Int64.rakumod (Math::Libgsl::Statistics::Int64) line 195
  [Math::Libgsl::Statistics]   in block <unit> at t/15-int64.rakutest line 76
  [Math::Libgsl::Statistics] t/15-int64.rakutest ....... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in sub sminmax-index at /mnt/data/zef-data/tmp/Math-Libgsl-Statistics-0.0.1.tar.gz/Math-Libgsl-Statistics-0.0.1/lib/Math/Libgsl/Statistics/UInt64.rakumod (Math::Libgsl::Statistics::UInt64) line 195
  [Math::Libgsl::Statistics]   in block <unit> at t/16-uint64.rakutest line 76
  [Math::Libgsl::Statistics] t/16-uint64.rakutest ...... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in sub sminmax-index at /mnt/data/zef-data/tmp/Math-Libgsl-Statistics-0.0.1.tar.gz/Math-Libgsl-Statistics-0.0.1/lib/Math/Libgsl/Statistics/Int16.rakumod (Math::Libgsl::Statistics::Int16) line 195
  [Math::Libgsl::Statistics]   in block <unit> at t/17-int16.rakutest line 76
  [Math::Libgsl::Statistics] t/17-int16.rakutest ....... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in sub sminmax-index at /mnt/data/zef-data/tmp/Math-Libgsl-Statistics-0.0.1.tar.gz/Math-Libgsl-Statistics-0.0.1/lib/Math/Libgsl/Statistics/UInt16.rakumod (Math::Libgsl::Statistics::UInt16) line 195
  [Math::Libgsl::Statistics]   in block <unit> at t/18-uint16.rakutest line 76
  [Math::Libgsl::Statistics] t/18-uint16.rakutest ...... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in sub sminmax-index at /mnt/data/zef-data/tmp/Math-Libgsl-Statistics-0.0.1.tar.gz/Math-Libgsl-Statistics-0.0.1/lib/Math/Libgsl/Statistics/Int8.rakumod (Math::Libgsl::Statistics::Int8) line 195
  [Math::Libgsl::Statistics]   in block <unit> at t/19-int8.rakutest line 76
  [Math::Libgsl::Statistics] t/19-int8.rakutest ........ 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] Native call expected argument 0 to reference a native integer, but got NativeRef
  [Math::Libgsl::Statistics]   in sub sminmax-index at /mnt/data/zef-data/tmp/Math-Libgsl-Statistics-0.0.1.tar.gz/Math-Libgsl-Statistics-0.0.1/lib/Math/Libgsl/Statistics/UInt8.rakumod (Math::Libgsl::Statistics::UInt8) line 195
  [Math::Libgsl::Statistics]   in block <unit> at t/20-uint8.rakutest line 76
  [Math::Libgsl::Statistics] t/20-uint8.rakutest ....... 
  [Math::Libgsl::Statistics] Dubious, test returned 1 (wstat 256, 0x100)
  [Math::Libgsl::Statistics] All 6 subtests passed 
  [Math::Libgsl::Statistics] t/99-meta.rakutest ........ ok
  [Math::Libgsl::Statistics] Test Summary Report
  [Math::Libgsl::Statistics] -------------------
  [Math::Libgsl::Statistics] t/01-raw-num64.rakutest (Wstat: 256 Tests: 7 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/02-raw-num32.rakutest (Wstat: 256 Tests: 7 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/03-raw-int32.rakutest (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/04-raw-uint32.rakutest (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/05-raw-int64.rakutest (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/06-raw-uint64.rakutest (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/07-raw-int16.rakutest (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/08-raw-uint16.rakutest (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/09-raw-int8.rakutest  (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/10-raw-uint8.rakutest (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/11-num64.rakutest     (Wstat: 256 Tests: 7 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/12-num32.rakutest     (Wstat: 256 Tests: 7 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/13-int32.rakutest     (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/14-uint32.rakutest    (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/15-int64.rakutest     (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/16-uint64.rakutest    (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/17-int16.rakutest     (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/18-uint16.rakutest    (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/19-int8.rakutest      (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] t/20-uint8.rakutest     (Wstat: 256 Tests: 6 Failed: 0)
  [Math::Libgsl::Statistics]   Non-zero exit status: 1
  [Math::Libgsl::Statistics]   Parse errors: No plan found in TAP output
  [Math::Libgsl::Statistics] Files=22, Tests=145, 128 wallclock secs ( 0.27 usr  0.01 sys + 125.40 cusr 10.38 csys = 136.06 CPU)
  [Math::Libgsl::Statistics] Result: FAIL
  ===> Testing [FAIL]: Math::Libgsl::Statistics:ver<0.0.1>:auth<cpan:FRITH>
  [Math::Libgsl::Statistics] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Math::Libgsl::Statistics:ver<0.0.1>:auth<cpan:FRITH>
  ===> Install [OK] for Math::Libgsl::Statistics:ver<0.0.1>:auth<cpan:FRITH>

  ```
  </details>
* [ ] [Native::Packing](https://modules.raku.org/dist/Native::Packing) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Native::Packing
  ===> Found: Native::Packing:ver<0.0.4>:auth<github:pdf-raku> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Native::Packing:ver<0.0.4>:auth<github:pdf-raku> to /mnt/data/zef-data/tmp/1643558450.86821.7980.066332883033/Native-Packing-0.0.4.tar.gz
  ===> Extraction [OK]: Native::Packing to /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz
  ===> Testing: Native::Packing:ver<0.0.4>:auth<github:pdf-raku>
  [Native::Packing] t/00-readme.t ..... ok
  [Native::Packing] t/basic.t ......... ok
  [Native::Packing] t/host-packing.t .. ok
  [Native::Packing] t/inheritance.t ... ok
  [Native::Packing] t/read.t .......... ok
  [Native::Packing] t/sub-records.t ... ok
  [Native::Packing] All tests successful.
  [Native::Packing] Files=6, Tests=26,  8 wallclock secs ( 0.03 usr  0.01 sys + 10.04 cusr  0.60 csys = 10.68 CPU)
  [Native::Packing] Result: PASS
  ===> Testing [OK] for Native::Packing:ver<0.0.4>:auth<github:pdf-raku>
  ===> Installing: Native::Packing:ver<0.0.4>:auth<github:pdf-raku>
  ===> Install [OK] for Native::Packing:ver<0.0.4>:auth<github:pdf-raku>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Native::Packing
  ===> Found: Native::Packing:ver<0.0.4>:auth<github:pdf-raku> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Native::Packing:ver<0.0.4>:auth<github:pdf-raku> to /mnt/data/zef-data/tmp/1643558372.80129.3857.733917153775/Native-Packing-0.0.4.tar.gz
  ===> Extraction [OK]: Native::Packing to /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz
  ===> Testing: Native::Packing:ver<0.0.4>:auth<github:pdf-raku>
  [Native::Packing] t/00-readme.t ..... ok
  [Native::Packing] This representation (P6int) cannot unbox to a native string (for type uint8)
  [Native::Packing]   in method pack-foreign at /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz/Native-Packing-0.0.4/lib/Native/Packing.rakumod (Native::Packing) line 223
  [Native::Packing]   in method pack at /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz/Native-Packing-0.0.4/lib/Native/Packing.rakumod (Native::Packing) line 290
  [Native::Packing]   in block <unit> at t/basic.t line 16
  [Native::Packing] t/basic.t ......... 
  [Native::Packing] Dubious, test returned 1 (wstat 256, 0x100)
  [Native::Packing] All 1 subtests passed 
  [Native::Packing] t/host-packing.t .. ok
  [Native::Packing] This representation (P6int) cannot unbox to a native string (for type uint16)
  [Native::Packing]   in method pack-foreign at /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz/Native-Packing-0.0.4/lib/Native/Packing.rakumod (Native::Packing) line 223
  [Native::Packing]   in method pack at /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz/Native-Packing-0.0.4/lib/Native/Packing.rakumod (Native::Packing) line 290
  [Native::Packing]   in block <unit> at t/inheritance.t line 16
  [Native::Packing] t/inheritance.t ... 
  [Native::Packing] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Native::Packing] Failed 1/1 subtests 
  [Native::Packing] This representation (P6int) cannot unbox to a native string (for type uint8)
  [Native::Packing]   in method pack-foreign at /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz/Native-Packing-0.0.4/lib/Native/Packing.rakumod (Native::Packing) line 223
  [Native::Packing]   in method write-foreign at /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz/Native-Packing-0.0.4/lib/Native/Packing.rakumod (Native::Packing) line 231
  [Native::Packing]   in method write at /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz/Native-Packing-0.0.4/lib/Native/Packing.rakumod (Native::Packing) line 296
  [Native::Packing]   in block <unit> at t/read.t line 27
  [Native::Packing] t/read.t .......... 
  [Native::Packing] Dubious, test returned 1 (wstat 256, 0x100)
  [Native::Packing] No subtests run 
  [Native::Packing] This representation (P6int) cannot unbox to a native string (for type uint16)
  [Native::Packing]   in method pack-foreign at /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz/Native-Packing-0.0.4/lib/Native/Packing.rakumod (Native::Packing) line 223
  [Native::Packing]   in method pack at /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz/Native-Packing-0.0.4/lib/Native/Packing.rakumod (Native::Packing) line 290
  [Native::Packing]   in sub pack-foreign-attribute at /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz/Native-Packing-0.0.4/lib/Native/Packing.rakumod (Native::Packing) line 205
  [Native::Packing]   in method pack-foreign at /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz/Native-Packing-0.0.4/lib/Native/Packing.rakumod (Native::Packing) line 224
  [Native::Packing]   in method pack at /mnt/data/zef-data/tmp/Native-Packing-0.0.4.tar.gz/Native-Packing-0.0.4/lib/Native/Packing.rakumod (Native::Packing) line 290
  [Native::Packing]   in block <unit> at t/sub-records.t line 25
  [Native::Packing] t/sub-records.t ... 
  [Native::Packing] Dubious, test returned 1 (wstat 256, 0x100)
  [Native::Packing] No subtests run 
  [Native::Packing] Test Summary Report
  [Native::Packing] -------------------
  [Native::Packing] t/basic.t       (Wstat: 256 Tests: 1 Failed: 0)
  [Native::Packing]   Non-zero exit status: 1
  [Native::Packing]   Parse errors: No plan found in TAP output
  [Native::Packing] t/inheritance.t (Wstat: 65280 Tests: 0 Failed: 0)
  [Native::Packing]   Non-zero exit status: 255
  [Native::Packing]   Parse errors: Bad plan.  You planned 1 tests but ran 0.
  [Native::Packing] t/read.t        (Wstat: 256 Tests: 0 Failed: 0)
  [Native::Packing]   Non-zero exit status: 1
  [Native::Packing]   Parse errors: No plan found in TAP output
  [Native::Packing] t/sub-records.t (Wstat: 256 Tests: 0 Failed: 0)
  [Native::Packing]   Non-zero exit status: 1
  [Native::Packing]   Parse errors: No plan found in TAP output
  [Native::Packing] Files=6, Tests=5,  8 wallclock secs ( 0.02 usr  0.02 sys +  8.66 cusr  0.33 csys =  9.03 CPU)
  [Native::Packing] Result: FAIL
  ===> Testing [FAIL]: Native::Packing:ver<0.0.4>:auth<github:pdf-raku>
  [Native::Packing] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Native::Packing:ver<0.0.4>:auth<github:pdf-raku>
  ===> Install [OK] for Native::Packing:ver<0.0.4>:auth<github:pdf-raku>

  ```
  </details>
* [ ] [Net::LibIDN](https://modules.raku.org/dist/Net::LibIDN) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Net::LibIDN
  ===> Found: Net::LibIDN:ver<0.0.2> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Net::LibIDN:ver<0.0.2> to /mnt/data/zef-data/tmp/1643558487.91411.9135.334194874727/Net-LibIDN-0.0.2.tar.gz
  ===> Extraction [OK]: Net::LibIDN to /mnt/data/zef-data/tmp/Net-LibIDN-0.0.2.tar.gz
  ===> Testing: Net::LibIDN:ver<0.0.2>
  [Net::LibIDN] t/01-native.t ...... ok
  [Net::LibIDN] t/02-tld.t ......... ok
  [Net::LibIDN] t/03-stringprep.t .. ok
  [Net::LibIDN] t/04-punycode.t .... ok
  [Net::LibIDN] t/05-idna.t ........ ok
  [Net::LibIDN] All tests successful.
  [Net::LibIDN] Files=5, Tests=33, 14 wallclock secs ( 0.04 usr  0.00 sys + 16.11 cusr  1.00 csys = 17.15 CPU)
  [Net::LibIDN] Result: PASS
  ===> Testing [OK] for Net::LibIDN:ver<0.0.2>
  ===> Installing: Net::LibIDN:ver<0.0.2>
  ===> Install [OK] for Net::LibIDN:ver<0.0.2>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Net::LibIDN
  ===> Found: Net::LibIDN:ver<0.0.2> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Net::LibIDN:ver<0.0.2> to /mnt/data/zef-data/tmp/1643558400.82655.534.3490153070851/Net-LibIDN-0.0.2.tar.gz
  ===> Extraction [OK]: Net::LibIDN to /mnt/data/zef-data/tmp/Net-LibIDN-0.0.2.tar.gz
  ===> Testing: Net::LibIDN:ver<0.0.2>
  [Net::LibIDN] t/01-native.t ...... ok
  [Net::LibIDN] This representation (P6int) cannot unbox to a native string (for type NativeCall::Types::size_t)
  [Net::LibIDN]   in sub _is_deeply at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 694
  [Net::LibIDN]   in sub is-deeply at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 609
  [Net::LibIDN]   in block <unit> at t/02-tld.t line 49
  [Net::LibIDN] # You planned 13 tests, but ran 10
  [Net::LibIDN] t/02-tld.t ......... 
  [Net::LibIDN] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Net::LibIDN] Failed 3/13 subtests 
  [Net::LibIDN] Native call expected argument 2 to reference a native integer, but got NativeRef
  [Net::LibIDN]   in method utf8_to_ucs4 at /mnt/data/zef-data/tmp/Net-LibIDN-0.0.2.tar.gz/Net-LibIDN-0.0.2/lib/Net/LibIDN/StringPrep.pm6 (Net::LibIDN::StringPrep) line 131
  [Net::LibIDN]   in block <unit> at t/03-stringprep.t line 36
  [Net::LibIDN] # You planned 11 tests, but ran 10
  [Net::LibIDN] t/03-stringprep.t .. 
  [Net::LibIDN] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Net::LibIDN] Failed 1/11 subtests 
  [Net::LibIDN] Native call expected argument 2 to reference a native integer, but got NativeRef
  [Net::LibIDN]   in method utf8_to_ucs4 at /mnt/data/zef-data/tmp/Net-LibIDN-0.0.2.tar.gz/Net-LibIDN-0.0.2/lib/Net/LibIDN/StringPrep.pm6 (Net::LibIDN::StringPrep) line 131
  [Net::LibIDN]   in method encode at /mnt/data/zef-data/tmp/Net-LibIDN-0.0.2.tar.gz/Net-LibIDN-0.0.2/lib/Net/LibIDN/Punycode.pm6 (Net::LibIDN::Punycode) line 34
  [Net::LibIDN]   in block <unit> at t/04-punycode.t line 10
  [Net::LibIDN] t/04-punycode.t .... 
  [Net::LibIDN] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Net::LibIDN] Failed 4/4 subtests 
  [Net::LibIDN] t/05-idna.t ........ ok
  [Net::LibIDN] Test Summary Report
  [Net::LibIDN] -------------------
  [Net::LibIDN] t/02-tld.t       (Wstat: 65280 Tests: 10 Failed: 0)
  [Net::LibIDN]   Non-zero exit status: 255
  [Net::LibIDN]   Parse errors: Bad plan.  You planned 13 tests but ran 10.
  [Net::LibIDN] t/03-stringprep.t (Wstat: 65280 Tests: 10 Failed: 0)
  [Net::LibIDN]   Non-zero exit status: 255
  [Net::LibIDN]   Parse errors: Bad plan.  You planned 11 tests but ran 10.
  [Net::LibIDN] t/04-punycode.t  (Wstat: 65280 Tests: 0 Failed: 0)
  [Net::LibIDN]   Non-zero exit status: 255
  [Net::LibIDN]   Parse errors: Bad plan.  You planned 4 tests but ran 0.
  [Net::LibIDN] Files=5, Tests=25, 11 wallclock secs ( 0.04 usr  0.00 sys + 13.92 cusr  0.87 csys = 14.83 CPU)
  [Net::LibIDN] Result: FAIL
  ===> Testing [FAIL]: Net::LibIDN:ver<0.0.2>
  [Net::LibIDN] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Net::LibIDN:ver<0.0.2>
  ===> Install [OK] for Net::LibIDN:ver<0.0.2>

  ```
  </details>
* [ ] [Net::SMTP](https://modules.raku.org/dist/Net::SMTP) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Net::SMTP
  ===> Found: Net::SMTP:ver<1.2.0> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Net::SMTP:ver<1.2.0> to /mnt/data/zef-data/tmp/1643562762.494214.6769.674292213531/P6-Net-SMTP.git
  ===> Extraction [OK]: Net::SMTP to /mnt/data/zef-data/tmp/P6-Net-SMTP.git
  ===> Testing: Net::SMTP:ver<1.2.0>
  [Net::SMTP] t/01-raw.t ..... ok
  [Net::SMTP] t/02-simple.t .. ok
  [Net::SMTP] t/03-auth.t .... ok
  [Net::SMTP] All tests successful.
  [Net::SMTP] Files=3, Tests=22, 44 wallclock secs ( 0.04 usr  0.00 sys + 42.40 cusr  2.93 csys = 45.37 CPU)
  [Net::SMTP] Result: PASS
  ===> Testing [OK] for Net::SMTP:ver<1.2.0>
  ===> Installing: Net::SMTP:ver<1.2.0>
  ===> Install [OK] for Net::SMTP:ver<1.2.0>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Net::SMTP
  ===> Found: Net::SMTP:ver<1.2.0> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Net::SMTP:ver<1.2.0> to /mnt/data/zef-data/tmp/1643562655.486248.6021.184070333553/P6-Net-SMTP.git
  ===> Extraction [OK]: Net::SMTP to /mnt/data/zef-data/tmp/P6-Net-SMTP.git
  ===> Testing: Net::SMTP:ver<1.2.0>
  [Net::SMTP] t/01-raw.t ..... ok
  [Net::SMTP] t/02-simple.t .. ok
  [Net::SMTP] Cannot unbox negative bigint into native unsigned integer
  [Net::SMTP]   in sub  at /mnt/installed/Digest_0.4.0/sources/5A8D494FB2AE06FC0FAA8252FB8F0D20D35390A5 (Digest) line 9
  [Net::SMTP]   in sub md5-block at /mnt/installed/Digest_0.4.0/sources/5A8D494FB2AE06FC0FAA8252FB8F0D20D35390A5 (Digest) line 37
  [Net::SMTP]   in sub md5 at /mnt/installed/Digest_0.4.0/sources/5A8D494FB2AE06FC0FAA8252FB8F0D20D35390A5 (Digest) line 49
  [Net::SMTP]   in sub hmac at /mnt/installed/Digest::HMAC_1.0.2/sources/1CA1F6BF265ABA065F66E4523180621AFFE58981 (Digest::HMAC) line 15
  [Net::SMTP]   in sub hmac-hex at /mnt/installed/Digest::HMAC_1.0.2/sources/1CA1F6BF265ABA065F66E4523180621AFFE58981 (Digest::HMAC) line 22
  [Net::SMTP]   in method auth-cram-md5 at /mnt/data/zef-data/tmp/P6-Net-SMTP.git/8c2ad0d3857ae54a3472d6f45cb28ed96d174f4a/lib/Net/SMTP/Raw.pm6 (Net::SMTP::Raw) line 104
  [Net::SMTP]   in block  at /mnt/data/zef-data/tmp/P6-Net-SMTP.git/8c2ad0d3857ae54a3472d6f45cb28ed96d174f4a/lib/Net/SMTP/Simple.pm6 (Net::SMTP::Simple) line 122
  [Net::SMTP]   in method auth at /mnt/data/zef-data/tmp/P6-Net-SMTP.git/8c2ad0d3857ae54a3472d6f45cb28ed96d174f4a/lib/Net/SMTP/Simple.pm6 (Net::SMTP::Simple) line 110
  [Net::SMTP]   in block <unit> at t/03-auth.t line 50
  [Net::SMTP] # You planned 5 tests, but ran 3
  [Net::SMTP] t/03-auth.t .... 
  [Net::SMTP] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Net::SMTP] Failed 2/5 subtests 
  [Net::SMTP] Test Summary Report
  [Net::SMTP] -------------------
  [Net::SMTP] t/03-auth.t  (Wstat: 65280 Tests: 3 Failed: 0)
  [Net::SMTP]   Non-zero exit status: 255
  [Net::SMTP]   Parse errors: Bad plan.  You planned 5 tests but ran 3.
  [Net::SMTP] Files=3, Tests=20, 10 wallclock secs ( 0.02 usr  0.01 sys +  9.73 cusr  0.46 csys = 10.22 CPU)
  [Net::SMTP] Result: FAIL
  ===> Testing [FAIL]: Net::SMTP:ver<1.2.0>
  [Net::SMTP] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Net::SMTP:ver<1.2.0>
  ===> Install [OK] for Net::SMTP:ver<1.2.0>

  ```
  </details>
* [ ] [Numeric::Pack](https://modules.raku.org/dist/Numeric::Pack) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Numeric::Pack
  ===> Found: Numeric::Pack:ver<0.4.1> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Numeric::Pack:ver<0.4.1> to /mnt/data/zef-data/tmp/1643558506.93007.4496.734944329231/p6-Numeric-Pack.git
  ===> Extraction [OK]: Numeric::Pack to /mnt/data/zef-data/tmp/p6-Numeric-Pack.git
  ===> Testing: Numeric::Pack:ver<0.4.1>
  [Numeric::Pack] t/01-basic.t ...... ok
  [Numeric::Pack] t/a0-test-meta.t .. ok
  [Numeric::Pack] All tests successful.
  [Numeric::Pack] Files=2, Tests=54,  6 wallclock secs ( 0.03 usr  0.00 sys +  7.09 cusr  0.27 csys =  7.39 CPU)
  [Numeric::Pack] Result: PASS
  ===> Testing [OK] for Numeric::Pack:ver<0.4.1>
  ===> Installing: Numeric::Pack:ver<0.4.1>
  ===> Install [OK] for Numeric::Pack:ver<0.4.1>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Numeric::Pack
  ===> Found: Numeric::Pack:ver<0.4.1> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: Numeric::Pack:ver<0.4.1> to /mnt/data/zef-data/tmp/1643558430.85702.8694.175110059292/p6-Numeric-Pack.git
  ===> Extraction [OK]: Numeric::Pack to /mnt/data/zef-data/tmp/p6-Numeric-Pack.git
  ===> Testing: Numeric::Pack:ver<0.4.1>
  [Numeric::Pack] This container does not reference a native integer
  [Numeric::Pack]   in method set-buf at /mnt/data/zef-data/tmp/p6-Numeric-Pack.git/964da33aa72c08c49a66c31bb9850c26b74cf6be/lib/Numeric/Pack.pm6 (Numeric::Pack) line 437
  [Numeric::Pack]   in sub unpack-int8 at /mnt/data/zef-data/tmp/p6-Numeric-Pack.git/964da33aa72c08c49a66c31bb9850c26b74cf6be/lib/Numeric/Pack.pm6 (Numeric::Pack) line 477
  [Numeric::Pack]   in block <unit> at t/01-basic.t line 50
  [Numeric::Pack] # You planned 53 tests, but ran 22
  [Numeric::Pack] t/01-basic.t ...... 
  [Numeric::Pack] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Numeric::Pack] Failed 31/53 subtests 
  [Numeric::Pack] t/a0-test-meta.t .. ok
  [Numeric::Pack] Test Summary Report
  [Numeric::Pack] -------------------
  [Numeric::Pack] t/01-basic.t    (Wstat: 65280 Tests: 22 Failed: 0)
  [Numeric::Pack]   Non-zero exit status: 255
  [Numeric::Pack]   Parse errors: Bad plan.  You planned 53 tests but ran 22.
  [Numeric::Pack] Files=2, Tests=23,  5 wallclock secs ( 0.03 usr  0.00 sys +  6.19 cusr  0.18 csys =  6.40 CPU)
  [Numeric::Pack] Result: FAIL
  ===> Testing [FAIL]: Numeric::Pack:ver<0.4.1>
  [Numeric::Pack] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Numeric::Pack:ver<0.4.1>
  ===> Install [OK] for Numeric::Pack:ver<0.4.1>

  ```
  </details>
* [ ] [PDF](https://modules.raku.org/dist/PDF) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: PDF
  ===> Found: PDF:ver<0.4.19>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: PDF:ver<0.4.19>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643562692.488694.871.0383901379947/PDF-0.4.19.tar.gz
  ===> Extraction [OK]: PDF to /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz
  ===> Testing: PDF:ver<0.4.19>:auth<cpan:WARRINGD>
  [PDF] t/00-helloworld.t ...... ok
  [PDF] t/01-readme.t .......... ok
  [PDF] t/cos-coerce.t ......... ok
  [PDF] t/cos-date-string.t .... ok
  [PDF] t/cos-deref.t .......... ok
  [PDF] t/cos-text-string.t .... ok
  [PDF] t/cos-tie-entry.t ...... ok
  [PDF] t/cos-tie-index.t ...... ok
  [PDF] t/cos-tie.t ............ ok
  [PDF] t/cos-type-info.t ...... ok
  [PDF] t/cos-type-objstm.t .... ok
  [PDF] t/cos-type-xref.t ...... ok
  [PDF] t/cos-util.t ........... ok
  [PDF] t/filter-ascii85.t ..... ok
  [PDF] t/filter-asciihex.t .... ok
  [PDF] t/filter-flate.t ....... ok
  [PDF] t/filter-lzw.t ......... ok
  [PDF] t/filter-predictors.t .. ok
  [PDF] t/filter-runlength.t ... ok
  [PDF] t/filter.t ............. ok
  [PDF] t/indobj-array.t ....... ok
  [PDF] t/indobj-bool.t ........ ok
  [PDF] t/indobj-dict.t ........ ok
  [PDF] t/indobj-name.t ........ ok
  [PDF] t/indobj-null.t ........ ok
  [PDF] t/indobj-num.t ......... ok
  [PDF] t/indobj-stream.t ...... ok
  [PDF] t/indobj-string.t ...... ok
  [PDF] t/indobj.t ............. ok
  [PDF] t/io-crypt.t ........... ok
  [PDF] t/io-serialize.t ....... ok
  [PDF] t/io-util.t ............ ok
  [PDF] t/io.t ................. ok
  [PDF] t/pdf-cos.t ............ ok
  [PDF] t/pdf-crypt-aes.t ...... ok
  [PDF] t/pdf-crypt-rc4.t ...... ok
  [PDF] t/pdf-open.t ........... ok
  [PDF] t/pdf-reencrypt.t ...... ok
  [PDF] t/read-fdf.t ........... ok
  [PDF] t/read-pdf.t ........... ok
  [PDF] t/reader-deref.t ....... ok
  [PDF] t/reader-exceptions.t .. ok
  [PDF] t/update-encrypted.t ... ok
  [PDF] t/update.t ............. ok
  [PDF] t/write-ast.t .......... ok
  [PDF] t/write-indobj.t ....... ok
  [PDF] t/write-pdf.t .......... ok
  [PDF] All tests successful.
  [PDF] Files=47, Tests=1011, 215 wallclock secs ( 0.31 usr  0.08 sys + 216.08 cusr 12.31 csys = 228.78 CPU)
  [PDF] Result: PASS
  ===> Testing [OK] for PDF:ver<0.4.19>:auth<cpan:WARRINGD>
  ===> Installing: PDF:ver<0.4.19>:auth<cpan:WARRINGD>
  ===> Install [OK] for PDF:ver<0.4.19>:auth<cpan:WARRINGD>

  1 bin/ script [pdf-rewriter.raku] installed to:
  /tmp/OXYDQHoDcJ/bin

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: PDF
  ===> Found: PDF:ver<0.4.19>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: PDF:ver<0.4.19>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643562402.464246.4926.941999901733/PDF-0.4.19.tar.gz
  ===> Extraction [OK]: PDF to /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz
  ===> Testing: PDF:ver<0.4.19>:auth<cpan:WARRINGD>
  [PDF] # Failed test 'save-as pdf'
  [PDF] # at t/00-helloworld.t line 40
  [PDF] # MultiDimArray: bindpos expected uint register
  [PDF] MultiDimArray: bindpos expected uint register
  [PDF]   in method make-trailer-xref at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Writer.rakumod (PDF::IO::Writer) line 161
  [PDF]   in method make-trailer at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Writer.rakumod (PDF::IO::Writer) line 105
  [PDF]   in method write-body at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Writer.rakumod (PDF::IO::Writer) line 60
  [PDF]   in method write-body at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Writer.rakumod (PDF::IO::Writer) line 46
  [PDF]   in method write-cos at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Writer.rakumod (PDF::IO::Writer) line 335
  [PDF]   in method write at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Writer.rakumod (PDF::IO::Writer) line 505
  [PDF]   in method write at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Writer.rakumod (PDF::IO::Writer) line 526
  [PDF]   in method Str at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF.rakumod (PDF) line 238
  [PDF]   in block <unit> at t/00-helloworld.t line 48
  [PDF] # You planned 11 tests, but ran 6
  [PDF] # You failed 1 test of 6
  [PDF] t/00-helloworld.t ...... 
  [PDF] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF] Failed 6/11 subtests 
  [PDF] # Failed test 'code sample'
  [PDF] # at t/01-readme.t line 44
  [PDF] # MultiDimArray: bindpos expected uint register
  [PDF] eval error: #!/usr/bin/env raku
  [PDF] # creates examples/helloworld.pdf
  [PDF] use PDF;
  [PDF] use PDF::COS::Name;
  [PDF] use PDF::COS::Dict;
  [PDF] use PDF::COS::Stream;
  [PDF] use PDF::COS::Type::Info;
  [PDF] sub prefix:</>($s) { PDF::COS::Name.COERCE($s) };
  [PDF] # construct a simple PDF document from scratch
  [PDF] my PDF $pdf .= new;
  [PDF] my PDF::COS::Dict $catalog = $pdf.Root = { :Type(/'Catalog') };
  [PDF] my @MediaBox  = 0, 0, 250, 100;
  [PDF] # define font /F1 as core-font Helvetica
  [PDF] my %Resources = :Procset[ /'PDF', /'Text'],
  [PDF]                 :Font{
  [PDF]                     :F1{
  [PDF]                         :Type(/'Font'),
  [PDF]                         :Subtype(/'Type1'),
  [PDF]                         :BaseFont(/'Helvetica'),
  [PDF]                         :Encoding(/'MacRomanEncoding'),
  [PDF]                     },
  [PDF]                 };
  [PDF] my PDF::COS::Dict $page-index = $catalog<Pages> = { :Type(/'Pages'), :@MediaBox, :%Resources, :Kids[], :Count(0) };
  [PDF] # add some standard metadata
  [PDF] my PDF::COS::Type::Info $info = $pdf.Info //= {};
  [PDF] $info.CreationDate = DateTime.new( :year(2015), :month(12), :day(25) );
  [PDF] $info.Producer = "Raku PDF";
  [PDF] # define some basic content
  [PDF] my PDF::COS::Stream $Contents .= COERCE: { :decoded("BT /F1 24 Tf  15 25 Td (Hello, world!) Tj ET" ) };
  [PDF] # create a new page. add it to the page tree
  [PDF] $page-index<Kids>.push: { :Type(/'Page'), :Parent($page-index), :$Contents };
  [PDF] $page-index<Count>++;
  [PDF] # save the PDF to a file
  [PDF] $pdf.save-as: 'examples/helloworld.pdf';
  [PDF]   in block  at t/01-readme.t line 44
  [PDF]   in block <unit> at t/01-readme.t line 16
  [PDF] t/01-readme.t .......... 
  [PDF] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF] Failed 1/1 subtests 
  [PDF] t/cos-coerce.t ......... ok
  [PDF] t/cos-date-string.t .... ok
  [PDF] t/cos-deref.t .......... ok
  [PDF] t/cos-text-string.t .... ok
  [PDF] # Failed test 'subset dict - invalid'
  [PDF] # at t/cos-tie-entry.t line 58
  [PDF] # You failed 1 test of 74
  [PDF] t/cos-tie-entry.t ...... 
  [PDF] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF] Failed 1/74 subtests 
  [PDF] t/cos-tie-index.t ...... ok
  [PDF] This container does not reference a native integer
  [PDF]   in method xref-section at /mnt/installed/PDF::Grammar_0.2.6/sources/3DBD2EF19791BBD032B63681B3B1621891B30E52 (PDF::Grammar::COS::Actions) line 107
  [PDF]   in regex xref-section at /mnt/installed/PDF::Grammar_0.2.6/sources/F1061028B84269AA2ABE44FD9C1917D2E9C1E63F (PDF::Grammar::COS) line 42
  [PDF]   in regex xref at /mnt/installed/PDF::Grammar_0.2.6/sources/F1061028B84269AA2ABE44FD9C1917D2E9C1E63F (PDF::Grammar::COS) line 41
  [PDF]   in regex index at /mnt/installed/PDF::Grammar_0.2.6/sources/F1061028B84269AA2ABE44FD9C1917D2E9C1E63F (PDF::Grammar::COS) line 20
  [PDF]   in method load-xref-table at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Reader.rakumod (PDF::IO::Reader) line 524
  [PDF]   in method load-index at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Reader.rakumod (PDF::IO::Reader) line 607
  [PDF]   in method load-cos at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Reader.rakumod (PDF::IO::Reader) line 488
  [PDF]   in method open at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Reader.rakumod (PDF::IO::Reader) line 287
  [PDF]   in method open at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Reader.rakumod (PDF::IO::Reader) line 219
  [PDF]   in block <unit> at t/cos-tie.t line 17
  [PDF] # You planned 48 tests, but ran 1
  [PDF] t/cos-tie.t ............ 
  [PDF] Dubious, test returned 255 (wstat 65280, 0xff00)
  [PDF] Failed 47/48 subtests 
  [PDF] t/cos-type-info.t ...... ok
  [PDF] t/cos-type-objstm.t .... ok
  [PDF] # Failed test 'basic content decode - lives'
  [PDF] # at t/cos-type-xref.t line 25
  [PDF] # This container does not reference a native integer
  [PDF] No such method 'shape' for invocant of type 'Any'
  [PDF]   in block <unit> at t/cos-type-xref.t line 26
  [PDF] # You planned 24 tests, but ran 5
  [PDF] # You failed 1 test of 5
  [PDF] t/cos-type-xref.t ...... 
  [PDF] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF] Failed 20/24 subtests 
  [PDF] t/cos-util.t ........... ok
  [PDF] This container does not reference a native integer
  [PDF]   in method encode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter/ASCII85.rakumod (PDF::IO::Filter::ASCII85) line 48
  [PDF]   in method encode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter/ASCII85.rakumod (PDF::IO::Filter::ASCII85) line 12
  [PDF]   in method encode-item at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter.rakumod (PDF::IO::Filter) line 59
  [PDF]   in method encode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter.rakumod (PDF::IO::Filter) line 48
  [PDF]   in block <unit> at t/filter-ascii85.t line 15
  [PDF] t/filter-ascii85.t ..... 
  [PDF] Dubious, test returned 255 (wstat 65280, 0xff00)
  [PDF] Failed 5/5 subtests 
  [PDF] This container does not reference a native integer
  [PDF]   in method encode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter/ASCIIHex.rakumod (PDF::IO::Filter::ASCIIHex) line 21
  [PDF]   in method encode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter/ASCIIHex.rakumod (PDF::IO::Filter::ASCIIHex) line 14
  [PDF]   in block <unit> at t/filter-asciihex.t line 17
  [PDF] # You planned 10 tests, but ran 1
  [PDF] t/filter-asciihex.t .... 
  [PDF] Dubious, test returned 255 (wstat 65280, 0xff00)
  [PDF] Failed 9/10 subtests 
  [PDF] This container does not reference a native integer
  [PDF]   in method decode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter/Predictors.rakumod (PDF::IO::Filter::Predictors) line 229
  [PDF]   in method decode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter/Flate.rakumod (PDF::IO::Filter::Flate) line 26
  [PDF]   in method decode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter/Flate.rakumod (PDF::IO::Filter::Flate) line 30
  [PDF]   in method decode-item at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter.rakumod (PDF::IO::Filter) line 24
  [PDF]   in method decode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter.rakumod (PDF::IO::Filter) line 13
  [PDF]   in block <unit> at t/filter-flate.t line 48
  [PDF] # You planned 5 tests, but ran 2
  [PDF] t/filter-flate.t ....... 
  [PDF] Dubious, test returned 255 (wstat 65280, 0xff00)
  [PDF] Failed 3/5 subtests 
  [PDF] # Failed test 'basic content decode - lives'
  [PDF] # at t/filter-lzw.t line 28
  [PDF] # This container does not reference a native integer
  [PDF] No such method 'decode' for invocant of type 'Any'
  [PDF]   in block <unit> at t/filter-lzw.t line 29
  [PDF] # You planned 2 tests, but ran 1
  [PDF] # You failed 1 test of 1
  [PDF] t/filter-lzw.t ......... 
  [PDF] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF] Failed 2/2 subtests 
  [PDF] This container does not reference a native integer
  [PDF]   in sub resample at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Util.rakumod (PDF::IO::Util) line 52
  [PDF]   in sub pack-be at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Util.rakumod (PDF::IO::Util) line 42
  [PDF]   in method decode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter/Predictors.rakumod (PDF::IO::Filter::Predictors) line 149
  [PDF]   in block <unit> at t/filter-predictors.t line 40
  [PDF] # You planned 49 tests, but ran 1
  [PDF] t/filter-predictors.t .. 
  [PDF] Dubious, test returned 255 (wstat 65280, 0xff00)
  [PDF] Failed 48/49 subtests 
  [PDF] This container does not reference a native unsigned integer
  [PDF]   in method encode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter/RunLength.rakumod (PDF::IO::Filter::RunLength) line 39
  [PDF]   in method encode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter/RunLength.rakumod (PDF::IO::Filter::RunLength) line 48
  [PDF]   in method encode-item at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter.rakumod (PDF::IO::Filter) line 59
  [PDF]   in method encode at /mnt/data/zef-data/tmp/PDF-0.4.19.tar.gz/PDF-0.4.19/lib/PDF/IO/Filter.rakumod (PDF::IO::Filter) line 48
  [PDF]   in block <unit> at t/filter-runlength.t line 19
  [PDF] # You planned 15 tests, but ran 1
  [PDF] t/filter-runlength.t ... 
  [PDF] Dubious, test returned 255 (wstat 65280, 0xff00)
  [PDF] Failed 14/15 subtests 
  [PDF] # Failed test 'ASCIIHexDecode encoding - lives'
  [PDF] # at t/filter.t line 25
  [PDF] # This container does not reference a native integer
  [PDF] # Failed test 'ASCIIHexDecode decoding - lives'
  [PDF] # at t/filter.t line 30
  [PDF] # Cannot resolve caller decode(PDF::IO::Filter::ASCIIHex:U: Any:U); none of these signatures match:
  [PDF] #     (PDF::IO::Filter::ASCIIHex: Blob $input, |c)
  [PDF] #     (PDF::IO::Filter::ASCIIHex: Str $input, Bool :$eod = Bool::False, *%_ --> PDF::IO::Blob)
  [PDF] # Failed test 'ASCIIHexDecode roundtrip: empty'
  [PDF] # at t/filter.t line 31
  [PDF] # expected: ''
  [PDF] #      got: (Any)
  [PDF] # :input("")
  [PDF] # Failed test 'ASCIIHexDecode encoding - lives'
  [PDF] # at t/filter.t line 25
  [PDF] # This container does not reference a native integer
  [PDF] # Failed test 'ASCIIHexDecode decoding - lives'
  [PDF] # at t/filter.t line 30
  [PDF] # Cannot resolve caller decode(PDF::IO::Filter::ASCIIHex:U: Any:U); none of these signatures match:
  [PDF] #     (PDF::IO::Filter::ASCIIHex: Blob $input, |c)
  [PDF] #     (PDF::IO::Filter::ASCIIHex: Str $input, Bool :$eod = Bool::False, *%_ --> PDF::IO::Blob)
  [PDF] # Failed test 'ASCIIHexDecode roundtrip: latin-chars'
  [PDF] # at t/filter.t line 31
  [PDF] # expected: '
  [PDF] # 
  [PDF] �123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~
                  ��� 00 111 222 333 444 555 666 777 888 999 ::: ;;; <<< === >>> ??? @@@ AAA BBB CCC DDD EEE FFF GGG HHH III JJJ KKK LLL MMM NNN OOO PPP QQQ RRR SSS TTT UUU VVV WWW XXX YYY ZZZ [[[ \\\ ]]] ^^^ ___ ``` aaa bbb ccc ddd eee fff ggg hhh iii jjj kkk lll mmm nnn ooo ppp qqq rrr sss ttt uuu vvv www xxx yyy zzz {{{ ||| }}} ~~~      
                                                  ��� 00 111 222 333 444 555 666 777 888 999 ::: ;;; <<< === >>> ??? @@@ AAA BBB CCC DDD EEE FFF GGG HHH III JJJ KKK LLL MMM NNN OOO PPP QQQ RRR SSS TTT UUU VVV WWW XXX YYY ZZZ [[[ \\\ ]]] ^^^ ___ ``` aaa bbb ccc ddd eee fff ggg hhh iii jjj kkk lll mmm nnn ooo ppp qqq rrr sss ttt uuu vvv www xxx yyy zzz {{{ ||| }}} ~~~      
                                                �123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~
             ��� 00 111 222 333 444 555 666 777 888 999 ::: ;;; <<< === >>> ??? @@@ AAA BBB CCC DDD EEE FFF GGG HHH III JJJ KKK LLL MMM NNN OOO PPP QQQ RRR SSS TTT UUU VVV WWW XXX YYY ZZZ [[[ \\\ ]]] ^^^ ___ ``` aaa bbb ccc ddd eee fff ggg hhh iii jjj kkk lll mmm nnn ooo ppp qqq rrr sss ttt uuu vvv www xxx yyy zzz {{{ ||| }}} ~~~      
                                                  ��� 00 111 222 333 444 555 666 777 888 999 ::: ;;; <<< === >>> ??? @@@ AAA BBB CCC DDD EEE FFF GGG HHH III JJJ KKK LLL MMM NNN OOO PPP QQQ RRR SSS TTT UUU VVV WWW XXX YYY ZZZ [[[ \\\ ]]] ^^^ ___ ``` aaa bbb ccc ddd eee fff ggg hhh iii jjj kkk lll mmm nnn ooo ppp qqq rrr sss ttt uuu vvv www xxx yyy zzz {{{ ||| }}} ~~~      
                                                �123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~
             ��� 00 111 222 333 444 555 666 777 888 999 ::: ;;; <<< === >>> ??? @@@ AAA BBB CCC DDD EEE FFF GGG HHH III JJJ KKK LLL MMM NNN OOO PPP QQQ RRR SSS TTT UUU VVV WWW XXX YYY ZZZ [[[ \\\ ]]] ^^^ ___ ``` aaa bbb ccc ddd eee fff ggg hhh iii jjj kkk lll mmm nnn ooo ppp qqq rrr sss ttt uuu vvv www xxx yyy zzz {{{ ||| }}} ~~~      
                                                  ��� 00 111 222 333 444 555 666 777 888 999 ::: ;;; <<< === >>> ??? @@@ AAA BBB CCC DDD EEE FFF GGG HHH III JJJ KKK LLL MMM NNN OOO PPP QQQ RRR SSS TTT UUU VVV WWW XXX YYY ZZZ [[[ \\\ ]]] ^^^ ___ ``` aaa bbb ccc ddd eee fff ggg hhh iii jjj kkk lll mmm nnn ooo ppp qqq rrr sss ttt uuu vvv www xxx yyy zzz {{{ ||| }}} ~~~      
                                                ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader::CSS_0.0.1/sources/19016340E88CE614A25096792D1A17EDFE17A05A (PDF::Font::Loader::CSS)               
  ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2

  at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11

  at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5

  at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6

  at /mnt/installed/PDF::Font::Loader::CSS_0.0.1/sources/19016340E88CE614A25096792D1A17EDFE17A05A (PDF::Font::Loader::CSS):1

  ===> Found: PDF::Font::Loader::CSS:ver<0.0.1>:auth<zef:dwarring> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: PDF::Font::Loader::CSS:ver<0.0.1>:auth<zef:dwarring> to /mnt/data/zef-data/tmp/1643573846.815018.3882.8017737897303/cac2fa07550d5e0360360821bfc2b4b685bc5ead.tar.gz
  ===> Extraction [OK]: PDF::Font::Loader::CSS to /mnt/data/zef-data/tmp/cac2fa07550d5e0360360821bfc2b4b685bc5ead.tar.gz
  ===> Testing: PDF::Font::Loader::CSS:ver<0.0.1>:auth<zef:dwarring>
  [PDF::Font::Loader::CSS] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/cac2fa07550d5e0360360821bfc2b4b685bc5ead.tar.gz/dist/t/01basic.t
  [PDF::Font::Loader::CSS] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/cac2fa07550d5e0360360821bfc2b4b685bc5ead.tar.gz/dist/lib/PDF/Font/Loader/CSS.rakumod (PDF::Font::Loader::CSS)
  [PDF::Font::Loader::CSS] ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  [PDF::Font::Loader::CSS] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  [PDF::Font::Loader::CSS] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  [PDF::Font::Loader::CSS] ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  [PDF::Font::Loader::CSS] Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  [PDF::Font::Loader::CSS] at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2
  [PDF::Font::Loader::CSS] at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11
  [PDF::Font::Loader::CSS] at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5
  [PDF::Font::Loader::CSS] at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6
  [PDF::Font::Loader::CSS] at /mnt/data/zef-data/tmp/cac2fa07550d5e0360360821bfc2b4b685bc5ead.tar.gz/dist/lib/PDF/Font/Loader/CSS.rakumod (PDF::Font::Loader::CSS):1
  [PDF::Font::Loader::CSS] at /mnt/data/zef-data/tmp/cac2fa07550d5e0360360821bfc2b4b685bc5ead.tar.gz/dist/t/01basic.t:4
  [PDF::Font::Loader::CSS] t/01basic.t .. 
  [PDF::Font::Loader::CSS] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Font::Loader::CSS] No subtests run 
  [PDF::Font::Loader::CSS] Test Summary Report
  [PDF::Font::Loader::CSS] -------------------
  [PDF::Font::Loader::CSS] t/01basic.t (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Font::Loader::CSS]   Non-zero exit status: 1
  [PDF::Font::Loader::CSS]   Parse errors: No plan found in TAP output
  [PDF::Font::Loader::CSS] Files=1, Tests=0,  4 wallclock secs ( 0.01 usr  0.00 sys +  5.98 cusr  0.35 csys =  6.34 CPU)
  [PDF::Font::Loader::CSS] Result: FAIL
  ===> Testing [FAIL]: PDF::Font::Loader::CSS:ver<0.0.1>:auth<zef:dwarring>
  [PDF::Font::Loader::CSS] Failed to get passing tests, but continuing with --force-test
  ===> Installing: PDF::Font::Loader::CSS:ver<0.0.1>:auth<zef:dwarring>
  ===> Install [FAIL] for PDF::Font::Loader::CSS:ver<0.0.1>:auth<zef:dwarring>: ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader::CSS_0.0.1/sources/19016340E88CE614A25096792D1A17EDFE17A05A (PDF::Font::Loader::CSS)
  ===SORRY!=== Error while compiling /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face)
  ===SORRY!=== Error while compiling /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap)
  Invalid Font::FreeType::BitMap.BUILDALL plan: 24
  at /mnt/installed/Font::FreeType_0.3.8/sources/C87CC8DBACCC7B214510A1273F1E7A16F9054A28 (Font::FreeType::BitMap):2

  at /mnt/installed/Font::FreeType_0.3.8/sources/821102ABC92580994D2F1D5F6EBF340AF20FD18D (Font::FreeType::Face):11

  at /mnt/installed/Font::FreeType_0.3.8/sources/63D1431D008DB5F50F9015524F0D8B8A27B3CF56 (Font::FreeType):5

  at /mnt/installed/PDF::Font::Loader_0.6.0/sources/D7B7591BAA0A85ECD5841002F2361BE5FE782923 (PDF::Font::Loader):6

  at /mnt/installed/PDF::Font::Loader::CSS_0.0.1/sources/19016340E88CE614A25096792D1A17EDFE17A05A (PDF::Font::Loader::CSS):1


  ```
  </details>
* [ ] [PDF::Grammar](https://modules.raku.org/dist/PDF::Grammar) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: PDF::Grammar
  ===> Found: PDF::Grammar:ver<0.2.6>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: PDF::Grammar:ver<0.2.6>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643559732.214902.2316.5668613831112/PDF-Grammar-0.2.6.tar.gz
  ===> Extraction [OK]: PDF::Grammar to /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz
  ===> Testing: PDF::Grammar:ver<0.2.6>:auth<cpan:WARRINGD>
  [PDF::Grammar] t/00objects.t ....... ok
  [PDF::Grammar] t/content-ops.t ..... ok
  [PDF::Grammar] t/content-parse.t ... ok
  [PDF::Grammar] t/fdf-parse.t ....... ok
  [PDF::Grammar] t/function-parse.t .. ok
  [PDF::Grammar] t/pdf-components.t .. ok
  [PDF::Grammar] t/pdf-objects.t ..... ok
  [PDF::Grammar] # loading t/helloworld.pdf (set $TEST_PDF to override)
  [PDF::Grammar] t/pdf-parsefile.t ... ok
  [PDF::Grammar] t/pdf-regex.t ....... ok
  [PDF::Grammar] All tests successful.
  [PDF::Grammar] Files=9, Tests=602, 34 wallclock secs ( 0.12 usr  0.03 sys + 33.99 cusr  2.08 csys = 36.22 CPU)
  [PDF::Grammar] Result: PASS
  ===> Testing [OK] for PDF::Grammar:ver<0.2.6>:auth<cpan:WARRINGD>
  ===> Installing: PDF::Grammar:ver<0.2.6>:auth<cpan:WARRINGD>
  ===> Install [OK] for PDF::Grammar:ver<0.2.6>:auth<cpan:WARRINGD>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: PDF::Grammar
  ===> Found: PDF::Grammar:ver<0.2.6>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: PDF::Grammar:ver<0.2.6>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643559601.203130.2139.477917008973/PDF-Grammar-0.2.6.tar.gz
  ===> Extraction [OK]: PDF::Grammar to /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz
  ===> Testing: PDF::Grammar:ver<0.2.6>:auth<cpan:WARRINGD>
  [PDF::Grammar] t/00objects.t ....... ok
  [PDF::Grammar] t/content-ops.t ..... ok
  [PDF::Grammar] t/content-parse.t ... ok
  [PDF::Grammar] t/fdf-parse.t ....... ok
  [PDF::Grammar] t/function-parse.t .. ok
  [PDF::Grammar] This container does not reference a native integer
  [PDF::Grammar]   in method xref-section at /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz/PDF-Grammar-0.2.6/lib/PDF/Grammar/COS/Actions.rakumod (PDF::Grammar::COS::Actions) line 107
  [PDF::Grammar]   in regex xref-section at /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz/PDF-Grammar-0.2.6/lib/PDF/Grammar/COS.rakumod (PDF::Grammar::COS) line 42
  [PDF::Grammar]   in regex xref at /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz/PDF-Grammar-0.2.6/lib/PDF/Grammar/COS.rakumod (PDF::Grammar::COS) line 41
  [PDF::Grammar]   in regex index at /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz/PDF-Grammar-0.2.6/lib/PDF/Grammar/COS.rakumod (PDF::Grammar::COS) line 20
  [PDF::Grammar]   in regex body at /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz/PDF-Grammar-0.2.6/lib/PDF/Grammar/COS.rakumod (PDF::Grammar::COS) line 18
  [PDF::Grammar]   in regex cos at /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz/PDF-Grammar-0.2.6/lib/PDF/Grammar/COS.rakumod (PDF::Grammar::COS) line 9
  [PDF::Grammar]   in regex TOP at /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz/PDF-Grammar-0.2.6/lib/PDF/Grammar/COS.rakumod (PDF::Grammar::COS) line 8
  [PDF::Grammar]   in block <unit> at t/pdf-components.t line 139
  [PDF::Grammar] t/pdf-components.t .. 
  [PDF::Grammar] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Grammar] All 8 subtests passed 
  [PDF::Grammar] This container does not reference a native integer
  [PDF::Grammar]   in method xref-section at /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz/PDF-Grammar-0.2.6/lib/PDF/Grammar/COS/Actions.rakumod (PDF::Grammar::COS::Actions) line 107
  [PDF::Grammar]   in regex xref-section at /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz/PDF-Grammar-0.2.6/lib/PDF/Grammar/COS.rakumod (PDF::Grammar::COS) line 42
  [PDF::Grammar]   in regex xref at /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz/PDF-Grammar-0.2.6/lib/PDF/Grammar/COS.rakumod (PDF::Grammar::COS) line 41
  [PDF::Grammar]   in sub parse-tests at /mnt/data/zef-data/tmp/PDF-Grammar-0.2.6.tar.gz/PDF-Grammar-0.2.6/lib/PDF/Grammar/Test.rakumod (PDF::Grammar::Test) line 46
  [PDF::Grammar]   in block <unit> at t/pdf-objects.t line 190
  [PDF::Grammar] t/pdf-objects.t ..... 
  [PDF::Grammar] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Grammar] All 16 subtests passed 
  [PDF::Grammar] # loading t/helloworld.pdf (set $TEST_PDF to override)
  [PDF::Grammar] t/pdf-parsefile.t ... ok
  [PDF::Grammar] t/pdf-regex.t ....... ok
  [PDF::Grammar] Test Summary Report
  [PDF::Grammar] -------------------
  [PDF::Grammar] t/pdf-components.t (Wstat: 256 Tests: 8 Failed: 0)
  [PDF::Grammar]   Non-zero exit status: 1
  [PDF::Grammar]   Parse errors: No plan found in TAP output
  [PDF::Grammar] t/pdf-objects.t   (Wstat: 256 Tests: 16 Failed: 0)
  [PDF::Grammar]   Non-zero exit status: 1
  [PDF::Grammar]   Parse errors: No plan found in TAP output
  [PDF::Grammar] Files=9, Tests=557, 30 wallclock secs ( 0.14 usr  0.01 sys + 29.95 cusr  1.44 csys = 31.54 CPU)
  [PDF::Grammar] Result: FAIL
  ===> Testing [FAIL]: PDF::Grammar:ver<0.2.6>:auth<cpan:WARRINGD>
  [PDF::Grammar] Failed to get passing tests, but continuing with --force-test
  ===> Installing: PDF::Grammar:ver<0.2.6>:auth<cpan:WARRINGD>
  ===> Install [OK] for PDF::Grammar:ver<0.2.6>:auth<cpan:WARRINGD>

  ```
  </details>
* [ ] [PDF::Lite](https://modules.raku.org/dist/PDF::Lite) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: PDF::Lite
  ===> Found: PDF::Lite:ver<0.0.9>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: PDF::Lite:ver<0.0.9>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643568968.725268.2228.2588458581486/PDF-Lite-0.0.9.tar.gz
  ===> Extraction [OK]: PDF::Lite to /mnt/data/zef-data/tmp/PDF-Lite-0.0.9.tar.gz
  ===> Testing: PDF::Lite:ver<0.0.9>:auth<cpan:WARRINGD>
  [PDF::Lite] text height: 52.8
  [PDF::Lite] t/00-readme.t .... ok
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] WARNING: unhandled Failure detected in DESTROY. If you meant to ignore it, you can mark it as handled by calling .Bool, .so, .not, or .defined methods. The Failure was:
  [PDF::Lite] No such symbol 'PDF::Lite'
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 649
  [PDF::Lite]   in block  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 647
  [PDF::Lite]   in any  at /tmp/whateverable/rakudo-moar/951af2c2e0806038ff28a25a05ee2389d1283693/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 642
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 47
  [PDF::Lite] t/01-pdf-lite.t .. ok
  [PDF::Lite] t/html-canvas.t .. ok
  [PDF::Lite] All tests successful.
  [PDF::Lite] Files=3, Tests=19, 86 wallclock secs ( 0.03 usr  0.01 sys + 123.97 cusr  7.39 csys = 131.40 CPU)
  [PDF::Lite] Result: PASS
  ===> Testing [OK] for PDF::Lite:ver<0.0.9>:auth<cpan:WARRINGD>
  ===> Installing: PDF::Lite:ver<0.0.9>:auth<cpan:WARRINGD>
  ===> Install [OK] for PDF::Lite:ver<0.0.9>:auth<cpan:WARRINGD>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: PDF::Lite
  ===> Found: PDF::Lite:ver<0.0.9>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: PDF::Lite:ver<0.0.9>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643568925.724642.1397.120654008439/PDF-Lite-0.0.9.tar.gz
  ===> Extraction [OK]: PDF::Lite to /mnt/data/zef-data/tmp/PDF-Lite-0.0.9.tar.gz
  ===> Testing: PDF::Lite:ver<0.0.9>:auth<cpan:WARRINGD>
  [PDF::Lite] # Failed test 'code sample'
  [PDF::Lite] # at t/00-readme.t line 19
  [PDF::Lite] # This container does not reference a native integer
  [PDF::Lite] use v6;
  [PDF::Lite] use PDF::Lite;
  [PDF::Lite] my PDF::Lite $pdf .= new;
  [PDF::Lite] $pdf.media-box = 'Letter';
  [PDF::Lite] my PDF::Lite::Page $page = $pdf.add-page;
  [PDF::Lite] constant X-Margin = 10;
  [PDF::Lite] constant Padding = 10;
  [PDF::Lite] $page.graphics: {
  [PDF::Lite]     enum <x0 y0 x1 y1>;
  [PDF::Lite]     my $font = .core-font( :family<Helvetica>, :weight<bold>, :style<italic> );
  [PDF::Lite]     my @position = [10, 10];
  [PDF::Lite]     my @box = .say: "Hello World", :@position, :$font;
  [PDF::Lite]     my PDF::Lite::XObject $img = .load-image: "t/images/lightbulb.gif";
  [PDF::Lite]     .do: $img, :position[@box[x1] + Padding, 10];
  [PDF::Lite] }
  [PDF::Lite] given $pdf.Info //= {} {
  [PDF::Lite]     .CreationDate = DateTime.new( :year(2015), :month(12), :day(25) );
  [PDF::Lite] }
  [PDF::Lite] $pdf.save-as: "examples/hello-world.pdf";
  [PDF::Lite] text height: 52.8
  [PDF::Lite] # Failed test 'code sample'
  [PDF::Lite] # at t/00-readme.t line 19
  [PDF::Lite] # MultiDimArray: bindpos expected uint register
  [PDF::Lite] use PDF::Lite;
  [PDF::Lite] enum <x0 y0 x1 y1>;
  [PDF::Lite] my PDF::Lite $pdf .= new;
  [PDF::Lite] $pdf.media-box = [0, 0, 500, 150];
  [PDF::Lite] my PDF::Lite::Page $page = $pdf.add-page;
  [PDF::Lite] my $font = $page.core-font( :family<Helvetica> );
  [PDF::Lite] $page.text: -> $txt {
  [PDF::Lite]     my $width := 200;
  [PDF::Lite]     my $text = q:to"--END--";
  [PDF::Lite]     Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt
  [PDF::Lite]     ut labore et dolore magna aliqua.
  [PDF::Lite]     --END--
  [PDF::Lite]             
  [PDF::Lite]     $txt.font = $font, 12;
  [PDF::Lite]     # output text with left, top corner at (20, 100)
  [PDF::Lite]     my @box = $txt.say: $text, :$width, :position[:left(20), :top(100)];
  [PDF::Lite]     note "text height: {@box[y1] - @box[y0]}";
  [PDF::Lite]     # output kerned paragraph, flow from right to left, right, top edge at (450, 100)
  [PDF::Lite]     $txt.say( $text, :$width, :height(150), :align<right>, :kern, :position[450, 100] );
  [PDF::Lite]     # add another line of text, flowing on to the next line
  [PDF::Lite]     $txt.font = $page.core-font( :family<Helvetica>, :weight<bold> ), 12;
  [PDF::Lite]     $txt.say( "But wait, there's more!!", :align<right>, :kern );
  [PDF::Lite] }
  [PDF::Lite] $pdf.save-as: "examples/sample-text.pdf";
  [PDF::Lite] # Failed test 'code sample'
  [PDF::Lite] # at t/00-readme.t line 19
  [PDF::Lite] # MultiDimArray: bindpos expected uint register
  [PDF::Lite] use PDF::Lite;
  [PDF::Lite] my PDF::Lite $pdf .= new;
  [PDF::Lite] $pdf.media-box = [0, 0, 450, 250];
  [PDF::Lite] my PDF::Lite::Page $page = $pdf.add-page;
  [PDF::Lite] $page.graphics: -> $gfx {
  [PDF::Lite]     my PDF::Lite::XObject $img = $gfx.load-image("t/images/snoopy-happy-dance.jpg");
  [PDF::Lite]     $gfx.do($img, 50, 40, :width(150) );
  [PDF::Lite]     # displays the image again, semi-transparently with translation, rotation and scaling
  [PDF::Lite]     $gfx.transform( :translate[180, 100]);
  [PDF::Lite]     $gfx.transform( :rotate(-.5), :scale(.75) );
  [PDF::Lite]     $gfx.FillAlpha = 0.5;
  [PDF::Lite]     $gfx.do($img, :width(150) );
  [PDF::Lite] }
  [PDF::Lite] $pdf.save-as: "examples/sample-image.pdf";
  [PDF::Lite] # Failed test 'code sample'
  [PDF::Lite] # at t/00-readme.t line 19
  [PDF::Lite] # MultiDimArray: bindpos expected uint register
  [PDF::Lite] use PDF::Lite;
  [PDF::Lite] use PDF::Content::Color :rgb;
  [PDF::Lite] my PDF::Lite $pdf .= new;
  [PDF::Lite] $pdf.media-box = [0, 0, 400, 120];
  [PDF::Lite] my PDF::Lite::Page $page = $pdf.add-page;
  [PDF::Lite] $page.graphics: {
  [PDF::Lite]     $page.text: {
  [PDF::Lite] 	.text-position = [20, 70];
  [PDF::Lite] 	.font = [ .core-font('ZapfDingbats'), 24];
  [PDF::Lite] 	.WordSpacing = 16;
  [PDF::Lite] 	.print("♠ ♣\c[NO-BREAK SPACE]");
  [PDF::Lite] 	.FillColor = rgb(1, .3, .3);  # reddish
  [PDF::Lite] 	.say("♦ ♥");
  [PDF::Lite]     }
  [PDF::Lite]     # Display outline, slanted text
  [PDF::Lite]     my $header-font = $page.core-font( :family<Helvetica>, :weight<bold> );
  [PDF::Lite]     $page.text: {
  [PDF::Lite] 	 use PDF::Content::Ops :TextMode;
  [PDF::Lite] 	.font = ( $header-font, 18);
  [PDF::Lite] 	.TextRender = TextMode::FillOutlineText;
  [PDF::Lite] 	.LineWidth = .5;
  [PDF::Lite]         .text-transform( :skew[0, -6], :translate[10, 30] );
  [PDF::Lite] 	.FillColor = rgb(.6, .7, .9);
  [PDF::Lite] 	.print('Outline Slanted Text @(10,30)');
  [PDF::Lite]     }
  [PDF::Lite] }
  [PDF::Lite] $pdf.save-as: "examples/text-effects.pdf";
  [PDF::Lite] # Failed test 'code sample'
  [PDF::Lite] # at t/00-readme.t line 19
  [PDF::Lite] # This container does not reference a native integer
  [PDF::Lite] use PDF::Lite;
  [PDF::Lite] use PDF::Content::Color :rgb;
  [PDF::Lite] my PDF::Lite $pdf .= new;
  [PDF::Lite] $pdf.media-box = [0, 0, 400, 120];
  [PDF::Lite] my PDF::Lite::Page $page = $pdf.add-page;
  [PDF::Lite] $page.graphics: {
  [PDF::Lite]     my $font = .core-font( :family<Helvetica> );
  [PDF::Lite]     my PDF::Lite::XObject $form = .xobject-form(:BBox[0, 0, 95, 25]);
  [PDF::Lite]     $form.graphics: {
  [PDF::Lite]         # Set a background color
  [PDF::Lite]         .FillColor = rgb(.8, .9, .9);
  [PDF::Lite]         .Rectangle: |$form<BBox>;
  [PDF::Lite]         .paint: :fill;
  [PDF::Lite]         .font = $font;
  [PDF::Lite]         .FillColor = rgb(1, .3, .3);  # reddish
  [PDF::Lite]         .say("Simple Form", :position[2, 5]);
  [PDF::Lite]     }
  [PDF::Lite]      # display a simple form a couple of times
  [PDF::Lite]     .do($form, 10, 10);
  [PDF::Lite]     .transform: :translate(10,40), :rotate(.1), :scale(.75);
  [PDF::Lite]     .do($form, 10, 10);
  [PDF::Lite] }
  [PDF::Lite] $page.graphics: {
  [PDF::Lite]     my PDF::Lite::Tiling-Pattern $pattern = .tiling-pattern(:BBox[0, 0, 25, 25], );
  [PDF::Lite]     $pattern.graphics: {
  [PDF::Lite]         # Set a background color
  [PDF::Lite]         .FillColor = rgb(.8, .8, .9);
  [PDF::Lite]         .Rectangle: |$pattern<BBox>;
  [PDF::Lite]         .paint: :fill;
  [PDF::Lite]         # Display an image
  [PDF::Lite]         my PDF::Lite::XObject $img = .load-image("t/images/lightbulb.gif");
  [PDF::Lite]         .do($img, 6, 2 );
  [PDF::Lite]     }
  [PDF::Lite]     # fill a rectangle using this pattern
  [PDF::Lite]     .FillColor = .use-pattern($pattern);
  [PDF::Lite]     .Rectangle(125, 10, 200, 100);
  [PDF::Lite]     .paint: :stroke, :fill;
  [PDF::Lite] }
  [PDF::Lite] $pdf.save-as: "examples/forms-and-patterns.pdf";
  [PDF::Lite] # Failed test 'code sample'
  [PDF::Lite] # at t/00-readme.t line 19
  [PDF::Lite] # This container does not reference a native integer
  [PDF::Lite] use PDF::Lite;
  [PDF::Lite] my $pdf-with-images = PDF::Lite.open: "t/images.pdf";
  [PDF::Lite] my $pdf-with-text = PDF::Lite.open: "examples/sample-text.pdf";
  [PDF::Lite] my PDF::Lite $new-doc .= new;
  [PDF::Lite] $new-doc.media-box = [0, 0, 500, 400];
  [PDF::Lite] # add a page; layup imported pages and images
  [PDF::Lite] my PDF::Lite::Page $page = $new-doc.add-page;
  [PDF::Lite] my PDF::Lite::XObject $xobj-image = $pdf-with-images.page(1).images[6];
  [PDF::Lite] my PDF::Lite::XObject $xobj-with-text = $pdf-with-text.page(1).to-xobject;
  [PDF::Lite] my PDF::Lite::XObject $xobj-with-images = $pdf-with-images.page(1).to-xobject;
  [PDF::Lite] $page.graphics: {
  [PDF::Lite]     # scale up an image; use it as a semi-transparent background
  [PDF::Lite]     .FillAlpha = 0.5; 
  [PDF::Lite]     .do($xobj-image, 0, 0, :width(500), :height(400) );
  [PDF::Lite]     };
  [PDF::Lite] $page.graphics: {
  [PDF::Lite]     # overlay pages; scale these down
  [PDF::Lite]     .do($xobj-with-text, 20, 100, :width(300) );
  [PDF::Lite]     .do($xobj-with-images, 300, 100, :width(200) );
  [PDF::Lite] }
  [PDF::Lite] # copy whole pages from a document
  [PDF::Lite] for 1 .. $pdf-with-text.page-count -> $page-no {
  [PDF::Lite]     $new-doc.add-page: $pdf-with-text.page($page-no);
  [PDF::Lite] }
  [PDF::Lite] $new-doc.save-as: "examples/reuse.pdf";
  [PDF::Lite] # Failed test 'code sample'
  [PDF::Lite] # at t/00-readme.t line 19
  [PDF::Lite] # This container does not reference a native integer
  [PDF::Lite] use PDF::Lite;
  [PDF::Lite] my $pdf = PDF::Lite.open: "t/images.pdf";
  [PDF::Lite] for 1 ... $pdf.page-count -> $page-no {
  [PDF::Lite]     say "page: $page-no";
  [PDF::Lite]     my PDF::Lite::Page $page = $pdf.page: $page-no;
  [PDF::Lite]     # get all X-Objects (images and forms) on the page
  [PDF::Lite]     my PDF::Lite::XObject %object = $page.resources('XObject');
  [PDF::Lite]     # also report on images embedded in the page content
  [PDF::Lite]     my $k = "(inline-0)";
  [PDF::Lite]     %object{++$k} = $_
  [PDF::Lite]         for $page.gfx.inline-images;
  [PDF::Lite]     for %object.keys -> $key {
  [PDF::Lite]         my $xobject = %object{$key};
  [PDF::Lite]         my $subtype = $xobject<Subtype>;
  [PDF::Lite]         my $size = $xobject.encoded.codes;
  [PDF::Lite]         say "\t$key: $subtype {$xobject.width}x{$xobject.height} $size bytes"
  [PDF::Lite]     }
  [PDF::Lite] }
  [PDF::Lite] # Failed test 'code sample'
  [PDF::Lite] # at t/00-readme.t line 19
  [PDF::Lite] # Earlier failures:
  [PDF::Lite] #  (HANDLED) Failed to open file /mnt/data/zef-data/tmp/PDF-Lite-0.0.9.tar.gz/PDF-Lite-0.0.9/examples/hello-world.pdf: No such file or directory
  [PDF::Lite] #   in method COERCE at /mnt/installed/PDF_0.4.19/sources/DBB4B6D35D6B2E4D5233A1D9A50FF1401EDBF558 (PDF::IO) line 19
  [PDF::Lite] #   in method open at /mnt/installed/PDF_0.4.19/sources/DF45D51A04102C4C1FBDA463F16BE6715C43876E (PDF::IO::Reader) line 285
  [PDF::Lite] #   in method open at /mnt/installed/PDF_0.4.19/sources/DF45D51A04102C4C1FBDA463F16BE6715C43876E (PDF::IO::Reader) line 219
  [PDF::Lite] #   in method open at /mnt/installed/PDF_0.4.19/sources/5A1BB8B3385735F4A617AB88ABF2200992734AC1 (PDF) line 63
  [PDF::Lite] #   in method open at /mnt/data/zef-data/tmp/PDF-Lite-0.0.9.tar.gz/PDF-Lite-0.0.9/lib/PDF/Lite.rakumod (PDF::Lite) line 121
  [PDF::Lite] #   in block <unit> at EVAL_48 line 2
  [PDF::Lite] #   in block  at t/00-readme.t line 19
  [PDF::Lite] #   in block  at t/00-readme.t line 14
  [PDF::Lite] #   in block <unit> at t/00-readme.t line 11
  [PDF::Lite] # 
  [PDF::Lite] # Final error:
  [PDF::Lite] #  Cannot resolve caller COERCE((IO): Failure); none of these signatures match:
  [PDF::Lite] #     (PDF::IO: PDF::IO $value, :$path, *%_)
  [PDF::Lite] #     (PDF::IO: IO::Path $value, |c)
  [PDF::Lite] #     (PDF::IO: IO::Handle:D $_, |c)
  [PDF::Lite] #     (PDF::IO: Str:D $_ where { ... }, |c)
  [PDF::Lite] #     (PDF::IO: Blob $_, |c)
  [PDF::Lite] use PDF::Lite;
  [PDF::Lite] my $pdf = PDF::Lite.open: "examples/hello-world.pdf";
  [PDF::Lite] say $pdf.page(1).gfx.ops;
  [PDF::Lite] # Failed test 'code sample'
  [PDF::Lite] # at t/00-readme.t line 19
  [PDF::Lite] # Earlier failures:
  [PDF::Lite] #  (HANDLED) Failed to open file /mnt/data/zef-data/tmp/PDF-Lite-0.0.9.tar.gz/PDF-Lite-0.0.9/examples/hello-world.pdf: No such file or directory
  [PDF::Lite] #   in method COERCE at /mnt/installed/PDF_0.4.19/sources/DBB4B6D35D6B2E4D5233A1D9A50FF1401EDBF558 (PDF::IO) line 19
  [PDF::Lite] #   in method open at /mnt/installed/PDF_0.4.19/sources/DF45D51A04102C4C1FBDA463F16BE6715C43876E (PDF::IO::Reader) line 285
  [PDF::Lite] #   in method open at /mnt/installed/PDF_0.4.19/sources/DF45D51A04102C4C1FBDA463F16BE6715C43876E (PDF::IO::Reader) line 219
  [PDF::Lite] #   in method open at /mnt/installed/PDF_0.4.19/sources/5A1BB8B3385735F4A617AB88ABF2200992734AC1 (PDF) line 63
  [PDF::Lite] #   in method open at /mnt/data/zef-data/tmp/PDF-Lite-0.0.9.tar.gz/PDF-Lite-0.0.9/lib/PDF/Lite.rakumod (PDF::Lite) line 121
  [PDF::Lite] #   in block <unit> at EVAL_50 line 3
  [PDF::Lite] #   in block  at t/00-readme.t line 19
  [PDF::Lite] #   in block  at t/00-readme.t line 14
  [PDF::Lite] #   in block <unit> at t/00-readme.t line 11
  [PDF::Lite] # 
  [PDF::Lite] # Final error:
  [PDF::Lite] #  Cannot resolve caller COERCE((IO): Failure); none of these signatures match:
  [PDF::Lite] #     (PDF::IO: PDF::IO $value, :$path, *%_)
  [PDF::Lite] #     (PDF::IO: IO::Path $value, |c)
  [PDF::Lite] #     (PDF::IO: IO::Handle:D $_, |c)
  [PDF::Lite] #     (PDF::IO: Str:D $_ where { ... }, |c)
  [PDF::Lite] #     (PDF::IO: Blob $_, |c)
  [PDF::Lite] use PDF::Lite;
  [PDF::Lite] use PDF::Content::Ops :OpCode;
  [PDF::Lite] my PDF::Lite $pdf .= open: "examples/hello-world.pdf";
  [PDF::Lite] my &callback = -> $op, *@args {
  [PDF::Lite]    given $op {
  [PDF::Lite]        when SetTextMatrix {
  [PDF::Lite]            say "text matrix set to: {$*gfx.TextMatrix}";
  [PDF::Lite]        }
  [PDF::Lite]    }
  [PDF::Lite] }
  [PDF::Lite] my $gfx = $pdf.page(1).render(:&callback);
  [PDF::Lite] # text matrix set to: 1 0 0 1 10 10
  [PDF::Lite] # You failed 9 tests of 11
  [PDF::Lite] t/00-readme.t .... 
  [PDF::Lite] Dubious, test returned 9 (wstat 2304, 0x900)
  [PDF::Lite] Failed 9/11 subtests 
  [PDF::Lite] This container does not reference a native integer
  [PDF::Lite]   in method decompress at /mnt/installed/PDF::Content_0.5.16/sources/CE1DB3DB4FD73DE27055E102CD02AEB822DA5456 (PDF::Content::Image::GIF) line 78
  [PDF::Lite]   in block  at /mnt/installed/PDF::Content_0.5.16/sources/CE1DB3DB4FD73DE27055E102CD02AEB822DA5456 (PDF::Content::Image::GIF) line 142
  [PDF::Lite]   in method read at /mnt/installed/PDF::Content_0.5.16/sources/CE1DB3DB4FD73DE27055E102CD02AEB822DA5456 (PDF::Content::Image::GIF) line 121
  [PDF::Lite]   in method open at /mnt/installed/PDF::Content_0.5.16/sources/0E37C96DAAE101ED027C7C5AB9AA727DFE6E50A9 (PDF::Content::XObject) line 20
  [PDF::Lite]   in method load-image at /mnt/installed/PDF::Content_0.5.16/sources/C730BC5EB8E98CA9DFDCAFFA6FFD5A943CC29CF3 (PDF::Content) line 103
  [PDF::Lite]   in block <unit> at t/01-pdf-lite.t line 20
  [PDF::Lite] t/01-pdf-lite.t .. 
  [PDF::Lite] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Lite] No subtests run 
  [PDF::Lite] t/html-canvas.t .. ok
  [PDF::Lite] Test Summary Report
  [PDF::Lite] -------------------
  [PDF::Lite] t/00-readme.t  (Wstat: 2304 Tests: 11 Failed: 9)
  [PDF::Lite]   Failed tests:  1-7, 9, 11
  [PDF::Lite]   Non-zero exit status: 9
  [PDF::Lite] t/01-pdf-lite.t (Wstat: 256 Tests: 0 Failed: 0)
  [PDF::Lite]   Non-zero exit status: 1
  [PDF::Lite]   Parse errors: No plan found in TAP output
  [PDF::Lite] Files=3, Tests=13,  7 wallclock secs ( 0.02 usr  0.01 sys + 10.29 cusr  0.41 csys = 10.73 CPU)
  [PDF::Lite] Result: FAIL
  ===> Testing [FAIL]: PDF::Lite:ver<0.0.9>:auth<cpan:WARRINGD>
  [PDF::Lite] Failed to get passing tests, but continuing with --force-test
  ===> Installing: PDF::Lite:ver<0.0.9>:auth<cpan:WARRINGD>
  ===> Install [OK] for PDF::Lite:ver<0.0.9>:auth<cpan:WARRINGD>

  ```
  </details>
* [ ] [PDF::Tags](https://modules.raku.org/dist/PDF::Tags) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: PDF::Tags
  ===> Found: PDF::Tags:ver<0.0.13>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: PDF::Tags:ver<0.0.13>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643569926.742387.3885.812643529977/PDF-Tags-0.0.13.tar.gz
  ===> Extraction [OK]: PDF::Tags to /mnt/data/zef-data/tmp/PDF-Tags-0.0.13.tar.gz
  ===> Testing: PDF::Tags:ver<0.0.13>:auth<cpan:WARRINGD>
  [PDF::Tags] t/actual-text.t .. ok
  [PDF::Tags] t/copy-tree.t .... ok
  [PDF::Tags] t/style.t ........ ok
  [PDF::Tags] t/write-tags.t ... ok
  [PDF::Tags] All tests successful.
  [PDF::Tags] Files=4, Tests=34, 150 wallclock secs ( 0.02 usr  0.01 sys + 212.27 cusr 15.15 csys = 227.45 CPU)
  [PDF::Tags] Result: PASS
  ===> Testing [OK] for PDF::Tags:ver<0.0.13>:auth<cpan:WARRINGD>
  ===> Installing: PDF::Tags:ver<0.0.13>:auth<cpan:WARRINGD>
  ===> Install [OK] for PDF::Tags:ver<0.0.13>:auth<cpan:WARRINGD>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: PDF::Tags
  ===> Found: PDF::Tags:ver<0.0.13>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: PDF::Tags:ver<0.0.13>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643569834.740360.4898.748960768592/PDF-Tags-0.0.13.tar.gz
  ===> Extraction [OK]: PDF::Tags to /mnt/data/zef-data/tmp/PDF-Tags-0.0.13.tar.gz
  ===> Testing: PDF::Tags:ver<0.0.13>:auth<cpan:WARRINGD>
  [PDF::Tags] # Failed test at t/actual-text.t line 62
  [PDF::Tags] # MultiDimArray: bindpos expected uint register
  [PDF::Tags] # You failed 1 test of 5
  [PDF::Tags] t/actual-text.t .. 
  [PDF::Tags] Dubious, test returned 1 (wstat 256, 0x100)
  [PDF::Tags] Failed 1/5 subtests 
  [PDF::Tags] t/copy-tree.t .... ok
  [PDF::Tags] t/style.t ........ ok
  [PDF::Tags] This container does not reference a native integer
  [PDF::Tags]   in method decompress at /mnt/installed/PDF::Content_0.5.16/sources/CE1DB3DB4FD73DE27055E102CD02AEB822DA5456 (PDF::Content::Image::GIF) line 78
  [PDF::Tags]   in block  at /mnt/installed/PDF::Content_0.5.16/sources/CE1DB3DB4FD73DE27055E102CD02AEB822DA5456 (PDF::Content::Image::GIF) line 142
  [PDF::Tags]   in method read at /mnt/installed/PDF::Content_0.5.16/sources/CE1DB3DB4FD73DE27055E102CD02AEB822DA5456 (PDF::Content::Image::GIF) line 121
  [PDF::Tags]   in method open at /mnt/installed/PDF::Content_0.5.16/sources/0E37C96DAAE101ED027C7C5AB9AA727DFE6E50A9 (PDF::Content::XObject) line 20
  [PDF::Tags]   in block <unit> at t/write-tags.t line 50
  [PDF::Tags] # You planned 19 tests, but ran 11
  [PDF::Tags] t/write-tags.t ... 
  [PDF::Tags] Dubious, test returned 255 (wstat 65280, 0xff00)
  [PDF::Tags] Failed 8/19 subtests 
  [PDF::Tags] Test Summary Report
  [PDF::Tags] -------------------
  [PDF::Tags] t/actual-text.t (Wstat: 256 Tests: 5 Failed: 1)
  [PDF::Tags]   Failed test:  5
  [PDF::Tags]   Non-zero exit status: 1
  [PDF::Tags] t/write-tags.t (Wstat: 65280 Tests: 11 Failed: 0)
  [PDF::Tags]   Non-zero exit status: 255
  [PDF::Tags]   Parse errors: Bad plan.  You planned 19 tests but ran 11.
  [PDF::Tags] Files=4, Tests=26, 35 wallclock secs ( 0.02 usr  0.01 sys + 46.39 cusr  2.27 csys = 48.69 CPU)
  [PDF::Tags] Result: FAIL
  ===> Testing [FAIL]: PDF::Tags:ver<0.0.13>:auth<cpan:WARRINGD>
  [PDF::Tags] Failed to get passing tests, but continuing with --force-test
  ===> Installing: PDF::Tags:ver<0.0.13>:auth<cpan:WARRINGD>
  ===> Install [OK] for PDF::Tags:ver<0.0.13>:auth<cpan:WARRINGD>

  ```
  </details>
* [ ] [PDF::Writer](https://modules.raku.org/dist/PDF::Writer) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: PDF::Writer
  ===> Found: PDF::Writer:ver<0.0.6>:auth<cpan:TBROWDER> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: PDF::Writer:ver<0.0.6>:auth<cpan:TBROWDER> to /mnt/data/zef-data/tmp/1643570821.758768.2279.9868169279403/PDF-Writer-0.0.6.tar.gz
  ===> Extraction [OK]: PDF::Writer to /mnt/data/zef-data/tmp/PDF-Writer-0.0.6.tar.gz
  ===> Testing: PDF::Writer:ver<0.0.6>:auth<cpan:TBROWDER>
  [PDF::Writer] t/01-basic.t ............ ok
  [PDF::Writer] t/02-file-extensions.t .. ok
  [PDF::Writer] t/03-execution.t ........ ok
  [PDF::Writer] All tests successful.
  [PDF::Writer] Files=3, Tests=3,  137 wallclock secs
  [PDF::Writer] Result: PASS
  ===> Testing [OK] for PDF::Writer:ver<0.0.6>:auth<cpan:TBROWDER>
  ===> Installing: PDF::Writer:ver<0.0.6>:auth<cpan:TBROWDER>
  ===> Install [OK] for PDF::Writer:ver<0.0.6>:auth<cpan:TBROWDER>

  1 bin/ script [pdfwriter] installed to:
  /tmp/mJ3cCAuNgD/bin

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: PDF::Writer
  ===> Found: PDF::Writer:ver<0.0.6>:auth<cpan:TBROWDER> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: PDF::Writer:ver<0.0.6>:auth<cpan:TBROWDER> to /mnt/data/zef-data/tmp/1643570763.757708.6830.385434844089/PDF-Writer-0.0.6.tar.gz
  ===> Extraction [OK]: PDF::Writer to /mnt/data/zef-data/tmp/PDF-Writer-0.0.6.tar.gz
  ===> Testing: PDF::Writer:ver<0.0.6>:auth<cpan:TBROWDER>
  [PDF::Writer] t/01-basic.t ............ ok
  [PDF::Writer] t/02-file-extensions.t .. ok
  [PDF::Writer] t/03-execution.t ........ Dubious, test returned 255
  [PDF::Writer] All 1 subtests passed 
  [PDF::Writer] All tests successful.
  [PDF::Writer] 
  [PDF::Writer] Test Summary Report
  [PDF::Writer] -------------------
  [PDF::Writer] t/03-execution.t  (Wstat: 65280 Tests: 0 Failed: 0)
  [PDF::Writer] Non-zero exit status: 255
  [PDF::Writer]   Parse errors: Bad plan.  You planned 1 tests but ran 0.
  [PDF::Writer] Files=3, Tests=2,  17 wallclock secs
  [PDF::Writer] Result: FAILED
  ===> Testing [FAIL]: PDF::Writer:ver<0.0.6>:auth<cpan:TBROWDER>
  [PDF::Writer] Failed to get passing tests, but continuing with --force-test
  ===> Installing: PDF::Writer:ver<0.0.6>:auth<cpan:TBROWDER>
  ===> Install [OK] for PDF::Writer:ver<0.0.6>:auth<cpan:TBROWDER>

  1 bin/ script [pdfwriter] installed to:
  /mnt/installed/PDF::Writer_0.0.6/bin

  ```
  </details>
* [ ] [Pod::To::PDF::Lite](https://modules.raku.org/dist/Pod::To::PDF::Lite) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Pod::To::PDF::Lite
  ===> Found: Pod::To::PDF::Lite:ver<0.0.5> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Pod::To::PDF::Lite:ver<0.0.5> to /mnt/data/zef-data/tmp/1643570803.758480.2571.8935945055387/Pod-To-PDF-Lite-0.0.5.tar.gz
  ===> Extraction [OK]: Pod::To::PDF::Lite to /mnt/data/zef-data/tmp/Pod-To-PDF-Lite-0.0.5.tar.gz
  ===> Testing: Pod::To::PDF::Lite:ver<0.0.5>
  [Pod::To::PDF::Lite] t/code.t .. ok
  [Pod::To::PDF::Lite] All tests successful.
  [Pod::To::PDF::Lite] Files=1, Tests=1, 65 wallclock secs ( 0.01 usr  0.00 sys + 98.11 cusr  6.51 csys = 104.63 CPU)
  [Pod::To::PDF::Lite] Result: PASS
  ===> Testing [OK] for Pod::To::PDF::Lite:ver<0.0.5>
  ===> Installing: Pod::To::PDF::Lite:ver<0.0.5>
  ===> Install [OK] for Pod::To::PDF::Lite:ver<0.0.5>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Pod::To::PDF::Lite
  ===> Found: Pod::To::PDF::Lite:ver<0.0.5> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Pod::To::PDF::Lite:ver<0.0.5> to /mnt/data/zef-data/tmp/1643570762.757706.5339.501122996318/Pod-To-PDF-Lite-0.0.5.tar.gz
  ===> Extraction [OK]: Pod::To::PDF::Lite to /mnt/data/zef-data/tmp/Pod-To-PDF-Lite-0.0.5.tar.gz
  ===> Testing: Pod::To::PDF::Lite:ver<0.0.5>
  [Pod::To::PDF::Lite] # Failed test at t/code.t line 13
  [Pod::To::PDF::Lite] # MultiDimArray: bindpos expected uint register
  [Pod::To::PDF::Lite] # You failed 1 test of 1
  [Pod::To::PDF::Lite] t/code.t .. 
  [Pod::To::PDF::Lite] Dubious, test returned 1 (wstat 256, 0x100)
  [Pod::To::PDF::Lite] Failed 1/1 subtests 
  [Pod::To::PDF::Lite] Test Summary Report
  [Pod::To::PDF::Lite] -------------------
  [Pod::To::PDF::Lite] t/code.t (Wstat: 256 Tests: 1 Failed: 1)
  [Pod::To::PDF::Lite]   Failed test:  1
  [Pod::To::PDF::Lite]   Non-zero exit status: 1
  [Pod::To::PDF::Lite] Files=1, Tests=1,  5 wallclock secs ( 0.01 usr  0.00 sys +  6.86 cusr  0.27 csys =  7.14 CPU)
  [Pod::To::PDF::Lite] Result: FAIL
  ===> Testing [FAIL]: Pod::To::PDF::Lite:ver<0.0.5>
  [Pod::To::PDF::Lite] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Pod::To::PDF::Lite:ver<0.0.5>
  ===> Install [OK] for Pod::To::PDF::Lite:ver<0.0.5>

  ```
  </details>
* [ ] [Protocol::MQTT](https://modules.raku.org/dist/Protocol::MQTT) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Protocol::MQTT
  ===> Found: Protocol::MQTT:ver<0.0.1>:auth<cpan:LEONT> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Protocol::MQTT:ver<0.0.1>:auth<cpan:LEONT> to /mnt/data/zef-data/tmp/1643558780.120682.7958.137665863762/Protocol-MQTT-0.0.2.tar.gz
  ===> Extraction [OK]: Protocol::MQTT to /mnt/data/zef-data/tmp/Protocol-MQTT-0.0.2.tar.gz
  ===> Testing: Protocol::MQTT:ver<0.0.1>:auth<cpan:LEONT>
  [Protocol::MQTT] t/01-filter.rakutest ...... ok
  [Protocol::MQTT] t/02-messages.rakutest .... ok
  [Protocol::MQTT] t/03-dispatcher.rakutest .. ok
  [Protocol::MQTT] t/04-client.rakutest ...... ok
  [Protocol::MQTT] All tests successful.
  [Protocol::MQTT] Files=4, Tests=49, 19 wallclock secs ( 0.11 usr  0.01 sys + 23.18 cusr  1.27 csys = 24.57 CPU)
  [Protocol::MQTT] Result: PASS
  ===> Testing [OK] for Protocol::MQTT:ver<0.0.1>:auth<cpan:LEONT>
  ===> Installing: Protocol::MQTT:ver<0.0.1>:auth<cpan:LEONT>
  ===> Install [OK] for Protocol::MQTT:ver<0.0.1>:auth<cpan:LEONT>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Protocol::MQTT
  ===> Found: Protocol::MQTT:ver<0.0.1>:auth<cpan:LEONT> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Protocol::MQTT:ver<0.0.1>:auth<cpan:LEONT> to /mnt/data/zef-data/tmp/1643558680.110701.7382.848038636547/Protocol-MQTT-0.0.2.tar.gz
  ===> Extraction [OK]: Protocol::MQTT to /mnt/data/zef-data/tmp/Protocol-MQTT-0.0.2.tar.gz
  ===> Testing: Protocol::MQTT:ver<0.0.1>:auth<cpan:LEONT>
  [Protocol::MQTT] t/01-filter.rakutest ...... ok
  [Protocol::MQTT] This container does not reference a native integer
  [Protocol::MQTT]   in sub to-hex at t/02-messages.rakutest line 68
  [Protocol::MQTT]   in block  at t/02-messages.rakutest line 22
  [Protocol::MQTT]   in sub subtest at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 437
  [Protocol::MQTT]   in sub subtest at /tmp/whateverable/rakudo-moar/ba4d23328337fc0256344841eea81414d514a956/share/perl6/core/sources/2D4A7CA10695CD2B374573413D261A660E282E2A (Test) line 426
  [Protocol::MQTT]   in block  at t/02-messages.rakutest line 17
  [Protocol::MQTT]   in block <unit> at t/02-messages.rakutest line 15
  [Protocol::MQTT] t/02-messages.rakutest .... 
  [Protocol::MQTT] Dubious, test returned 1 (wstat 256, 0x100)
  [Protocol::MQTT] No subtests run 
  [Protocol::MQTT] t/03-dispatcher.rakutest .. ok
  [Protocol::MQTT] t/04-client.rakutest ...... ok
  [Protocol::MQTT] Test Summary Report
  [Protocol::MQTT] -------------------
  [Protocol::MQTT] t/02-messages.rakutest  (Wstat: 256 Tests: 0 Failed: 0)
  [Protocol::MQTT]   Non-zero exit status: 1
  [Protocol::MQTT]   Parse errors: No plan found in TAP output
  [Protocol::MQTT] Files=4, Tests=32, 16 wallclock secs ( 0.10 usr  0.02 sys + 19.40 cusr  0.95 csys = 20.47 CPU)
  [Protocol::MQTT] Result: FAIL
  ===> Testing [FAIL]: Protocol::MQTT:ver<0.0.1>:auth<cpan:LEONT>
  [Protocol::MQTT] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Protocol::MQTT:ver<0.0.1>:auth<cpan:LEONT>
  ===> Install [OK] for Protocol::MQTT:ver<0.0.1>:auth<cpan:LEONT>

  ```
  </details>
* [ ] [SDL2](https://modules.raku.org/dist/SDL2) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: SDL2
  ===> Found: SDL2:ver<0.0.3>:auth<github:JJ> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: SDL2:ver<0.0.3>:auth<github:JJ> to /mnt/data/zef-data/tmp/1643559923.231988.845.9869340263792/perl6-sdl2.git
  ===> Extraction [OK]: SDL2 to /mnt/data/zef-data/tmp/perl6-sdl2.git
  ===> Testing: SDL2:ver<0.0.3>:auth<github:azawawi>
  [SDL2] t/01-load.t ......... ok
  [SDL2] t/99-author-meta.t .. ok
  [SDL2] All tests successful.
  [SDL2] Files=2, Tests=2, 15 wallclock secs ( 0.03 usr  0.00 sys + 14.36 cusr  0.73 csys = 15.12 CPU)
  [SDL2] Result: PASS
  ===> Testing [OK] for SDL2:ver<0.0.3>:auth<github:azawawi>
  ===> Installing: SDL2:ver<0.0.3>:auth<github:azawawi>
  ===> Install [OK] for SDL2:ver<0.0.3>:auth<github:azawawi>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: SDL2
  ===SORRY!=== Error while compiling /mnt/installed/SDL2_0.0.3/sources/1A776B223A74EE221395AFB18E1905034950BBFD (SDL2)
  ===SORRY!=== Error while compiling /mnt/installed/SDL2_0.0.3/sources/EEE9BDC0B42F6B9B0FD134A72C5F1DBAB5412DE4 (SDL2::Renderer)
  Calling SDL_CreateTexture(SDL2::Raw::SDL_Renderer, uint, int, int, int) will never work with declared signature (SDL2::Raw::SDL_Renderer $renderer, int32 $format, int32 $access, int32 $w, int32 $h --> SDL2::Raw::SDL_Texture)
  at /mnt/installed/SDL2_0.0.3/sources/EEE9BDC0B42F6B9B0FD134A72C5F1DBAB5412DE4 (SDL2::Renderer):60
  ------>   ⏏SDL_CreateTexture($!renderer, $format, $

  at /mnt/installed/SDL2_0.0.3/sources/1A776B223A74EE221395AFB18E1905034950BBFD (SDL2):8

  ===> Found: SDL2:ver<0.0.3>:auth<github:JJ> [via Zef::Repository::Ecosystems<p6c>]
  ===> Fetching [OK]: SDL2:ver<0.0.3>:auth<github:JJ> to /mnt/data/zef-data/tmp/1643559829.224710.8882.052242995134/perl6-sdl2.git
  ===> Extraction [OK]: SDL2 to /mnt/data/zef-data/tmp/perl6-sdl2.git
  ===> Testing: SDL2:ver<0.0.3>:auth<github:azawawi>
  [SDL2] # Failed test 'SDL2 module can be use-d ok'
  [SDL2] # at t/01-load.t line 6
  [SDL2] # ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/perl6-sdl2.git/f07c3cd5b0ea07c45d93f99a1dedbfa1a2f850ab/lib/SDL2.pm6 (SDL2)
  [SDL2] # ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/perl6-sdl2.git/f07c3cd5b0ea07c45d93f99a1dedbfa1a2f850ab/lib/SDL2/Renderer.pm6 (SDL2::Renderer)
  [SDL2] # Calling SDL_CreateTexture(SDL2::Raw::SDL_Renderer, uint, int, int, int) will never work with declared signature (SDL2::Raw::SDL_Renderer $renderer, int32 $format, int32 $access, int32 $w, int32 $h --> SDL2::Raw::SDL_Texture)
  [SDL2] # at /mnt/data/zef-data/tmp/perl6-sdl2.git/f07c3cd5b0ea07c45d93f99a1dedbfa1a2f850ab/lib/SDL2/Renderer.pm6 (SDL2::Renderer):60
  [SDL2] # ------>   ⏏SDL_CreateTexture($!renderer, $format, $
  [SDL2] # 
  [SDL2] # at /mnt/data/zef-data/tmp/perl6-sdl2.git/f07c3cd5b0ea07c45d93f99a1dedbfa1a2f850ab/lib/SDL2.pm6 (SDL2):8
  [SDL2] # 
  [SDL2] # You failed 1 test of 1
  [SDL2] t/01-load.t ......... 
  [SDL2] Dubious, test returned 1 (wstat 256, 0x100)
  [SDL2] Failed 1/1 subtests 
  [SDL2] t/99-author-meta.t .. ok
  [SDL2] Test Summary Report
  [SDL2] -------------------
  [SDL2] t/01-load.t       (Wstat: 256 Tests: 1 Failed: 1)
  [SDL2]   Failed test:  1
  [SDL2]   Non-zero exit status: 1
  [SDL2] Files=2, Tests=2,  6 wallclock secs ( 0.02 usr  0.01 sys +  5.99 cusr  0.35 csys =  6.37 CPU)
  [SDL2] Result: FAIL
  ===> Testing [FAIL]: SDL2:ver<0.0.3>:auth<github:azawawi>
  [SDL2] Failed to get passing tests, but continuing with --force-test
  ===> Installing: SDL2:ver<0.0.3>:auth<github:azawawi>
  ===> Install [FAIL] for SDL2:ver<0.0.3>:auth<github:azawawi>: ===SORRY!=== Error while compiling /mnt/installed/SDL2_0.0.3/sources/1A776B223A74EE221395AFB18E1905034950BBFD (SDL2)
  ===SORRY!=== Error while compiling /mnt/installed/SDL2_0.0.3/sources/EEE9BDC0B42F6B9B0FD134A72C5F1DBAB5412DE4 (SDL2::Renderer)
  Calling SDL_CreateTexture(SDL2::Raw::SDL_Renderer, uint, int, int, int) will never work with declared signature (SDL2::Raw::SDL_Renderer $renderer, int32 $format, int32 $access, int32 $w, int32 $h --> SDL2::Raw::SDL_Texture)
  at /mnt/installed/SDL2_0.0.3/sources/EEE9BDC0B42F6B9B0FD134A72C5F1DBAB5412DE4 (SDL2::Renderer):60
  ------>   ⏏SDL_CreateTexture($!renderer, $format, $

  at /mnt/installed/SDL2_0.0.3/sources/1A776B223A74EE221395AFB18E1905034950BBFD (SDL2):8


  ```
  </details>
* [ ] [Script::Hash](https://modules.raku.org/dist/Script::Hash) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Script::Hash
  ===> Found: Script::Hash:ver<0.0.3>:auth<zef:Marcool04> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: Script::Hash:ver<0.0.3>:auth<zef:Marcool04> to /mnt/data/zef-data/tmp/1643560444.280230.4252.17954316654/0f7d641bfde050df5c6bd7b74111ec85d1a6ee68.tar.gz
  ===> Extraction [OK]: Script::Hash to /mnt/data/zef-data/tmp/0f7d641bfde050df5c6bd7b74111ec85d1a6ee68.tar.gz
  ===> Testing: Script::Hash:ver<0.0.3>:auth<zef:Marcool04>
  [Script::Hash] t/00-code-syntax-check.t .. skipped: (no reason given)
  [Script::Hash] t/01-basic.t .............. ok
  [Script::Hash] All tests successful.
  [Script::Hash] Files=2, Tests=3,  8 wallclock secs ( 0.02 usr  0.00 sys +  6.99 cusr  0.50 csys =  7.51 CPU)
  [Script::Hash] Result: PASS
  ===> Testing [OK] for Script::Hash:ver<0.0.3>:auth<zef:Marcool04>
  ===> Installing: Script::Hash:ver<0.0.3>:auth<zef:Marcool04>
  ===> Install [OK] for Script::Hash:ver<0.0.3>:auth<zef:Marcool04>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Script::Hash
  ===> Found: Script::Hash:ver<0.0.3>:auth<zef:Marcool04> [via Zef::Repository::Ecosystems<fez>]
  ===> Fetching [OK]: Script::Hash:ver<0.0.3>:auth<zef:Marcool04> to /mnt/data/zef-data/tmp/1643560369.274044.5546.192511053561/0f7d641bfde050df5c6bd7b74111ec85d1a6ee68.tar.gz
  ===> Extraction [OK]: Script::Hash to /mnt/data/zef-data/tmp/0f7d641bfde050df5c6bd7b74111ec85d1a6ee68.tar.gz
  ===> Testing: Script::Hash:ver<0.0.3>:auth<zef:Marcool04>
  [Script::Hash] t/00-code-syntax-check.t .. skipped: (no reason given)
  [Script::Hash] ===SORRY!=== Error while compiling /mnt/data/zef-data/tmp/0f7d641bfde050df5c6bd7b74111ec85d1a6ee68.tar.gz/t/01-basic.t
  [Script::Hash] Cannot unbox negative bigint into native unsigned integer
  [Script::Hash] at /mnt/data/zef-data/tmp/0f7d641bfde050df5c6bd7b74111ec85d1a6ee68.tar.gz/t/01-basic.t:4
  [Script::Hash] t/01-basic.t .............. 
  [Script::Hash] Dubious, test returned 1 (wstat 256, 0x100)
  [Script::Hash] No subtests run 
  [Script::Hash] Test Summary Report
  [Script::Hash] -------------------
  [Script::Hash] t/01-basic.t            (Wstat: 256 Tests: 0 Failed: 0)
  [Script::Hash]   Non-zero exit status: 1
  [Script::Hash]   Parse errors: No plan found in TAP output
  [Script::Hash] Files=2, Tests=0,  2 wallclock secs ( 0.02 usr  0.00 sys +  2.32 cusr  0.13 csys =  2.47 CPU)
  [Script::Hash] Result: FAIL
  ===> Testing [FAIL]: Script::Hash:ver<0.0.3>:auth<zef:Marcool04>
  [Script::Hash] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Script::Hash:ver<0.0.3>:auth<zef:Marcool04>
  ===> Install [OK] for Script::Hash:ver<0.0.3>:auth<zef:Marcool04>

  ```
  </details>
* [ ] [Text::FriBidi](https://modules.raku.org/dist/Text::FriBidi) – Fail, Bisected: [1ef6001](https://github.com/rakudo/rakudo/commit/1ef6001fd7c70a3756b4bbc4927e7e6de9bdc15f) [56923c1](https://github.com/rakudo/rakudo/commit/56923c12fb8e7ca43962447f6495b0e1953f883d) [c38b6b4](https://github.com/rakudo/rakudo/commit/c38b6b42731db5ffb19240e412c575bf6ef88bfd) [4db92b1](https://github.com/rakudo/rakudo/commit/4db92b1870a95d73e7424ef341fc595d78b94434) [944debd](https://github.com/rakudo/rakudo/commit/944debd336e0e6ae94f0ef98034b47459f8ebc29) [63b2b84](https://github.com/rakudo/rakudo/commit/63b2b846eeb39112aad7366a2572050e0d6c8f4a) [c0fbd36](https://github.com/rakudo/rakudo/commit/c0fbd367a9e5aba3abeb6a3a6df3c4a61428a66a) [2509e18](https://github.com/rakudo/rakudo/commit/2509e18381d8d25a6cf1931c10e9a658dc72f3af) [b092cc6](https://github.com/rakudo/rakudo/commit/b092cc6cc8e8c77b9682c5acf4f21777cdbf1aaf) [b70d114](https://github.com/rakudo/rakudo/commit/b70d11472dff3d7b6a620fa6e375aaf84ee792bc)
  <details><Summary>Old Output</summary>

  ```
  ===> Searching for: Text::FriBidi
  ===> Found: Text::FriBidi:ver<0.0.1>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Text::FriBidi:ver<0.0.1>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643559180.160406.7321.877358477188/Text-FriBidi-0.0.1.tar.gz
  ===> Extraction [OK]: Text::FriBidi to /mnt/data/zef-data/tmp/Text-FriBidi-0.0.1.tar.gz
  ===> Testing: Text::FriBidi:ver<0.0.1>:auth<cpan:WARRINGD>
  [Text::FriBidi] Running FriBidi version 1.0.5 (Text::FriBidi version 0.0.1)
  [Text::FriBidi] t/bidi-flags.t .. ok
  [Text::FriBidi] t/bidi-line.t ... ok
  [Text::FriBidi] t/bidi-shape.t .. ok
  [Text::FriBidi] t/bidi-types.t .. ok
  [Text::FriBidi] All tests successful.
  [Text::FriBidi] Files=4, Tests=19, 10 wallclock secs ( 0.04 usr  0.00 sys + 11.54 cusr  0.77 csys = 12.35 CPU)
  [Text::FriBidi] Result: PASS
  ===> Testing [OK] for Text::FriBidi:ver<0.0.1>:auth<cpan:WARRINGD>
  ===> Installing: Text::FriBidi:ver<0.0.1>:auth<cpan:WARRINGD>
  ===> Install [OK] for Text::FriBidi:ver<0.0.1>:auth<cpan:WARRINGD>

  ```
  </details>
  <details>
  <summary>New Output</summary>

  ```
  ===> Searching for: Text::FriBidi
  ===> Found: Text::FriBidi:ver<0.0.1>:auth<cpan:WARRINGD> [via Zef::Repository::Ecosystems<cpan>]
  ===> Fetching [OK]: Text::FriBidi:ver<0.0.1>:auth<cpan:WARRINGD> to /mnt/data/zef-data/tmp/1643559093.152866.3440.9959051127757/Text-FriBidi-0.0.1.tar.gz
  ===> Extraction [OK]: Text::FriBidi to /mnt/data/zef-data/tmp/Text-FriBidi-0.0.1.tar.gz
  ===> Testing: Text::FriBidi:ver<0.0.1>:auth<cpan:WARRINGD>
  [Text::FriBidi] Running FriBidi version 1.0.5 (Text::FriBidi version 0.0.1)
  [Text::FriBidi] Native call expected argument 3 to reference a native integer, but got NativeRef
  [Text::FriBidi]   in method build-embedding-levels-ex at /mnt/data/zef-data/tmp/Text-FriBidi-0.0.1.tar.gz/Text-FriBidi-0.0.1/lib/Text/FriBidi.rakumod (Text::FriBidi) line 61
  [Text::FriBidi]   in submethod TWEAK at /mnt/data/zef-data/tmp/Text-FriBidi-0.0.1.tar.gz/Text-FriBidi-0.0.1/lib/Text/FriBidi.rakumod (Text::FriBidi) line 25
  [Text::FriBidi]   in block <unit> at t/bidi-flags.t line 27
  [Text::FriBidi] t/bidi-flags.t .. 
  [Text::FriBidi] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Text::FriBidi] Failed 10/10 subtests 
  [Text::FriBidi] Native call expected argument 3 to reference a native integer, but got NativeRef
  [Text::FriBidi]   in method build-embedding-levels-ex at /mnt/data/zef-data/tmp/Text-FriBidi-0.0.1.tar.gz/Text-FriBidi-0.0.1/lib/Text/FriBidi.rakumod (Text::FriBidi) line 61
  [Text::FriBidi]   in submethod TWEAK at /mnt/data/zef-data/tmp/Text-FriBidi-0.0.1.tar.gz/Text-FriBidi-0.0.1/lib/Text/FriBidi.rakumod (Text::FriBidi) line 25
  [Text::FriBidi]   in block <unit> at t/bidi-line.t line 11
  [Text::FriBidi] t/bidi-line.t ... 
  [Text::FriBidi] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Text::FriBidi] Failed 2/2 subtests 
  [Text::FriBidi] Native call expected argument 3 to reference a native integer, but got NativeRef
  [Text::FriBidi]   in method build-embedding-levels-ex at /mnt/data/zef-data/tmp/Text-FriBidi-0.0.1.tar.gz/Text-FriBidi-0.0.1/lib/Text/FriBidi.rakumod (Text::FriBidi) line 61
  [Text::FriBidi]   in submethod TWEAK at /mnt/data/zef-data/tmp/Text-FriBidi-0.0.1.tar.gz/Text-FriBidi-0.0.1/lib/Text/FriBidi.rakumod (Text::FriBidi) line 25
  [Text::FriBidi]   in block <unit> at t/bidi-shape.t line 19
  [Text::FriBidi] t/bidi-shape.t .. 
  [Text::FriBidi] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Text::FriBidi] Failed 3/3 subtests 
  [Text::FriBidi] Native call expected argument 3 to reference a native integer, but got NativeRef
  [Text::FriBidi]   in method build-embedding-levels-ex at /mnt/data/zef-data/tmp/Text-FriBidi-0.0.1.tar.gz/Text-FriBidi-0.0.1/lib/Text/FriBidi.rakumod (Text::FriBidi) line 61
  [Text::FriBidi]   in submethod TWEAK at /mnt/data/zef-data/tmp/Text-FriBidi-0.0.1.tar.gz/Text-FriBidi-0.0.1/lib/Text/FriBidi.rakumod (Text::FriBidi) line 25
  [Text::FriBidi]   in block <unit> at t/bidi-types.t line 8
  [Text::FriBidi] t/bidi-types.t .. 
  [Text::FriBidi] Dubious, test returned 255 (wstat 65280, 0xff00)
  [Text::FriBidi] Failed 4/4 subtests 
  [Text::FriBidi] Test Summary Report
  [Text::FriBidi] -------------------
  [Text::FriBidi] t/bidi-flags.t (Wstat: 65280 Tests: 0 Failed: 0)
  [Text::FriBidi]   Non-zero exit status: 255
  [Text::FriBidi]   Parse errors: Bad plan.  You planned 10 tests but ran 0.
  [Text::FriBidi] t/bidi-line.t (Wstat: 65280 Tests: 0 Failed: 0)
  [Text::FriBidi]   Non-zero exit status: 255
  [Text::FriBidi]   Parse errors: Bad plan.  You planned 2 tests but ran 0.
  [Text::FriBidi] t/bidi-shape.t (Wstat: 65280 Tests: 0 Failed: 0)
  [Text::FriBidi]   Non-zero exit status: 255
  [Text::FriBidi]   Parse errors: Bad plan.  You planned 3 tests but ran 0.
  [Text::FriBidi] t/bidi-types.t (Wstat: 65280 Tests: 0 Failed: 0)
  [Text::FriBidi]   Non-zero exit status: 255
  [Text::FriBidi]   Parse errors: Bad plan.  You planned 4 tests but ran 0.
  [Text::FriBidi] Files=4, Tests=0,  9 wallclock secs ( 0.02 usr  0.01 sys + 10.36 cusr  0.56 csys = 10.95 CPU)
  [Text::FriBidi] Result: FAIL
  ===> Testing [FAIL]: Text::FriBidi:ver<0.0.1>:auth<cpan:WARRINGD>
  [Text::FriBidi] Failed to get passing tests, but continuing with --force-test
  ===> Installing: Text::FriBidi:ver<0.0.1>:auth<cpan:WARRINGD>
  ===> Install [OK] for Text::FriBidi:ver<0.0.1>:auth<cpan:WARRINGD>

  ```
  </details>



| Status                    | Count |          Modules          |
| :------------------------ | :---: | :------------------------ |
| UnhandledException        |     1 | [Foo::Foo](https://modules.raku.org/dist/Foo::Foo) |
| Flapper                   |     7 | [HTTP::Server::Middleware::JSON](https://modules.raku.org/dist/HTTP::Server::Middleware::JSON) [Linux::Fuser](https://modules.raku.org/dist/Linux::Fuser) [PDF::API6](https://modules.raku.org/dist/PDF::API6) [PDF::Class](https://modules.raku.org/dist/PDF::Class) [PDF::Tags::Reader](https://modules.raku.org/dist/PDF::Tags::Reader) [Prometheus::Client](https://modules.raku.org/dist/Prometheus::Client) [Shell::Piping](https://modules.raku.org/dist/Shell::Piping) |
| InstallableButUntested    |     7 | [HTTP::Server::Async](https://modules.raku.org/dist/HTTP::Server::Async) [IO::Socket::Async::SSL](https://modules.raku.org/dist/IO::Socket::Async::SSL) [IRC::Client](https://modules.raku.org/dist/IRC::Client) [Log::Minimal](https://modules.raku.org/dist/Log::Minimal) [Time::Duration](https://modules.raku.org/dist/Time::Duration) [Toaster](https://modules.raku.org/dist/Toaster) [Uzu](https://modules.raku.org/dist/Uzu) |
| MissingDependency         |     9 | [Async::Workers](https://modules.raku.org/dist/Async::Workers) [Chemistry::Elements](https://modules.raku.org/dist/Chemistry::Elements) [Concurrent::PChannel](https://modules.raku.org/dist/Concurrent::PChannel) [Config::BINDish](https://modules.raku.org/dist/Config::BINDish) [DBIx::NamedQueries](https://modules.raku.org/dist/DBIx::NamedQueries) [META6::To::Man](https://modules.raku.org/dist/META6::To::Man) [Perl6::Tracer](https://modules.raku.org/dist/Perl6::Tracer) [Task::Galaxy](https://modules.raku.org/dist/Task::Galaxy) [Vikna](https://modules.raku.org/dist/Vikna) |
| CyclicDependency          |    11 | [Algorithm::HierarchicalPAM](https://modules.raku.org/dist/Algorithm::HierarchicalPAM) [Algorithm::LBFGS](https://modules.raku.org/dist/Algorithm::LBFGS) [Algorithm::LDA](https://modules.raku.org/dist/Algorithm::LDA) [Algorithm::LibSVM](https://modules.raku.org/dist/Algorithm::LibSVM) [Algorithm::XGBoost](https://modules.raku.org/dist/Algorithm::XGBoost) [Chart::Gnuplot](https://modules.raku.org/dist/Chart::Gnuplot) [Foo::Dependencies::A-on-B](https://modules.raku.org/dist/Foo::Dependencies::A-on-B) [Foo::Dependencies::B-on-A](https://modules.raku.org/dist/Foo::Dependencies::B-on-A) [Foo::Dependencies::Self](https://modules.raku.org/dist/Foo::Dependencies::Self) [Geo::Hash](https://modules.raku.org/dist/Geo::Hash) [MeCab](https://modules.raku.org/dist/MeCab) |
| ZefFailure                |    12 | [Concurrent::BoundedChannel](https://modules.raku.org/dist/Concurrent::BoundedChannel) [Cro::SSL](https://modules.raku.org/dist/Cro::SSL) [Cro::TLS](https://modules.raku.org/dist/Cro::TLS) [Cro::ZeroMQ](https://modules.raku.org/dist/Cro::ZeroMQ) [DateTime::TimeZone](https://modules.raku.org/dist/DateTime::TimeZone) [File::Metadata::Libextractor](https://modules.raku.org/dist/File::Metadata::Libextractor) [Games::BubbleBreaker](https://modules.raku.org/dist/Games::BubbleBreaker) [Intl::Format::Unit](https://modules.raku.org/dist/Intl::Format::Unit) [SOAP::Client](https://modules.raku.org/dist/SOAP::Client) [Test::Time](https://modules.raku.org/dist/Test::Time) [UNIX::Daemonize](https://modules.raku.org/dist/UNIX::Daemonize) [Web::Scraper](https://modules.raku.org/dist/Web::Scraper) |
| Fail                      |    61 | ⋯                         |
| AlwaysFail                |   453 | ⋯                         |
| OK                        |  1249 | ⋯                         |



This run started on 2022-01-30T21:37:43Z and finished in ≈5 hours.

<!--
Graph of bisected modules and their dependencies:

⚠ Drag'n'drop the generated output/overview.png file here! ⚠
-->
