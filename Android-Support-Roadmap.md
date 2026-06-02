## Development Status

ImRAD was enhanced to generate GUI code for Android devices. Although ImGui officially supports Android platform it is a minimal effort approach and it has many rough edges out of the box. It is not enough to build a usable app on its own.

To improve on that ImRAD supplies additional functionality both in *imrad.h* and in *MainActivity.java* which fix important usability issues like text input and adds new features such as scrolling by dragging, long press event and animations.

This wiki page will be used as a list of implemented and planned android features so one can get an idea of what is already working and what lays ahead.

## ImGui Fixes

There are few important fixes which need to be applied against current ImGui (master/docking) branch. They were reported but not merged for some reasons so you need to apply it manually:

* [#6627](https://github.com/ocornut/imgui/issues/6627) - buttons are rendered as clicked after being released. As suggested adding additional `io.AddMousePosEvent(-FLT_MAX, -FLT_MAX)` call fixes the issue.

There are some usability issues too:

* ~[#7031](https://github.com/ocornut/imgui/issues/7031) - Input text cursor issues~
* ~[#8632](https://github.com/ocornut/imgui/issues/8632) - Hovering state in drag & drop~

You could vote for the issues above to raise their importance for the ImGui maintainer.

## Android Features

### General

* [X] generate main.cpp, CMakeLists.txt, MainActivity.java, AndroidManifest.xml from the menu

* [X] generate GUI code which is DPI independent

* [X] respect display margins and rotated screen
    * [X] detection of NavBar / StatusBar / keyboard areas and WorkRect calculation

### Look & Feel

* [ ] support scrolling by dragging

    * [X] Activity

    * [X] Table

    * [X] Child

    * [X] hide scrollbars when not dragged

    * [X] implement Table refresh button

    * [ ] don't deactivate current Input when dragging

    * [ ] residual scrolling after end of dragging

* [ ] add animations 

    * [X] activity (Slide-In)
    
    * [X] popup windows (Slide-In)

    * [X] move popup window by dragging

    * [ ] support maximizing/minimizing popup window by dragging

    * [ ] animate menu appearance

    * [ ] animate widget size when visibility changes

* [X] allow to anchor popup windows to the side of an activity

* [X] drop down menu automatic position and pivot

* [X] long press event (Selectable), generate haptic feedback

### IME

* [X] replace stock ImGui character input on Android. It's not reliable and doesn't work with certain HW keyboards

* [X] support IME keyboard options (keyboard type)

* [X] support keyboard action buttons

* [ ] when on-screen keyboard is shown scroll content to ensure current widget stays visible

* [ ] show native TextEdit in place of ImGui Input to support all IME features such as text prediction, cursor zoom, voice input etc.

### Import new widgets (low prio) 

* [ ] Toggle button

* [ ] Circular progress Indicator

* [ ] Popup window Grip button

### Things which are out of scope

* [ ] advanced animations such as stretching table items when scroll position is at the beginning/end, radial filling of an item from a place of a touch etc.
