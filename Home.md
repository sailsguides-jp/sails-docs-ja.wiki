# Utility scripts

## List files as markdown checklist
```sh
ll | awk -e ' /^-/ { print "- [ ] " $9 }'
```