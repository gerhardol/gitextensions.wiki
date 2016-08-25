1. Work on the new version takes place in the `master` branch
  2. Merge all PR that ready for new version
3. Create milestone for new version
4. Assign bugs (especially all regressions), features to that milestone
5. Update 3rd party tools (Git, KDiff and so on)
6. Fix all issues in milestone or move it to milestone 'Next version' if necessary
7. Freeze `master` branch for all PR's that add/change localized strings
8. Update English.xlf and English.Plugins.xlf in GitUI/Translation (run `TranslationApp.exe update` and commit generated English*.xlf)
9. Announce on [Transifex](https://www.transifex.com/git-extensions/git-extensions/announcements/) that new version is ready to ship in two(?) weaks and only the language in which the "User Interface (master)" translated 95% or more will be added in the installer.
10. After no more than two weeks run `GitUI/Translation/UpdateTranslations.cmd` and commit pulled translations.
11. Remove/add tranlations in `Product.wxs` and `MakeMonoArchive.cmd`
12. Update `GitUI/Resources/ChangeLog.md` and contributors on `GitUI/Properties/Resources.resx` (Coders and Translators)
13. Update copyright year if needed
14. Update version using script `set_version_to.py -t 2.xxRC1 -v 2.xx.00` in Setup directory
15. Create and push branch `release/2.xx` in GitExtensionsDoc
16. Create documentation version on [Read the Docs](https://readthedocs.org/projects/git-extensions-documentation/) site
17. Change docs link in `UserManualToolStripMenuItemClick` (FormBrowse.cs) to new version
18. Commit and tag it as annotated tag `v2.xxRC1`
19. Give users RC1 version to test it (maybe publish link to Gitter)
20. If after week no critical error reported update version to `set_version_to.py -t 2.xx -v 2.xx.01`
21. Update version date in `GitUI/Resources/ChangeLog.md`
22. Commit and tag it as annotated tag `v2.xx`
23. Build final installer using `BuildInstallers.VS2015.cmd` and `BuildInstallers.Mono.cmd`
24. Upload it with changelog to GitHub releases
25. Create branch `release/2.xx` for bugfixes
26. If after week no critical error reported update version and link in `configdata` branch for autoupdater