

Most of the Github guides on the web are either quick and purely operational - giving no insight into what is really happening - or very complex. This guide attempts to be operational while also giving insight. Read it if you know nothing about git, or have used it but don't really understand what is going on.

In the description below:

* Highlighted action

Represents a thing you need to do. Other text explains what is going on and can (probably) be skipped if you just want to get going.


## Cloning a Cloud Repository with Write Access

The use case here is when you are part of a team using a Git (typically Github) central repository (repo) repo. You are expected to **Push** your own commits and manage merges yourself. You will be a project contributor with write access.  This is the simplest Github use case, but not the usual one. For the usual open source case when you contribute without write access - and somone else **Pulls** your commits - see the section below [contributing to a public Github project](#contributing-to-a-public-github-project).


* Before getting started download and install - for your platform - [github desktop](https://desktop.github.com/)
* The description below operates on VisualRandomTestGen. Replace this by the name of your repo.

Complete copies of project source files, with git history and control, are called git repositories (repos). In order to make contributions to a Github project the *minimum* you need is to **clone the project VisualRandomTestGen repo** into a local git repo on your computer. Any local directory will do, for example your directory `C:/users/myid/github/VisualRandomTestGen`. 

* Clone the Visual2 project from the remote repo home page https://github.com/ImperialCollegeLondon/Visual2 using the _Clone_ option from the *Clone or Download zip* button.

You have now set up a **local repo** that is a copy of the remote repo and uses the remote repo code as its git origin:

**C:/users/myid/github/VisualRandomTestGen**  ---origin---> **https://github.com/ImperialCollegeLondon/Visual2**

The local repo sets up in your filing system a downloaded copy of the files which can changed arbitrarily by you. However it contains (invisibly under the hidden `.git` subdirectory) all the necessary git tracking info. It is this info that makes the local copy itself a git repository.

In fact the local repo you have created consists of TWO LOCAL COPIES of the remote shared code:

`C:/users/myid/github/Visual2` (the copy you can see)
`C:/users/myid/github/Visual2/.git` (a hidden *staging area* copy processed only by git)

The hidden copy is not human editable and must never be touched by you directly. Either command line git tools or (easier) Github Desktop will operate on the hidden copy.

The hidden local copy of the project files is stored in the git **staging area**. Initially both it and your visible files will be identical to the remote repo. When you develop new code you change the local files, but the staging copy is unchanged.

![](Github%20workflow.jpg)

The picture shows how changes are propagated between the central github repo, and your local files. For now ignore the red arrows (and the fact that some operations are starred), and focus on the blue arrows that represent typical workflow.



Saving your changes - once you have useful new code - is a two-stage process as shown in the let-hand side of the picture:

1. **Commit** to the local repo (your visible changes are saved to the staging files, with a Git tracking message). Git preserves every commit and can backtrack to any point in its history.
2. **Push** the local repo to the remote repo. This propagates the changes, and the newly created commit checkpoint, to the remote repo where they can be picked up by anyone else.

* To make a commit view your local repo in Github DeskTop, add a short message such as "renderer module refactored" and **Commit**. THIS DOES NOT UPDATE THE REMOTE REPO, but saves your changes in the staging copy.
* To update the remote repo press **Push**.
* Make local repo Commits (even of non-working code) if you want to be able to backtrack locally. Perform pushes when your local code is all working. The repo may have a potentially large set of acceptance tests which should be run and passed before pushing to remote.
* Normally you make a small change, check it works, and then Push.
* If there is any chance of other people having changes that conflict with your code use Github Desktop to **Fetch** the remote code often. Whenever there are outstanding remote commits use **Pull** to reconcile them with your local files ASAP, so that your local tests always run with uptodate repo code.

For simple use of Git that is all you need, but it can go wrong when multiple people are changing local copies at the same time.

### Merging: How Git manages concurrent changes

Suppose the central rep master branch initially has most recent Commit _C_, and Commit history: _C_ --> _B_ --> _A_.

Two team members, David and Eddie, make respective Commits _D_ and _E_ on their local cloned copies:


| repo  |  commit history  |
|-----|----:|
|Central master| _C_ --> _B_ --> _A_|
| David local master | _D_ --> _C_ --> _B_ --> _A_ |
|Eddie local master | _E_ --> _C_ --> _B_ --> _A_ |

The first one of David and Eddie who Pushes to central will succeed without problem. For example after Eddie Push we have:

| repo  |  commit history  |
|-----|----:|
|Central master| _E_ --> _C_ --> _B_ --> _A_|
| David local master | _D_ --> _C_ --> _B_ --> _A_ |
|Eddie local master | _E_ --> _C_ --> _B_ --> _A_ |


David now cannot Push to central, because that would lead to a Commit history with two heads, _D_ and _E_. The (usual) solution is to reconcile the changes from _D_ and _E_ in a **Merge** operation, and Push the result. This is all done by David, locally, as follows:

* Commit _D_ (already done by David locally)
* Fetch central (David's local copy is now aware of Eddie's _E_ commit)
* Merge _E_ with _D_ locally - resolving collisions as necessary - creating a new Commit _F_.
* Test _F_ to check it still works
* Push to central: both _E_ and _F_ will be pushed to the central repo creating a diamond-shaped commit history with Head _F_ as below. The commit is allowed because _F_ is a single common head.


![](Github-workflow-2.jpg)


### Branches

A repo (remote or local) can contain any number of named branches. Each branch has its own separate commit history head. Normally only one, the **master branch** is used. New branches can be created, typically for new features. When you operate on code this is always in a specific branch. Creating your own private branch means there is no problem with conflicts - you are the only person changing that branch. However merging the branch back into the master copy (if this is needed) requires all conflicts - typically a lot - to be resolved.

Therefore good practice is DONT USE BRANCHES unless you are working on different and incompatible versions of the code. In that case, if your branch ends up being superior to the master branch it can replace it entirely, and otherwise it can be abandoned.

### When things go wrong with Pushes: Merging conflicts

When remote and local changes are on the same file, and a Push is attempted, the Push fails and there is a merge conflict. Github lets you resolve this with a merge tool - essentially an editor that displays a list of changes and allows you to select which to use. After conflicts are resolved the Push can be made and will succeed.

**TODO more info on how to download and use merge tools**





I suggest: 

* Fork: if you are adding distinct new functionality, or changing existing functionality
* Clone: if you are debugging, or fixing gaps in existing functionality



### Contributing To A Public Github Project

This is more complex than contributing to a team project because typically you do not have write access to the central repo. Therefore you cannot **Push** your commits. Instead one of the repo core contributer team (who do have write access) will **Pull** your commits - checking that they are OK.

Why does this make things more complex? In order for your commits to be Pulled they must reside in a cloud-based repository - not your local working copy. Therefore one extra clone of the repository must be made by you as illustrated below.


**local repo** ---origin (clone)---> **your github repo** ---origin (fork)---> **open source github repo**

The recommended way to do this is by first **Forking** the open source repo, creating a new branch as your own Github repo. 

* Navigate to the open source github home page. Click the top righthand **Fork** button and create your own github fork of the project.

This is no different from cloning except that your copy of the repo has a different name. The forked copy can then be cloned locally as in the first part of this tutorial.

* Follow steps [above](#cloning-a-cloud-repository-with-write-access) to create your local working copy
* Use the same workflow as before. When **Fetching**, your fork and you local files will be updated on Github from the central repo. When **Pushing**, your fork will be updated on Github from your local changes
* You can submit a **Pull Request** to the open source repo team to pull the changes from your fork back onto the central open source repo.
