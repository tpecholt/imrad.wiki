## Development Status

ImRAD was enhanced to generate GUI code for Android devices. Although ImGui officially supports Android platform it is a minimal effort approach and it has very rough edges out of the box. 

ImRAD supplies additional functionality both in *imrad.h* and in *MainActivity.java* which fix important usability issues like text input and adds new features such as scrolling by dragging, long press event and animations.

This wiki page will be used as a list of implemented and planned android features so one can get idea what is already working and what is ahead.

## ImGui Fixes

There are few important fixes which need to be applied against current ImGui (master/docking) branch. They were reported but not merged for some reasons so you need to apply it manually:

* [#6627](https://github.com/ocornut/imgui/issues/6627) - buttons are rendered as clicked after being released. As suggested adding additional `io.AddMousePosEvent(-FLT_MAX, -FLT_MAX)` call fixes the issue.

There are some usability issues too:

* ~[#7031](https://github.com/ocornut/imgui/issues/7031) - Input text cursor issues~
* [#7871](https://github.com/ocornut/imgui/issues/7871) - TabBar common style
* ~[#8632](https://github.com/ocornut/imgui/issues/8632) - Hovering state in drag & drop~

You could vote for the issues above to raise their importance for the ImGui maintainer.

## Android Features

### General

* [X] generate main.cpp, CMakeLists.txt, MainActivity.java, AndroidManifest.xml from the menu

* [X] generate Material font loading code 

* [ ] generate code to check/request for Android permissions which is often needed

* [X] generate GUI code which is DPI independent

* [X] respect display margins and rotated screen

* [ ] better detection of NavBar / StatusBar areas and displayRect calculation

### Look & Feel

* [X] support scrolling Table content by dragging

* [ ] residual scrolling after end of dragging

* [X] implement Table refresh button

* [X] support scrolling Child content by dragging

* [ ] allow to scroll activity content by dragging

* [X] hide scrollbars when not dragged

* [X] allow to anchor popup windows to the side of an activity

* [X] animate popup windows

* [X] move popup window by dragging

* [ ] support maximizing popup window by dragging

* [X] animate activity transitions (SlideIn)

* [X] drop down menu buttons

* [ ] animate drop down menu appearance

* [ ] animate widget size when visibility changes

* [ ] when on-screen keyboard is shown scroll content to ensure current widget stays visible

* [X] add long press event (Selectable), generate haptic feedback

* [ ] set minimal window size for InputTextMultiline, Child to avoid reducing window to a line

* [ ] don't automatically resize activity window when keyboard is shown but find how to anchor selected widgets to it

### IME

* [X] replace stock ImGui character input on Android. It's not reliable and doesn't work with certain HW keyboards

* [X] support IME keyboard options (keyboard type)

* [X] support keyboard action buttons

* [ ] show native TextEdit in place of ImGui Input to support all IME features such as text prediction, cursor zoom, voice input etc.

### Implement or import new widgets

* [ ] Toggle button

* [ ] Circular progress Indicator

* [ ] Popup window Grip button

### Things which are out of scope

* [ ] advanced animation such as stretching table items when scroll position is at the beginning/end, radial filling of an item from a place of a touch etc.
