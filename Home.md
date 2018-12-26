User documentation is available in the [online manual](https://git-extensions-documentation.readthedocs.io/en/latest/).
This wiki is primarily about maintaining the application.

If you wish to contribute to the project, please familiarize yourself with the following guidelines.
* [Contributor guidelines](Guidelines%3A-contributor)

## Coding guide
* Follow the [Coding Style](Guidelines%3A-Coding-Style)
* Minimal supported Git version is 2.9, you should have this in mind when adding new features
* Reuse [UserControls](Guidelines%3A-reuse-UserControls) before implementing things twice
* Make sure your change doesn't introduce compiler warnings
* When creating new Forms/Controls, take care of scalability and resizability (use layout managers).
* When creating a git command in code, don't use strings.  Use [GitArgumentBuilder](https://github.com/gitextensions/gitextensions/blob/master/GitExtUtils/GitArgumentBuilder.cs).  It has special features to help create the right arguments for a git command.  
    * It will add -c arguments when needed based on which command is used.  You can add config items also.
    * It allows you to create optional arguments by writing an argument like this ``` {condition, "Argument string"}```.  If condition is true, argument string is added.
    * It provides for [Git Options](https://git-scm.com/docs/git#_options) when needed.
```c#
    var args = new GitArgumentBuilder("log")
    {
        "--pretty=\"format:%G?\"",
        "-1",
        revision.Guid
    };
    string gpg = module.RunGitCmd(args);
```

## Committing
You pull-request should consist of a single commit which contains a single self-contained atomic change. That can be easily reasoned about or that can be reverted, if necessary.
On occasions a pull-request may contain additional non-functional commits which are necessary for or complimentary to the change. E.g.

    commit1: update packages (non functional)
    commit2: make the real change (functional)
    commit3: code maintenance/refactor (non functional)

It is perfectly acceptable to make a lot of small commits until the work is done and approved, but be ready to squash and rebase, if necessary.

Put yourself in shoes of reviewers and your fellow developers, do you really care that it took another developer 57 commits to deliver his/her change, that they fixed typos or responded to reviews 29 times, reworked the implementation 22 times and fixed unit tests 6 times. All you care the change is done and delivered.


## Updating the Documentation
If you wish to help maintain the documentation, then please see the following links for further information.
* [Overview](GitExtensionsDoc-overview): an overview of how the repository is organized and documentation is created.
* [Current Release](How-To%3A-update-documentation-for-the-current-release): how to update the documentation for the currently released version of Git Extensions. 
* [Future Release](How-To%3A-update-documentation-for-the-next-release): how to update the documentation for future versions of Git Extensions. This is for the developers of Git Extensions who are adding new features or bug fixes that will be released at some future date

## How to create the installer

* Run `Setup\BuildInstallers.cmd` to build the installers

## Other pages
* [Build Instructions](How-To%3A-build-instructions)
* [TODO](TODO)
* [Git Encoding](Git-Encoding)
* [Translation Status](https://www.transifex.com/projects/p/git-extensions/)
* [Git Extensions on Linux](How-To%3A-run-Git-Extensions-on-Linux)
* [Issue Diagnostics](https://github.com/gitextensions/gitextensions/wiki/Diagnosing-problems)

***

* [Spelling](./Spelling)
