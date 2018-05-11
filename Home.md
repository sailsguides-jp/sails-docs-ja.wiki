# Utility scripts

## List files as markdown checklist
```sh
ll | awk -e ' /^-/ { print "- [ ] " $9 }'
```

## List files under current directory as markdown checklist
```sh
find . -type f | awk '{ print "- [ ] " substr($1, 3)}'
```