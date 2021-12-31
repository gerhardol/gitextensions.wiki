# Background

Theming is difficult to achieve in Git Extensions as there is no general way to override the Windows system colors. Some GUI controls in WinForms are very hard to theme.

Git Extensions from 3.2 uses a dark theme for the UI if a dark theme is used in Windows (this can be setup with WindowsBlinds). This basically adjusts colors that GE can adjust to be reasonable.

Git Extensions 3.4 and 3.5 (but not later) (primarily in https://github.com/gitextensions/gitextensions/pull/7213 as well as #7540) adds theming also if the Windows theme is not dark by overriding WinForms controls by different tricks (and adjusts GE own colors). This can be used to have more than a dark and a light theme, but currently the focus is to make the dark theme supplied with GE good looking.

Git Extensions 4.0 uses .NET 5 and the way theming is applied to 3.5 is no longer possible. It is therefore not possible to change system colors (like form background etc) only application colors (like branch labels in the revision grid) similar to Git Extensions before 3.4.
This is tracked in [#9191](https://github.com/gitextensions/gitextensions/issues/9191), alternative possibilities are investigated.

This Wiki page lists the current status (and possibly what can be done to address them). It is not intended as a place for questions and answers (see PRs/issues for that). Please edit this page to match the status in the latest development branch related to this. If there are obvious shortcomings when the feature is released, this should be documented in the official documentation.

### Console emulation

The console style is set in _Detailed/Browse repository window_.

# Known Issues

All screenshots may not be completely matched to latest version

### Other

#### No theme for popups

This by design, similar to for instance Visual Studio.

![image](https://user-images.githubusercontent.com/6248932/67440953-38cbfd80-f5fb-11e9-9031-0d049cb07caf.png)

#### Bright disabled ComboBox

![image](https://user-images.githubusercontent.com/6248932/69000255-009f9e00-08cd-11ea-865f-844ee376c601.png)

#### Flashing bright background

Some panels flash brightly at first opening, for instance ConEmu

#### Scrollbars in Console Emulator is bright

ConEmu cannot be themed currently.

#### Bright (or system-defined) buttons color after changing DPI

![2020-09-29_13-42-03](https://user-images.githubusercontent.com/12046452/94548881-0b032600-025a-11eb-9f21-e0f5042bd834.jpg)

Restarting *Git Extensions* should help. Similar effect should be possible after changing Windows theme.

## Dark theme compatibility guidelines

### Adapting bitmaps

Bitmaps with significant grayscale share may need to be adjusted for dark theme, use [AdaptLightness()](https://github.com/gitextensions/gitextensions/blob/master/GitExtUtils/GitUI/Theming/ColorHelper.cs#L162) helper method.

### Fix semi-transparent icon borders

Image lists must have `ColorDepth = ColorDepth.Depth32Bit` otherwise the icons will be rendered with visual artifacts on semi-transparent borders.

```csharp
new ImageList
{
  ColorDepth = ColorDepth.Depth32Bit
};
```

### Adapting individual colors

Whenever new code uses .NET classes `SystemColors`, `SystemBrushes` or `SystemPens`, it is dark-theme-compatible. Other colors can be dynamically adjusted to dark theme by using [AdaptTextColor()](https://github.com/gitextensions/gitextensions/blob/master/GitExtUtils/GitUI/Theming/ColorHelper.cs#L68), [AdaptBackColor()](https://github.com/gitextensions/gitextensions/blob/master/GitExtUtils/GitUI/Theming/ColorHelper.cs#L71), [SetForeColorForBackColor()](https://github.com/gitextensions/gitextensions/blob/master/GitExtUtils/GitUI/Theming/ColorHelper.cs#L36) helper methods.

## Implementation details

### Overriding winapi calls

To achieve near complete color customization within .NET application, one has to override certain winapi calls in scope of application process, namely some functions from [uxtheme.h](https://docs.microsoft.com/en-us/windows/win32/api/uxtheme/), 
also [GetSysColor](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getsyscolor) and
[GetSysColorBrush](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getsyscolorbrush) from winuser.h.
The overrides are located in [Win32ThemeHooks](https://github.com/gitextensions/gitextensions/blob/master/GitUI/Theming/Win32ThemeHooks.cs) class.
For instance, whenever [GetSysColor](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getsyscolor) is called, from managed or unmanaged code, [Win32ThemeHooks](https://github.com/gitextensions/gitextensions/blob/master/GitUI/Theming/Win32ThemeHooks.cs) intercepts the call and returns customized color value from [Theme](https://github.com/gitextensions/gitextensions/blob/master/GitExtUtils/GitUI/Theming/Theme.cs)

Overrides related to specific controls or control parts are implemented in [ThemeRenderer](https://github.com/gitextensions/gitextensions/blob/master/GitUI/Theming/Renderers/ThemeRenderer.cs) inheritors, such as [ScrollBar renderer](https://github.com/gitextensions/gitextensions/blob/master/GitUI/Theming/Renderers/ScrollBarRenderer.cs)

#### Further tweaking theme overrides

The difficult part in overriding theme-related winapi calls is to figure out the constants CLASS, PART and STATE from [MSDN docs on theming](https://docs.microsoft.com/ru-ru/windows/win32/controls/parts-and-states) which are relevant to your goal.

One great tool to help with this is [Theme explorer](https://github.com/mity/theme-explorer).

Suppose you want to override how ListView column right border is rendered.

![image](https://user-images.githubusercontent.com/12046452/108638675-664fe200-74a1-11eb-9ef9-85dbea2ccef8.png)

because in dark theme it does not look as desired:

![image](https://user-images.githubusercontent.com/12046452/108638782-fd1c9e80-74a1-11eb-97a5-5f9d2e3e8714.png)

Run Theme Explorer

![image](https://user-images.githubusercontent.com/12046452/108638622-27ba2780-74a1-11eb-8af2-c85266705c93.png)

ListView [Explorer] -> ColumnDetails looks like what we need.

To test our guess, we add to [`ListViewRenderer.cs`](https://github.com/gitextensions/gitextensions/blob/892ce08564b613c5cdc3a99bfa1ef23a4c547f5e/GitUI/Theming/Renderers/ListViewRenderer.cs), method `RenderBackground`

```
case Parts.LVP_COLUMNDETAIL:
  ctx.Graphics.FillRectangle(Brushes.Magenta, prect);
  return Handled;
```

Run *Git Extensions*, see what's changed:

![image](https://user-images.githubusercontent.com/12046452/108638920-bed3af00-74a2-11eb-9067-bfeb9797470c.png)

Luck did not fail us this time! What's left is mechanical work to actually paint the thing the desired way.

### Restart required to change theme

Application colors and styles can only be properly adjusted once at startup. Color settings page notifies the user about it when color scheme changes.