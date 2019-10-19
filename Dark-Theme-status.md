# Background
Theming is difficult to achieve in Git Extensions as there is no general way to override the Windows system colors. Some GUI controls are very hard to theme.

Git Extensions 3.2 uses a dark theme for the UI if a dark theme is used in Windows (this can be setup with WindowsBlinds). This basically adjusts colors that GE can adjust to be reasonable.

The PR #7213 (planned for GE 3.3) adds theming also if the Windows theme is not dark by overriding WinForms controls by different tricks (and adjusts GE own colors). This can be used to have more than a dark and a light theme, but currently the focus is to make the dark theme supplied with GE reasonable good looking.

This Wiki page lists the current status and what can be done to address them. It is not intended as a place for questions and answers (see PRs/issues for that). Please edit this page to match the status in the latest development branch related to this (#7213 will be followed by other PRs). If there are obvious shortcomings when the feature is released, this should be documented in the official documentation.

# Status
All screenshots are not updated yet

### Title bar
![image](https://user-images.githubusercontent.com/6248932/67149900-5cb4d980-f2b1-11e9-8ae8-8a7c9fb10abd.png)

The title bar follows the Windows settings

### Browse
(Tab control is now fixed).

![image](https://user-images.githubusercontent.com/12046452/66968036-d4a1ba80-f08b-11e9-9cfa-7c812b851cee.png)

ListViewGroupHeader
===================
Possible solution
-----------------
The fix should be doable by hanldling WM_PAINT message in \GitUI\UserControls\ExListView.cs:340
```csharp
protected override void WndProc(ref Message m)
```

Links in RichTextBox
====================

Implementation:
`\GitUI\Editor\RichTextBoxXhtmlSupportExtension.cs:1270`
```csharp
// apply links style
var ncf = new CHARFORMAT(CFM.LINK, CFE.LINK);
ncf.cbSize = Marshal.SizeOf(ncf);
foreach (var (start, length) in cs.links)
{
  rtb.Select(start, length);
  SetCharFormat(handleRef, ncf);
}
```
`CFM.LINK` formatting cannot be modified, any color/effect changes added above the link do not affect its appearance.

Possible solution
-----------------

Notice that `RichTextBoxXhtmlSupportExtension.GetLink()` does not require `CFM.LINK` formatting.
That is, given mouse position we can in principle tell which link mouse cursor is pointing at the moment.
So link behavior can be re-implemented manually:
- Do not use `CFM.LINK`, apply explicit formatting instead (foreground color, underline). 
- Manually Change mouse cursor to Pointer when hovering over the link
- Fire `RichTextBox` `LinkClicked` event by using Reflection, when user clicks.
If not possible, replace `LinkClicked` with our custom event.


![image](https://user-images.githubusercontent.com/12046452/66968089-1fbbcd80-f08c-11e9-87ef-b0158a08d63b.png)

![image](https://user-images.githubusercontent.com/12046452/67136545-4fa3d600-f230-11e9-81c4-22fbbfe138ce.png)

![image](https://user-images.githubusercontent.com/12046452/66968255-e6379200-f08c-11e9-8c72-6490e405d1cc.png)

#### Icons

GH icon with dark theme

![image](https://user-images.githubusercontent.com/6248932/67149977-2461cb00-f2b2-11e9-9f48-33c5cb5c456c.png)

Hard to see with dark background

![image](https://user-images.githubusercontent.com/6248932/67150469-1a42cb00-f2b8-11e9-9a8d-d544f10f7dd9.png)

Extra white dots at some icons

Sidepanel

![image](https://user-images.githubusercontent.com/6248932/67150005-5b37e100-f2b2-11e9-902f-601983763004.png)

File History

![image](https://user-images.githubusercontent.com/6248932/67150093-92f35880-f2b3-11e9-88ad-329c5a249a2b.png)

Diff form

![image](https://user-images.githubusercontent.com/6248932/67150128-efef0e80-f2b3-11e9-992c-60a9f7f8fb75.png)

#### Hard to see texts

Popups

![image](https://user-images.githubusercontent.com/6248932/67150210-e9ad6200-f2b4-11e9-9678-766b827dda9b.png)

Push


![image](https://user-images.githubusercontent.com/6248932/67150319-44938900-f2b6-11e9-9dc5-20bf53cb392f.png)

##### Other

Some panels flash brightly at first opening (did not note which)

##### Column headers

General

![image](https://user-images.githubusercontent.com/6248932/67150253-9982cf80-f2b5-11e9-9511-0483bb7f06cb.png)

#### Builtin help

Separate images needed

![image](https://user-images.githubusercontent.com/6248932/67150298-157d1780-f2b6-11e9-8268-9bec0cabbd6a.png)





