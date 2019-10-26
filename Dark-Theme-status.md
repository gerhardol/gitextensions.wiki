# Background
Theming is difficult to achieve in Git Extensions as there is no general way to override the Windows system colors. Some GUI controls in WinForms are very hard to theme.

Git Extensions 3.2 uses a dark theme for the UI if a dark theme is used in Windows (this can be setup with WindowsBlinds). This basically adjusts colors that GE can adjust to be reasonable.

The PR https://github.com/gitextensions/gitextensions/pull/7213 adds theming also if the Windows theme is not dark by overriding WinForms controls by different tricks (and adjusts GE own colors). This can be used to have more than a dark and a light theme, but currently the focus is to make the dark theme supplied with GE reasonable good looking.

This Wiki page lists the current status (and possibly what can be done to address them). It is not intended as a place for questions and answers (see PRs/issues for that). Please edit this page to match the status in the latest development branch related to this (https://github.com/gitextensions/gitextensions/pull/7213 will likely be followed by other PRs). If there are obvious shortcomings when the feature is released, this should be documented in the official documentation.

# Status
All screenshots are not updated yet

### Title bar
![image](https://user-images.githubusercontent.com/6248932/67149900-5cb4d980-f2b1-11e9-8ae8-8a7c9fb10abd.png)

The title bar follows the Windows settings.

### Scrollbar

![image](https://user-images.githubusercontent.com/6248932/67623811-ee7c9380-f829-11e9-951d-1ac0766f1076.png)

### Other

Menu checks (OK?)

![image](https://user-images.githubusercontent.com/12046452/66968089-1fbbcd80-f08c-11e9-87ef-b0158a08d63b.png)

Check box are bright

![image](https://user-images.githubusercontent.com/12046452/67136545-4fa3d600-f230-11e9-81c4-22fbbfe138ce.png)

Bright disabled TextBoxes
Invisible text on disabled button

![image](https://user-images.githubusercontent.com/12046452/66968255-e6379200-f08c-11e9-8c72-6490e405d1cc.png)

#### Icons

![image](https://user-images.githubusercontent.com/6248932/67617760-ce77b080-f7e6-11e9-8f8a-51aaab46dc09.png)

No theme for popups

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