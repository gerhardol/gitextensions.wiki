GitExtensions uses [semantic versioning](http://semver.org) for its releases. The basic workflow proceeds as follows.

1. General development work is performed on the **master** branch. During this time, new features may be added to the product.
2. In preparation for a release, a new branch is created with the name **release/<em>major</em>.<em>minor</em>**. For example, the branch **release/\<latest version\>** was created in preparation for the \<latest version\> release. These release branches are *feature frozen*; only small bug fixes are allowed to be added to one of these branches.


## 1. Working on version
1. Work on the new version takes place in the `master` branch
2. Merge all PR that ready for new version
3. Create milestone for new version
4. Assign bugs (especially all regressions), features to that milestone
5. Update 3rd party tools (Git, KDiff and so on)
6. Update copyright year if needed
7. Fix all issues in milestone or move them to milestone 'Next version' if necessary

## 2. Preparing to release
1. Freeze `master` branch for all PR's that add/change localized strings
2. Run `GitUI/Translation/UpdateLocalEnglishTranslations.ps1` to update English.xlf and English.Plugins.xlf in GitUI/Translation (it runs `TranslationApp.exe update` under the hood).
3. Review the changes to English*.xlf files to ensure the change is expected
4. Commit the updated English*.xlf files.
5. Announce on [Transifex](https://www.transifex.com/git-extensions/git-extensions/announcements/) that new version is ready to ship in two(?) weeks. Remind that only the language in which the "User Interface (master)" translated 95% or more will be added in the installer.

## 3. Release RC (after couple of weeks from step 2) 
1. Create branch `release/2.xx` in GitExtensionsDoc
2. Update the current version to something like `<current major>.<current minor>.90`.<br />
Either run `Setup\set_version_to.py -t 2.xx.RC1 -v 2.yy.90` script, where is `yy=xx-1`; or update manually (the result is something like [this commit](https://github.com/gitextensions/gitextensions/commit/5f45718ed0fba5f0efffbafbf840371bc3e9909c)).
3. Run `GitUI/Translation/DownloadTransifexTranslations.cmd` and commit pulled translations.
4. Update translations in `Setup\Product.wxs` and `Setup\MakeMonoArchive.cmd` (remove those not meeting the translation threshold and add new ones) 
5. Run `Setup/Generate-Changelog.ps1 -milestone XX`, where XX is milestone number (as shown by Github). Use the generated changelog.v{milestone title}.md file to update `GitUI/Resources/ChangeLog.md`).
6. Contributors on `GitUI/Properties/Resources.resx` (Coders and Translators). <br />
You can use `git shortlog v2.50.02..master -s --no-merges` for that
7. Create documentation version on [Read the Docs](https://readthedocs.org/projects/git-extensions-documentation/) site
8. Change docs link in `UserManualToolStripMenuItemClick` (FormBrowse.cs) to new version
9. Commit and tag it as annotated tag `v2.xxRC1`
10. Generate binaries by running `Setup\BuildInstallers.cmd`
11. Create a pre-release and publish binaries
12. Give users RC1 version to test it

## 4. Release final version
1. If after week no critical error reported update version to `set_version_to.py -t 2.xx -v 2.xx.00`
2. Update version date in `GitUI/Resources/ChangeLog.md`
3. Commit and tag it as annotated tag `v2.xx`
4. Build final installer using `BuildInstallers.cmd`
5. Upload it with changelog to GitHub releases
6. Create branch `release/2.xx` for bugfixes
7. If after week no critical error reported update version and link in `configdata` branch for autoupdater
