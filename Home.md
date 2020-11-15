# Welcome to the wideq wiki!

see https://pifou25.github.io/wideq/ for auto generated pdoc !

Here is how-to generate pdoc3 auto-generated doc:

`pip3 install pdoc3`

and

`pdoc --html wideq`

see https://pdoc3.github.io/pdoc/

## sync with upstreeam

see https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/syncing-a-fork

merge upstream/master into my local docs branch:

```
git fetch upstream
git checkout docs
git merge upstream/master
```
then generate doc again, commit and push.