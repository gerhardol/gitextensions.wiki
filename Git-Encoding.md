Encoding that let us read all bytes without replacing any char is any better?
follow by git i18n CommitEncoding and LogOutputEncoding is a hell
command output may consist of:

1. commit message encoded in CommitEncoding, recoded to LogOutputEncoding or not dependent of 
   pretty parameter (pretty=raw - recoded, pretty=format - not recoded)
2. author name encoded dependently on config file encoding, not recoded to LogOutputEncoding
3. file content encoded in its original encoding, not recoded to LogOutputEncoding
4. file path (file name is encoded in system default encoding), not recoded to LogOutputEncoding,
   every not ASCII character is escaped with \ followed by its code as a three digit octal number
5. branch or tag name encoded in system default encoding, not recoded to LogOutputEncoding
saying that "At the core level, git is character encoding agnostic." is not enough

In @jbialobr opinion every data not encoded in utf8 should contain information
about its encoding, also git should emit structured data
i18n CommitEncoding and LogOutputEncoding properties are stored in config file, because of 2)
it is better to encode this file in utf8 for international projects. To read config file properly
we must know its encoding, let user decide by setting AppEncoding property which encoding has to be used
to read/write config file