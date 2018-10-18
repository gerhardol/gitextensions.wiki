GitExtensions uses an external installation of Git, so Git can be updated separately from GitExtensions.
In Windows, the standard Git distribution from Git-for-Windows is used, other distributions (like Cygwin Git) could work but are not officially supported.
GitExtensions up until 2.51.01 included a Git installer.

The minimal and recommended Git version may depend on the GitExtensions version. The Git distribution could be incompatible in certain aspects with GE for instance due to changed paths and deprecated commands.

Minimal Git version:
 * <= 2.51.01: 1.7.0
 * 2.x starting with 2.51.02: 2.9.0
 * development/3.0: 2.11.0

Recommended Git version: 2.19.1

For versions up to 2.51.01 a Git installer was included and was the Git version tested with that release. In 2.51.02 a check for recommended version was included instead. However, quite often Git had to be updated for other reasons, like GitHub requires Git 2.16 credential manager. Later version should be usable too, this wiki should be updated when confirmed.

Git-for-Windows is available at: https://git-scm.com/downloads
The page also have a link for older releases.