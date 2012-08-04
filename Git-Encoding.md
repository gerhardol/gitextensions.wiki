Follow by git i18n CommitEncoding and LogOutputEncoding is a hell. Command output may consist of:

1. Commit message encoded in CommitEncoding, recoded to LogOutputEncoding or not dependent of 
   pretty parameter (pretty=raw - recoded, pretty=format - not recoded)
2. Author name encoded dependently on config file encoding, not recoded to LogOutputEncoding
3. File content encoded in its original encoding, not recoded to LogOutputEncoding
4. File path (file name is encoded in git default encoding), not recoded to LogOutputEncoding,
   every not ASCII character is escaped with \ followed by its code as a three digit octal number.
   You can disable path quoting for MSysGit-Unicode with

        git config [--global] core.quotepath off

   There is no need to disable path quoting since GE unescapes file paths. Path quoting should be
   enabled when files content encoding differ from git encoding. Otherwise you get mojibakes 
   in file paths displayed in diff.
5. Branch or tag name encoded in git default encoding, not recoded to LogOutputEncoding

Saying that "At the core level, git is character encoding agnostic." is not enough
In @jbialobr opinion every data not encoded in utf8 should contain information
about its encoding, also git should emit structured data.

To handle all that mess GE provides two encoding settings:

1. **App encoding** - i18n CommitEncoding and LogOutputEncoding properties are stored in config file, because of 2) it is better to encode this file in utf8 for international projects. To read config file properly we must know its encoding, let user decide by setting AppEncoding property which encoding has to be used to read/write config file.
2. **Files encoding** - default encoding for files content. Better solution would be to determine encoding for every single file. This encoding could be set in .gitattributes file.

Git encoding is determined automatically by GE and doesn't have to be set by user. Since msysgit-1.7.10 it is UTF8, before that version, it was equal to system default encoding.

[Migrating old Git for Windows repositories to MSysGit-Unicode](https://github.com/msysgit/msysgit/wiki/Git-for-Windows-Unicode-Support#wiki-Migrating_old_Git_for_Windows_repositories)