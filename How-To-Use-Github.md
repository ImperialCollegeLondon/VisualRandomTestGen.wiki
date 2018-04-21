### A Simple Guide

#### Motivation

Most of the Github guides on the web are either quick and purely operational - giving no insight into what is really happening - or very complex. This guide attempts to be operational while also giving insight.

In the description below:

* Highlighted action

Represents a thing you need to do. Other text explains what is going on and can (probably) be skipped if you just want to get going.


#### Cloning a Cloud Repo with write access

The use case here is when you are part of a team using a Git (typically Github) central repo and have write access to the the repo. You are expected to **Push** your own commits and manage merges yourself. This is the simplest Github use case, but not the usual one. For the usual open source case when you contribute without write access - and somone else **Pulls** your commits - see the section below [contributing to a public Github project](#contributing-to-a-public-github-project).


* Before getting started download and install - for your platform - [github desktop](https://desktop.github.com/)
* The description below operates on VisualRandomTestGen. Replace this by the name of your repo.

Complete copies of project source files, with git history and control, are called git repositories (repos). In order to make contributions to a Github project the *minimum* you need is to **clone the project VisualRandomTestGen repo** into a local git repo on your computer. Any local directory will do, for example your directory `C:/users/myid/github/VisualRandomTestGen`. 

* Clone the Visual2 project from the remote repo home page https://github.com/ImperialCollegeLondon/Visual2 using the _Clone_ option from the *Clone or Download zip* button.

You have now set up a **local repo** that is a copy of the remote repo and uses the remote repo code as its git origin:

`C:/users/myid/github/Visual2`  ---origin---> https://github.com/ImperialCollegeLondon/Visual2

![](https://github.com/ImperialCollegeLondon/VisualRandomTestGen/blob/master/doc/Github%20workflow.jpg)

The local repo sets up in your filing system a downloaded copy of the files which can changed arbitrarily by you. However it contains (invisibly under the hidden `.git` subdirectory) all the necessary git tracking info. It is this info that makes the local copy itself a git repository.

In fact the local repo you have created consists of TWO LOCAL COPIES of the remote shared code:

`C:/users/myid/github/Visual2` (the copy you can see)
`C:/users/myid/github/Visual2/.git` (a hidden copy processed only by git)

The hidden copy is not human editable and must never be touched by you directly. Either command line git tools or (easier) Github Desktop will operate on the hidden copy.

The hidden local copy of the project files is called the **staging copy**. Initially both it and your visible files will be identical to the remote repo. When you develop new code you change the local files, but the staging copy is unchanged.

![](Github%20workflow.jpg)



Saving your changes - once you have useful new code - is a two-stage process:

1. **Commit** to the local repo (your visible changes are saved to the staging files, with a Git tracking message). Git preserves every commit and can backtrack to any point in its history.
2. **Push** the local repo to the remote repo. This propagates the changes, and the newly created commit checkpoint, to the remote repo where they can be picked up by anyone else.

* To make a commit view your local repo in Github DeskTop, add a short message such as "renderer module refactored" and **Commit**. THIS DOES NOT UPDATE THE REMOTE REPO, but saves your changes in the staging copy.
* To update the remote repo press **Push**.
* Make local repo Commits (even of non-working code) if you want to be able to backtrack locally. Perform pushes when your local code is all working. The repo may have a potentially large set of acceptance tests which should be run and passed before pushing to remote.
* Normally you make a small change, check it works, and then Push.
* If there is any chance of other people having changes that conflict with your code use Github Desktop to **Fetch** the remote code often, so that your local tests always run with uptodate repo code.

For simple use of Git that is all you need, but it can go wrong...

## Why things go wrong

Things can go wrong when the remote repo is being changed by others as well as you (normally the case). The local repo will get out of date because it cannot reflect changes made by others. When you **Push** Github Desktop will first perform a **Fetch** operation to download any changed files from the remote repo to the local (and staging) copy. Then it will upload your changes to the remote repo. The fetch and upload process is called merging.  This works fine unless there is a _merge conflict_ when one file has been changed by you locally, and others remotely, simultaneously. In that case you have to resolve the conflict (on your local copy) before you can push the local changes onto the remote copy.

Even with no merge conflicts your changes may be broken by other people's changes to other files. Therefore it is good practice to perform **Fetch operations** often and keep your local code uptodate, changes made by others that break your changes will then be detected quickly. 

### Push versus Pull

If you do not control the remote repo, instead of making your own Push to the remote copy, you must make a **Pull request**. The remote repo owner can then perform a Pull operation from your repo to the remote one, resolving conflicts themselves, or simply rejecting your change if it does not look good.

A Pull operation therefore is the opposite of a Push, but there is one difference. When you push changes Git will first perform a Fetch operation to bring in remote changes to your local copy, so that any conflicts can be detected and resolved by you locally. Whereas a Pull operation does not need this step: the remote repo is always uptodate and conflicts will be resolved in the remote repo.

### Branches

A repo (remote or local) can contain any number of branches. Normally only one, **master branch** is used. New branches can be created, typically for new features. When you operate on code this is always a specific branch. Creating your own private branch means there is no problem with conflicts - you are the only person changing that branch. However mrging the branch back into the master copy (if this is needed) requires all conflicts - typically a lot - to be resolved.

Therefore good practice is DONT USE BRANCHES unless you are working on different and incompatible versions of the code. In that case, if your branch ends up being superior to the master branch it can replace it entirely, and otherwise it can be abandoned.

### When things go wrong with Pushes: Merging conflicts

When remote and local changes are on the same file, and a Push is attempted, the Push fails and there is a merge conflict. Github lets you resolve this with a merge tool - essentially an editor that displays a list of changes and allows you to select which to use. After conflicts are resolved the Push can be made and will succeed.

** TODO more info on how to download and use merge tools **





I suggest: 

* fork: if you are adding distinct new functionality, or changing existing functionality
* clone: if you are debugging, or fixing gaps in existing functionality

In both cases clone to your own github repo first, fork remote if needed, then clone locally.

### Contributing To A Public Github Project
