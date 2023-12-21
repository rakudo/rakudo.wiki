**⚠ Feel free to edit this page.**

New in 2023.12:

+ Improvements:
    + Don't set callers $/ with Grammar.parse in 6.e [8542ad21]
    + Move close to complete generic instantiation [fc2a5f64][97e6a436]
      [7739c0d0][aa83d509][2df1be5d][4076476f][eabc07c3][d8a063ae][056f9c33]
      [3d05492c][b4fd57bf][0b544d6d][5190dcc6][9614026d][5f9f094a][63f24857]
      [2e453b9c][eef5734b][aa8fbd5b][4218796a][f8a17994][67194314][f4cad695]
      [b9c09832][21d35888][44f529da][fcd787c1][7e73023b][510c3156][c22439e5]
      [5f8cf56f][fe40b8e8][09429104][c6890b40][c032e2f8][18d626bd][3c88689b]
      [c6f4a09c][6c0b54e5][15a787cb][4d38d698][69dd7d66][52aec48c]

+ Additions:
    + Make the Format class a Callable [bd43800b]

+ Fixes:
    + Fix rare deadlocks during supply setup [d31e4f62][6fe16327]
    + Make sure :chomp is honoured on $*ARGFILES.lines [8dca71e8]
    + Make sure if 1..0 { } does NOT fire in 6.e [4e75ae14]
    + Make Match.print more aware of its surroundings [5606fb65]

+ Removals:

+ Internal:
    + Microoptimize Promise.then(:synchronous) [ecea4878]
    + Streamline Grammar, largely de-nqpify [ca1fd753]
    + Simplify internal QX sub [e22987f4]

+ RakuAST Development:
    + some work was done on RakuAST development, but the number of passing
      spectest files did not increase this round.

      [eb032f03][3827870b][7584bd1c][1604909b][4f17fb52][b06e170b][17e3d0e6]
      [b0c03083][cc57b408][50df535c][1a18183a][1410e712][5a51c6f2][68927535]
      [d62f7780][2d1ce780][497899ee][af27c2f6]

<br><br><br><br><br><br>
+ IGNORE&DELETE:
    + Update link to IRC chat logs [4e0bd4f9]
    + Merge pull request #5202 from patrickbkr/supply-whenever-no-bawa [9b65e880]
    + Merge pull request #5477 from vrurg/complete-generic-instantiation [c3e68caa]
    + Initial draft of near complete generics instantiation [b5455721]
    + Fix JVM backend compatibility [0a62cd70]
    + Fix all methods cache not beign updated timely [ffd7b14a]
    + Strip off all debug prints [621709b3]
    + Remove some more debugging leftovers [a01033db]
    + Cover overlooked %-sigil [e1a86f11]
    + Support for instantiation protocol for QuantHash'es [f9586cea]
    + Optimize archetypes method [3434e54d]
    + Fix instantiation of concrete parameterized hashes [3151bca6]
    + Take care of special cases when instantiating [7a92c6f5]
    + The default semantics of INSTANTIATE-GENERIC is clone [a6c36008]
    + Support parameterizations with `is` trait [dd239016]
    + Instantiate attribute `is default` value [20c0c5e0]
    + Revert "Move closer to complete generics instantiation" (origin/revert-5477-complete-generic-instantiation) [1b73d18d]
    + Merge pull request #5484 from vrurg/complete-generic-instantiation [d2f8bb6f]
    + Merge pull request #5491 from vrurg/complete-generic-instantiation-3 [28ebb7ac]
    + Remove unnecessary "done-testing" [ce46b15c]
    + Fix typo [7f97bdd4]
    + Merge pull request #5493 from vrurg/complete-generic-instantiation-4 [69d61680]
    + Merge pull request #5498 from vrurg/rakudo-5497 [e305eb59]
    + Merge pull request #5499 from vrurg/rakudo-5497-2 [bd9e0be0]
    + Make sure help message fits in 80 columns [ccd375b3]
    + Merge pull request #5501 from vrurg/complete-generic-instantiation-5 (HEAD -> main, origin/main, origin/HEAD) [f562e6b1]
    + Merge pull request #5475 from rakudo/release-2023.11 [2e21b9d7]
    + Merge pull request #5481 from rakudo/revert-5477-complete-generic-instantiation [73470580]