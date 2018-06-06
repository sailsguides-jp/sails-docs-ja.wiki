# Source Commit Hash

|Branch Name|Source Commit Hash|
|-----------|------------------|
|ja-1_0/concepts|a6e5258418391ed4630b004292ae58e890388abd|
|ja-1_0/tutorials|a6e5258418391ed4630b004292ae58e890388abd|

# Utility scripts

## List files as markdown checklist
```sh
ll | awk -e ' /^-/ { print "- [ ] " $9 }'
```

## List files under current directory as markdown checklist
```sh
find . -type f | awk '{ print "- [ ] " substr($0, 3)}'
```

## List differences of local and remote branch
```sh
git diff --name-status remotes/origin/master
```

## List added files to master (on ja/1_0)
```sh
git diff origin/master --diff-filter=D --name-status
```

# Branch Graph

![](https://user-images.githubusercontent.com/747840/39963362-2afef4fc-56a4-11e8-800d-22c80cd074de.PNG)