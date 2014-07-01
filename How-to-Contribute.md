Are you missing a feature or just want to help out? To maximize the chances of getting your pull-request accepted, please take a moment to read this guide on how to contribute.

**NOTE!** The pull requests shall be AGAINST DEVELOP branch.

## Setting things up 

**1)** Fork the project and add an upstream. [More info](https://help.github.com/articles/fork-a-repo).

**2)** Create a `feature` branch from the `develop` branch: `git checkout -b my-feature-branch develop`

**3)** **No NuGet packages are checked in**. If you are using the latest version of NuGet (v2.7.1+) **you should be able to just build and the packages will be restored**. If this does not work, you could install the missing NuGet packages using a simple PowerShell script [as covered here](http://danielwertheim.se/2013/08/12/nuget-restore-powershell-vs-rake)

**4)** Tests (both unit tests and integration tests) are written using `xUnit` with `Fluent Assertions` for assertions.

## Work, work, work...
* Please, try to keep your changes small and focused. Small commits are preferred.
* Write proper commit messages! Commit messages should be helpful to others.
* Do your work in the open. Share your ideas with the community as early as possible.

## Before sending the pull request

**1)** Pull in changes to your `develop` branch from the official repository.

```
git checkout develop
git pull upstream/develop
```

**2)** Rebase your feature branch against develop.

```
git checkout my-feature-branch
git rebase develop
```

**3)** Finally, merge in you feature branch to `develop`
```
git checkout develop
git merge --no-ff my-feature-branch
```

## Pull request
Now you can do the pull request against the official develop branch. [Read more about pull-requests here.](https://help.github.com/articles/using-pull-requests)