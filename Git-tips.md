# Git tips

Some helpful tips to make your life with git easier. Add anything you find useful! :-)

## Good commit messages

The commit messages can have a title and a body. The title shouldn't be longer than 50 characters and it is nice to have a description of the commit in the body. To do that, simply write `git commit` (without the `-m` flag). Your favorite editor will open and you can write your commit message. You can separate the title from the body with a blank line in between. Vi at least will also tell you if your title is too long. [Read more.](http://chris.beams.io/posts/git-commit/)

Note: it would be also nice to have all the important descriptions and notes on GitHub instead of e.g. facebook messages. We could use the commit messages or GitHub issues for this! ;-)

## Branching model

It is good to have a main master branch that works and small branches for features under development and debugging. Read more about ["a successful Git branching model"](http://nvie.com/posts/a-successful-git-branching-model/) and [how to use branches](http://www.git-tower.com/learn/git/ebook/command-line/branching-merging/branching-can-change-your-life)

### Useful commands:
 * `git checkout -b feature_x` - Checkout a new branch "freature_x"
 * `git checkout master` - Switch back to the master branch
 * `git branch -d feature_x` - Delete the branch "feature_x"
 * `git push origin <branch>` - Push a branch to origin (i.e. GitHub)

## Pulling with rebasing to avoid conflicts

Sometimes, if more people try to change the same part of code at the same time, you may get a conflict and a lot of branch merging that is not so nice. To avoid this, before pushing you can rebase your code on the work done in the meanwhile. For this, insead of `git pull`, use `git pull --rebase`. [Read more.](http://stackoverflow.com/questions/2472254/when-should-i-use-git-pull-rebase)

## Stashing to avoid commiting incomplete work

If you want to pull or push but you don't want to lose your changes or to commit, there is a temporary "side" space called "stash". You can "stash" your changes with `git stash`. You can see your stashed changes with `git stash list`. You can bring your changes back with `git stash apply`. [Read more.](https://git-scm.com/book/en/v1/Git-Tools-Stashing)