How to create a patch for Rakudo via git if you aren’t a committer

1. make your own fork on github.com
    * go to github.com
    * create a new account for yourself (follow their instructions to add your SSH key)
    * go to http://github.com/rakudo/rakudo/
    * click “fork”
    * at your command line, make a checkout (replace “[username]” with your github.com user name); add the original project as “upstream”
        
        ```
        git clone git@github.com:[username]/rakudo.git
        cd rakudo
        git remote add upstream git://github.com/rakudo/rakudo.git
        ```

2. make a branch of your fork from your copy of master. Do this once for every ticket or issue you're working on. This will help keep the PRs separated.

    ```
        git checkout master
        git checkout -b [branch-name]
    ```

3. do work and commit

    * hack, hack, hack
    * git status
    * git diff
    * git add [name-of-file(s) you changed]
    * git commit

    Repeat as necessary.

4. Once you're ready for others to work with your commit, you can run `git rebase -i` and squash into one commit (or at least a reasonable number of well separated commits)

5. push the new branch to github.com

    ```
    git push origin [branch-name]:[remote-branch-name]
    ```

6. Additional work before the PR is accepted can be committed and pushed. (and squashed and force-pushed; if you're the only one working in your fork, the force-push to clean up history in your branch is fine)

7. Now you can go to your fork in the github web UI and click "Create Pull Request".