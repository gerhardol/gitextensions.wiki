# Background
Theming is difficult to achieve in Git Extensions as there is no general way to override the Windows system colors. Some GUI controls in WinForms are very hard to theme.

Git Extensions from 3.2 uses a dark theme for the UI if a dark theme is used in Windows (this can be setup with WindowsBlinds). This basically adjusts colors that GE can adjust to be reasonable.

Git Extensions 4 (primarily in https://github.com/gitextensions/gitextensions/pull/7213 as well as #7540) adds theming also if the Windows theme is not dark by overriding WinForms controls by different tricks (and adjusts GE own colors). This can be used to have more than a dark and a light theme, but currently the focus is to make the dark theme supplied with GE good looking.

This Wiki page lists the current status (and possibly what can be done to address them). It is not intended as a place for questions and answers (see PRs/issues for that). Please edit this page to match the status in the latest development branch related to this. If there are obvious shortcomings when the feature is released, this should be documented in the official documentation.

# Known Issues
All screenshots may not be completely matched to latest version

### Title bar

The title bar follows the Windows settings.

![image](https://user-images.githubusercontent.com/6248932/67149900-5cb4d980-f2b1-11e9-8ae8-8a7c9fb10abd.png)

### Other

No theme for popups (by design, similar to for instance Visual Studio).

![image](https://user-images.githubusercontent.com/6248932/67440953-38cbfd80-f5fb-11e9-9031-0d049cb07caf.png)

Bright disabled ComboBox

![image](https://user-images.githubusercontent.com/6248932/69000255-009f9e00-08cd-11ea-865f-844ee376c601.png)

### Flashing bright background

Some panels flash brightly at first opening, for instance ConEmu

# Dark theme compatibility guidelines

### Adapting bitmaps

Bitmaps with significant grayscale share may need to be adjusted for dark theme, use [AdaptLightness()](https://github.com/gitextensions/gitextensions/blob/2d9d428e7582b54738efdfb4f0b29f42db48f5b8/GitExtUtils/GitUI/Theming/ColorHelper.cs#L162) helper method.

### Adapting individual colors

Whenever new code uses .NET `SystemColors`, `SystemBrushes` or `SystemPens` classes it is dark-theme-compatible out of the box. Other colors can be dynamically adjusted to dark theme by using [AdaptTextColor()](https://github.com/gitextensions/gitextensions/blob/2d9d428e7582b54738efdfb4f0b29f42db48f5b8/GitExtUtils/GitUI/Theming/ColorHelper.cs#L68), [AdaptBackColor()](https://github.com/gitextensions/gitextensions/blob/2d9d428e7582b54738efdfb4f0b29f42db48f5b8/GitExtUtils/GitUI/Theming/ColorHelper.cs#L71), [SetForeColorForBackColor()](https://github.com/gitextensions/gitextensions/blob/2d9d428e7582b54738efdfb4f0b29f42db48f5b8/GitExtUtils/GitUI/Theming/ColorHelper.cs#L36) helper methods.

# Implementation details

### Overriding winapi calls

To achieve near complete color customization within .NET application, one has to override certain winapi calls in scope of application process, namely some functions from [uxtheme.h](https://docs.microsoft.com/en-us/windows/win32/api/uxtheme/), 
also [GetSysColor](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getsyscolor) and
[GetSysColorBrush](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getsyscolorbrush) from winuser.h.
The overrides are located in [Win32ThemeHooks](https://github.com/gitextensions/gitextensions/blob/master/GitUI/Theming/Win32ThemeHooks.cs) class.
For instance, whenever [GetSysColor](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getsyscolor) is called, from managed or unmanaged code, `Win32ThemeHooks` intercepts the call and returns customized color value from [ThemeManager](https://github.com/gitextensions/gitextensions/blob/master/GitUI/Theming/ThemeManager.cs)

### Restart required to change theme

Application colors and styles can only be properly adjusted once at startup, which user is [notified](https://user-images.githubusercontent.com/12046452/71298738-96ca5680-239a-11ea-9d9d-499b684558f2.png) about when theme settings are changed.

#### Live preview of changed colors

Creating or modifying theme would be very tedious if restart was needed to observe any change, so the effects of changes are partially visible "live" as long as `Color scheme editor` window is open.

1. Open settings page `Appearance / Colors`
2. Click `Edit` button in Color Scheme groupbox. Color scheme editor window is opened, non-modally.
3. To interact with application close settings dialog by clicking `OK` button.