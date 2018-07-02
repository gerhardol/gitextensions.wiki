Historically GitExtensions' installer included the credential helper git-credential-winstore.exe and it set the git global configuration entry `credential.helper` to the path to its file.

From GitExtensions 2.49 onwards, git-credential-winstore is no longer distributed in the GitExtensions installer and it no longer tries to set the git variable `credential.helper`. The current versions of git for Windows include a credential helper for windows called "wincred".
However, your git configuration may still contain that entry to use git-credential-winstore.exe, a credential helper that's now missing from your computer.

If you update git it doesn't change the setting. As far as git is concerned you have chosen to use that credential helper so it shouldn't change it.
If you uninstall and reinstall git then it fixes the problem if it removes your git configuration and recreates it.

You can remove the old setting with the following command:  
    `git config --global --unset credential.helper`  
After this you will need to enter your username and password when pushing.

You can switch to using git's wincred with the following command:  
    `git config --global credential.helper wincred`  
or by making the following change in your .gitconfig file manually:  
    `[credential]`  
    `    helper = wincred`

You could download the successor to git-credential-winstore: [Git-Credential-Manager-for-Windows](https://github.com/Microsoft/Git-Credential-Manager-for-Windows). You may still need to change the `credential.helper` setting with a command similar to that above, unless their installer does that for you.

You can read about credential helpers here: https://github.com/Microsoft/Git-Credential-Manager-for-Windows