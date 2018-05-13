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

# Branch Graph

![](https://user-images.githubusercontent.com/747840/39963362-2afef4fc-56a4-11e8-800d-22c80cd074de.PNG)