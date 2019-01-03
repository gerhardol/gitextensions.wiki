This document aims to provide guildelines related to coding patterns specific to this project.

## Constructing git arguments

When creating a git command in code, don't use strings. Use [GitArgumentBuilder](https://github.com/gitextensions/gitextensions/blob/master/GitExtUtils/GitArgumentBuilder.cs). It has special features to help create the right arguments for a git command.  
* It will add -c arguments when needed based on which command is used. You can add config items also.
* It allows you to create optional arguments by writing an argument like this ```{condition, "Argument string"}```. If condition is `true`, argument string is added. You can include an "else" value too.
* It provides for [Git Options](https://git-scm.com/docs/git#_options) when needed.

An example:

```c#
var args = new GitArgumentBuilder("log")
{
    "--pretty=\"format:%G?\"",
    "-1",
    revision.Guid
};

string gpg = module.RunGitCmd(args);
```
