# Background
Theming is difficult to achieve in Git Extensions as there is no general way to override the Windows system colors. Some GUI controls in WinForms are very hard to theme.

Git Extensions 3.2 uses a dark theme for the UI if a dark theme is used in Windows (this can be setup with WindowsBlinds). This basically adjusts colors that GE can adjust to be reasonable.

The PR https://github.com/gitextensions/gitextensions/pull/7213 adds theming also if the Windows theme is not dark by overriding WinForms controls by different tricks (and adjusts GE own colors). This can be used to have more than a dark and a light theme, but currently the focus is to make the dark theme supplied with GE reasonable good looking.

This Wiki page lists the current status (and possibly what can be done to address them). It is not intended as a place for questions and answers (see PRs/issues for that). Please edit this page to match the status in the latest development branch related to this (https://github.com/gitextensions/gitextensions/pull/7213 will likely be followed by other PRs). If there are obvious shortcomings when the feature is released, this should be documented in the official documentation.

# Status
All screenshots may not be completely matched to latest version

### Title bar

The title bar follows the Windows settings.

![image](https://user-images.githubusercontent.com/6248932/67149900-5cb4d980-f2b1-11e9-8ae8-8a7c9fb10abd.png)

### Scrollbar

Bright white spot in the lower right corner.

![image](https://user-images.githubusercontent.com/6248932/68083591-9d246380-fe2a-11e9-9816-2a987c756ef9.png)

### Other

Menu checks (OK?)

![image](https://user-images.githubusercontent.com/6248932/67641417-58686c00-f902-11e9-8515-0970e4102cac.png))

Check box are bright

![image](https://user-images.githubusercontent.com/12046452/67136545-4fa3d600-f230-11e9-81c4-22fbbfe138ce.png)

Bright disabled TextBoxes

Hard to see text on disabled buttons

![image](https://user-images.githubusercontent.com/6248932/67641357-fa3b8900-f901-11e9-891a-28a47036b35b.png)

No theme for popups

For instance Visual Studio does not theme popups, so this may be OK.

![image](https://user-images.githubusercontent.com/6248932/67440953-38cbfd80-f5fb-11e9-9031-0d049cb07caf.png)

#### Hard to see texts

Push

Background incorrect? hard to see borders

![image](https://user-images.githubusercontent.com/6248932/67150319-44938900-f2b6-11e9-9dc5-20bf53cb392f.png)

##### Other

Some panels flash brightly at first opening, for instance ConEmu 

##### Column headers

General

![image](https://user-images.githubusercontent.com/6248932/67150253-9982cf80-f2b5-11e9-9511-0483bb7f06cb.png)