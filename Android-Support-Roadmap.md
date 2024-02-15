## Development Status

Recently ImRAD was enhanced to generate GUI code for Android devices. Although ImGui officially supports Android platform it is a minimal effort approach and it has very rough edges out of the box. 

ImRAD supplies additional routines both in *imrad.h* and in *MainActivity.java* which fix important usability issues and add new functionality such as scrolling by dragging and animations.

This wiki page will be used as a list of implemented and planned android features so one can get idea what is already working and what is planned.

## ImGui Fixes

There are few important fixes which need to be applied against current ImGui (master/docking) branch. There were reported but not merged for some reasons so you need to apply it manually. You could also vote for the issue on github to raise its importance for the ImGui maintainer:

* [#6627](https://github.com/ocornut/imgui/issues/6627) - buttons are rendered as clicked after being released. As suggested adding additional `io.AddMousePosEvent(-FLT_MAX, -FLT_MAX)` call fixes the issue.

## Android Features

TODO: pictures

### General

* [X] [generate main.cpp, MainActivity.java, AndroidManifest.xml](https://github.com/tpecholt/imrad/assets/1256102/55d132f9-d593-4a1e-b127-39e1fd947f74)

* [X] generate Material font loading code 

* [ ] generate code to check/request for Android permissions which is often needed

* [X] generate GUI code which is DPI independent

* [X] respect display margins and rotated screen

* [ ] set minimal window size for InputTextMultiline, Child to avoid reducing window to a line

### Look & Feel

* [X] scroll Table content by dragging

* [X] scroll Child content by dragging

* [ ] scrolling animation after end of dragging

* [X] hide Table/Child scrollbars when not dragged

* [X] anchor popup windows to the side of an activity

* [X] animate popup windows

* [X] move popup window by dragging

* [ ] maximize popup window by dragging

* [ ] animate activity transitions

* [ ] drop down menu buttons

* [ ] animate drop down menu

* [ ] when on-screen keyboard is shown scroll content to ensure current widget stays visible

### IME

* [X] replace stock ImGui character input on Android. It's not reliable and doesn't work with certain HW keyboards

* [X] support IME keyboard options

* [X] react on keyboard action button

* [ ] show native TextEdit in place of ImGui Input to support all IME features such as text prediction, cursor zoom, cursor color etc.
