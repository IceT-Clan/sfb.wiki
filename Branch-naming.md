# Branch naming
## Naming conventions
### Slashes
Slashes should be used for seperation in branch names as they work better for tab expansion(command completion).
### Group tokens
Use "grouping" tokens in front of your branch names.
```
group1/foo
group2/foo
group1/bar
group2/bar
group3/bar
group1/baz
```
The groups can be named whatever you like to match your workflow. I like to use short nouns for mine. Read on for more clarity.

### Short well-defined tokens
Choose short tokens so they do not add too much noise to every one of your branch names. The ones you should use are the following:
```
feat      Feature I'm adding or expanding
bug       Bug fix or experiment
junk      Throwaway branch created to experiment
```
### Numbers
Do not use use bare numbers (or hex numbers) as part of your branch naming scheme. Inside tab-expansion of a reference name, git may decide that a number is part of a sha-1 instead of a branch name.
```
$ git checkout CR15032<TAB>
Menu:   fix/CR15032    test/CR15032
```
If I tried to expand just 15032, git would be unsure whether I wanted to search SHA-1's or branch names, and my choices would be somewhat limited.
### Avoid long descriptive names
Long branch names can be very helpful when you are looking at a list of branches. But it can get in the way when looking at decorated one-line logs as the branch names can eat up most of the single line and abbreviate the visible part of the log.

On the other hand long branch names can be more helpful in "merge commits" if you do not habitually rewrite them by hand. The default merge commit message is Merge branch 'branch-name'. You may find it more helpful to have merge messages show up as Merge branch 'fix/CR15032/crash-when-unformatted-disk-inserted' instead of just Merge branch 'fix/CR15032'. 
## Why are we doing this
### Convenience
You can quickly tell which branches have reached each different stage, and you can group them together easily using Git's pattern matching options.
```
$ git branch --list "test/*"
test/foo
test/frabnotz

$ git branch --list "*/foo"
new/foo
test/foo
ver/foo

$ gitk --branches="*/foo"
```
### Well grouped branches
The following example shows the nice effect of having slashes and group tokens in your branch names(works with zsh):
```
$ git checkout new<TAB>
Menu:  new/frabnotz   new/foo   new/bar


$ git checkout foo<TAB>
Menu:  new/foo   test/foo   ver/foo
```
It also lets you search for branches in many git commands, like this:
```
git branch --list "feature/*"
git log --graph --oneline --decorate --branches="feature/*" 
gitk --branches="feature/*" 
```

Source: https://stackoverflow.com/questions/273695/git-branch-naming-best-practices#6065944