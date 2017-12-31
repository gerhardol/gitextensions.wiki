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
1. Create and push branch `release/2.xx` in GitExtensionsDoc
1. Update the current version to something like `<current major>.<current minor>.90`. For the list of files refer to [this commit](https://github.com/gitextensions/gitextensions/commit/5f45718ed0fba5f0efffbafbf840371bc3e9909c).
1. Run `GitUI/Translation/DownloadTransifexTranslations.cmd` and commit pulled translations.
2. Clean \GitExtensions\bin\Release folder and make a release build
3. Update translations in `Setup\Product.wxs` and `Setup\MakeMonoArchive.cmd` (remove those not meeting the translation threshold and add new ones) 
3. Update `GitUI/Resources/ChangeLog.md`). You can use `git log --format="[%h][%ad][%<(20)%aN]%s" v2.50.02..master --first-parent --date=short --author-date-order > log.txt` for that
4. Contributors on `GitUI/Properties/Resources.resx` (Coders and Translators). You can use `git shortlog vTAG..master -s --no-merges` for that
5. Update version using script `set_version_to.py -t 2.xxRC1 -v 2.yy.90` in Setup directory, where is yy (xx - 1)
7. Create documentation version on [Read the Docs](https://readthedocs.org/projects/git-extensions-documentation/) site
8. Change docs link in `UserManualToolStripMenuItemClick` (FormBrowse.cs) to new version
9. Commit and tag it as annotated tag `v2.xxRC1`
10. Give users RC1 version to test it (maybe publish link to Gitter)

## 4. Release final version
1. If after week no critical error reported update version to `set_version_to.py -t 2.xx -v 2.xx.00`
2. Update version date in `GitUI/Resources/ChangeLog.md`
3. Commit and tag it as annotated tag `v2.xx`
4. Build final installer using `BuildInstallers.VS2015.cmd`
5. Upload it with changelog to GitHub releases
6. Create branch `release/2.xx` for bugfixes
7. If after week no critical error reported update version and link in `configdata` branch for autoupdater
