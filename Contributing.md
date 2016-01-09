# Contributing

We use [waffle.io](https://waffle.io/) to manage process, spec and workflow. It is easy to get up and running with waffle to request features, spec features, or to contribute yourself. Getting started is easy, if you follow some key steps. 

### Working on a specific issue:

All contributions should be made on their own branch. No issues should ever be commited and pushed to master, or they will be rejected. Let's say that you want to work on `ar-render` Issue #16 "An Example Issue." The process would look like this:


Create a new branch, referencing the issue that you are working on. Format the branch name like `{{ issue number }}_{{ description }}`. The description doesn't need to match the issue title ("An Example Issue"). For example:
```ShellSession
$: git checkout -b 16_ex_issue
Switched to a new branch '16_docs'
$: 
```