# Contributing

We use [waffle.io](https://waffle.io/) to manage process, spec and workflow. It is easy to get up and running with waffle to request features, spec features, or to contribute yourself. Getting started is easy, if you follow some key steps. 

### Working on a specific issue:

All contributions should be made on their own branch. No issues should ever be commited and pushed to master, or they will be rejected. Let's say that you want to work on `ar-render` Issue #16 "An Example Issue." The process would look like this:


Create a new branch, referencing the issue that you are working on. Format the branch name like `{{ issue number }}_{{ description }}`. The description doesn't need to match the issue title ("An Example Issue"). For example:

```Shell
$ git checkout -b 16_ex_issue
Switched to a new branch '16_docs'
```

Then sync your local branch with master. 
```Shell
$ git push -u origin 16_ex_issue
Total 0 (delta 0), reused 0 (delta 0)
To https://github.com/autorivalry/ar-render
 * [new branch]      16_ex_issue -> 16_ex_issue
Branch 16_ex_issue set up to track remote branch 16_ex_issue from origin.
```

Waffle is smart, and is listening for this, so it will automatically move the issue card from Backlog or Ready to In Progress, and automatically add the `status: in progress` label to the issue. 

What happens when we are ready to commit? We need to make sure that our pull-request is attached to our issue, otherwise we will turn the waffle board into a big mess. 

Commit your changes:
```Shell
$ git add .
$ git commit -m 'all my changes'
[16_docs 49ff69f] my changes
 1 file changed, 8 insertions(+), 1 deletion(-)
```
Push to master:
```Shell
$ git push
Counting objects: 3, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 433 bytes | 0 bytes/s, done.
Total 3 (delta 1), reused 0 (delta 0)
To https://github.com/autorivalry/ar-render
   1e385b5..49ff69f  16_docs -> 16_docs
```

**!!** Create a pull request **and reference the issue number in the pull-request title**:
```Shell
$ hub pull-request
```

```VimL
resolves #16 An Example Issue

# Requesting a pull to autorivalry:master from autorivalry:16_docs
#
# Write a message for this pull request. The first block
# of text is the title and the rest is description.
~
~
~
-- INSERT --
```
```Shell
https://github.com/autorivalry/ar-render/pull/17
```
