# Welcome to the Covid-tracer wiki!

## refer to brainstorm google sheet [here](https://docs.google.com/spreadsheets/d/1VyY2V36J99Ftp9uH5ORy02u4jjqt26vqc4UcjWo4nw0/edit#gid=0)
## refer UI mockups [here](https://github.com/DEP6-Agile/Covid-tracer/wiki/UI-mockups)


## Guidelines to to contribute

### naming branches

First create an issue id. Then use the issue ID to make a git branch.
example:

```
git switch -c feat/1/webpack
```
note: `feat/1/` part as to follow the convention. the last part (eg `webpack`) can be anything you like.

### Closing issue and merging to main

After finishing work on the branch. Push the changes:
```
git push --all
```
If it gives an error try:
```
git push origin feat/1/webpack
```

Then switch to `main` and merge the changes.
```
git switch main
git merge --no-ff feat/1/webpack
```
This will open the text editor where you edit commit message. Follow this example convention for commit message
```
Merge branch `feat/1/webpack` into main and close #1
```
Then **save** and close the text editor.

Then do a `git push`. If you get conflicts, contact the team
