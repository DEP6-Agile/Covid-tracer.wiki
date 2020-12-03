# Welcome to the Covid-tracer wiki!

## Guidelines to to contribute

### naming branches

First create an issue id. Then use the issue ID to make a git branch.
example:

```
git switch -c feat/1/webpack
```
note: `feat/1/` part as to follow the convention. the last part (eg `webpack`) can be anything you like.

### Closing issue and merging to main

After finishing work on the branch
```
git push --all
git switch main
git merge --no-ff feat/1/webpack
```
This will open the text editor where you edit commit message. Follow this example convention for commit message
```
Merge branch `feat/1/webpack` into main and close #1
```
Then **save** and close the text editor.

Then do a `git push`. If you get conflicts, contact the team
