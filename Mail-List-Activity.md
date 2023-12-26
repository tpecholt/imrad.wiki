## Overview

In this tutorial I will demonstrate some typical UI scenarios which you encounter while designing your Android app. Namely the side panel, toolbar and buttons swap, table with records, row selection and slide scrolling and an overlay button.

Since this example involves more laborious UI I will try to keep the description concise.

For basic understanding and Android project setup please follow the [previous tutorial](./Android-Activity)

## Designing the UI

### Initial Setup

We can start by creating an `Activity` window. Units should be set to `dp` which means density independent pixel e.g. pixel whose actual dimension will be adjusted depending on the device DPI. 

To be able to see the android icons while designing we need to create a new style with icon font loaded first. So clone the dark style and give it a name "android". Locate the style INI file in the *ImRad/style* directory. Check that the google icon fonts exist in the same directory (`MaterialIcons-Regular.ttf`) and if not download it from the internet. Next open the `android.ini` and modify it. You can experiment with colors for example I set these few colors:

```
Text = 225 227 223 255
TextDisabled = 166 172 167 255
WindowBg = 26 26 26 255
FrameBg = 39 47 42 255
Button = 39 47 42 255 
```

But what we really need is to specify our fonts. First the default font should be `Roboto-Regular` size 18. After that specify the `MaterialIcons-Regular` font under the same name so it gets merged into one. For icon fonts you need to specify icon ranges and in this case specify also the glyph offset so that the icons will look centered in the buttons:
```
[fonts]
Default = "Roboto-Regular.ttf" size 18
Default = "MaterialIcons-Regular.ttf" size 18 range 57344 63743 goffset 0 4
```

Because our UI requires more fonts add H1 and small variants:
```
H1 = "Roboto-Regular.ttf" size 21
H1 = "MaterialIcons-Regular.ttf" size 21 range 57344 63743 goffset 0 4
Small = "Roboto-Regular.ttf" size 16
```
By doing this ImRAD will be able to load the fonts and use them during designing. The fonts will also be pulled in the generated code - see the `Push/PopFont` calls later.


### Activity Layout

For our activity we want the top panel to work in two modes according to the pictures below:

**Search mode**

![search-mode](https://github.com/tpecholt/imrad/assets/1256102/3a296d7c-6fb1-4600-a852-91b4264c4e8e)

Furthermore the icon on right side should change from voice input to delete all when any character is typed.

**Selection mode**

![selection-mode](https://github.com/tpecholt/imrad/assets/1256102/8b6750c5-71a8-4efa-a539-dc120fc4e890)

Here the number represents the number of records selected and when it goes back to zero it should automatically switch to the search mode.

Below the panels is a Table widget with records like this:

![record-row](https://github.com/tpecholt/imrad/assets/1256102/b2665584-31f9-4321-87c7-4409cd4e8d7f)

.

### Search Mode Panel

First insert a *Child* widget. Inside it place left *Button*, search *Input* and two more *Buttons* so the resulting structure looks like this

![image](https://github.com/tpecholt/imrad/assets/1256102/5f95f2a7-c4bb-4e30-aa4f-18be212ff0e2)

These properties should be set:

* Child
  * style.color = FrameBg
  * style.padding = 8 7
  * style.spacing = 12 15
  * style.rounding = 20 
  * flags = Border | AlwaysUseWindowPadding | AlwaysAutoResize | AutoResizeY (so that the child window will fit to its content height)
  * windowFlags = NoScrollbar
  * size_x = -1 (take all available width)
  * size_y = 0 (determine height from the content (AutoResizeY))
  * visible = !numSelected (create a new varible numSelected, this panel is visible only when nothing is selected)
* Left Button
  * style.button = invisible
  * style.rounding = 20
  * style.font = H1
  * label (copy and paste the sandwich icon from Character Map)
  * size_x = 0 (default width)
  * size_y = -1 (take all vertical space in the child (minus padding))
* Input
  * style.frameBg = invisible
  * style.font = H1
  * type = ImGuiTextFilter (so it will be easy to use it as a filtering mechanism)
  * fieldName = searchText
  * hint = Search in mail
  * imeType = Default + ImeActionSearch (ImeAction specifies the button on the android soft keyboard. We won't react on it but at least we want to make it clear for the user this input is for searching)
  * forceFocus = focusSearch (create a new class variable "focusSearch". When set to true it will cause this widget to get keyboard focus)
  * size_x = -26 (negative value means constant offset from the right side of the parent window)
* Two Buttons on right
  * very similar to the left button but since only one should be visible we specify a visibility condition 
  * visible = `!searchText.InputBuf[0]` resp. `searchText.InputBuf[0]` (it looks a bit strange because InputBuf is a char array not a string so we can't call methods like size/empty but test the first character for NUL)

### Selection Mode Panel

![image](https://github.com/tpecholt/imrad/assets/1256102/a96e74be-b749-4682-aba4-167c43b78274)

This panel is similar to the previous one so I just point out the differences

* Child
  * style.padding = 4 7
  * style.outerPadding = false (this will cause the panel to ignore the parent window padding and stretch to the sides which is typical for such panels)
  * visible = numSelected (panel is visible when there is a row selection)
* Selectable
  * label = {numSelected} (label is a string property so that the value is a format expression hence we put the variable name inside curly braces)
  * size_x = -40 (maintain 40 dp from right)
  * spacing = 3 (use bigger spacing from the left icon)
* Input
  * this is a dummy widget. We only insert it here to force the panel to have same height as the previous panel so when the panels are switched it won't cause vertical movement of the widgets below
  * style.frameBg = invisible
  * style.font = H1
  * size_x = 10

### Mail List Table

TODO

### Overlay Button

TODO

### Activity Event Handlers

TODO

### Side Panel

TODO

## Final Looks

![screen1](https://github.com/tpecholt/imrad/assets/1256102/5ea33898-925d-4229-ad90-73fe5a9dc02c)
![screen2](https://github.com/tpecholt/imrad/assets/1256102/1ebbe5eb-eb84-4217-b270-7096fd3fa65e)
![left-panel](https://github.com/tpecholt/imrad/assets/1256102/3579cbb6-0f1e-4ce3-b833-5df810ed14d7)


