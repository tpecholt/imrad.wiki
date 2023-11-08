UPDATED 11/08/23

## Android Support

As ImGui contains an Android backend implementation ImRAD added support for Android Activities as well. I never liked Android UI development because the Java APIs were too messy so ImGui seems like a good idea. The support is currently experimental as there are some remaining issues to solve but you can already create functional android apps. 

In this tutorial I demonstrate how to create a simple Android app and discuss what more is needed or missing.

## Choosing the right IDE

For developing for android we need an IDE which is able to target ARM devices, compile APK, run the code in Android emulator and deploy it to the device.

### Visual Studio 2022

On Windows Visual Studio is my IDE of choice and I knew it also contains support for developing on Android so I was naturally inclined to try it out. In VS 2022 installer there is an option for "Mobile development with C++". I installed it and tried to use it but I didn't get very far. There were many issues like error saying Android SDK license agreements were not accepted so open SDK manager but SDK manager is not available from Tools/Android Tools menu and the SDK installation seemed incomplete. Then the wrong version of java was chosen although VS installed newer version so JAVA_HOME had to be specified. Then Native activity which I wanted to use was not available. There are some youtube tutorials from this year but they talk about Native Activity with Ant and all Ant templates were removed in some recent VS update without replacement for gradle alternative. Honestly it looks like VS android support is driven by management who doesn't have clear understanding about developer needs so strange decisions are taken. Fortunately better alternative exist.

### Android Studio

Unlike VS Android Studio worked from the beginning without a major issue. You can even set key mapping to VS mode to make it more familiar. The android emulator starts really fast. Even deployment to the device is fast and you can connect your phone for debugging via USB or WiFi (but that didn't always work for me). Things like creating assets directory are easily done from popup menus. It even supports CMake so it's not really necessary to touch gradle at all.

## Android App Structure

Although it may be possible to develop Native Activity in 100% C++ I advise against it. Calling complicated java API through JNI is no fun and quickly becomes tedious to write. Therefore it's better to implement Native Activity stub in Java (or Kotlin). So you will have:

* Java activity class with a few important methods to wrap the desired functionality behind simple API which can be called easily through JNI. 

* Android manifest with certain options set. 

* C++ shared library built by CMake. This library should contain *main.cpp* with ImGui initialization, *ImGui source* codes and *Activity classes* designed by ImRAD.

main.cpp code, java activity code and android manifest can be generated automatically within ImRAD by choosing the last option from the New File Menu. C++ Activity class code can be designed by using the Activity - Android option. Be sure to move these files to their appropriate directories (in java package name and directory structure has to match).

![image](https://github.com/tpecholt/imrad/assets/1256102/97b6d453-cba2-4e76-a5c2-00bedeb12f18)

### MainActivity.java

Generated code is based on the original ImGui android [example](https://github.com/ocornut/imgui/blob/master/examples/example_android_opengl3/android/app/src/main/java/MainActivity.kt) but extended with additional functionality and fixes.

Generated MainActivity class contains:

* Code to load the C++ shared object library

* `showSoftInput()` - code for showing or hiding the soft keyboard. The code is able to show different types of keyboards such as for standard, number input and decimal input keyboard. This is achieved by creating an invisible TextEdit, setting its KeyListener and activating it before keyboard is shown. Different IME types are currently not reported by the generated ImRAD code but it will be added. More needs to be done to support other features such as text prediction.

* `dispatchKeyEvent()` - to correctly catch input of unicode characters `getUnicodeChar()` needs to be called and this is available only in java API so we do it here and store the characters in the queue. In my case for certain characters with diacritics ACTION_MULTIPLE was fired so I tried to process it as well.

* `getDpi()` - returns screen DPI for ImGui UI scaling. Scaling is enabled by using dp units instead of pixel units. Dp units are the default for android activities.

  on Android dp units usually refer to the dimensions of a pixel on 160 DPI device. With higher DPI dp gets greater than 1 pixel so that the dimensions stay the same. In ImRAD I calculate the scaling factor according to 120 DPI screen because that the default for laptops where ImRAD will be normally used. The scaling factor is saved under `ImGui::GetIO().UserData->dpiScale` and you can calculate your scaling factor any time.

* `showMessage()` - shows a toast message, e.g. informational message which disappears in few seconds. This can be handy.

* `pollUnicodeChar()` - returns the unicode character press from the queue.

* `OnKeyboardShown()` - although in C++ code we show or hide the keyboard when desired (based on `io.WantTextInput` value) it is possible the user dismissed the keyboard by pressing the back button. This callback implemented in C++ will be called to react on that (further enhancements like keeping the keyboard hidden but show it as soon as different input control gets focused should be implemented). As there is no direct way to know keyboard shown status the code installs `GlobalLayoutListener` and reacts on visible display frame changes.

* `onConfigurationChanged()` - called when screen rotation changes. C++ code will be notified since screen rotation implies drawing clipping rectangle change.

### AndroidManifest.xml

This is a standard android manifest with few important options:

* `icons`, `label` - specify this for your app

* `activity/name` - dotted name of the Java activity class

* `activity/theme` such as `@android:style/Theme.NoTitleBar.Fullscreen`. This will let the app to draw to the whole screen minus the title bar on top.

* `meta-data/android.app.lib_name` - specifies the name of the C++ shared object (without the `lib` prefix)

### Shared library 

#### main.cpp

Generated main.cpp is based on the [original](https://github.com/ocornut/imgui/blob/master/examples/example_android_opengl3/main.cpp) example but extended with more functionality.

TODO

#### ImGui

Official ImGui already contains Android OpenGL3 backend so we use it here. There are however some known issues:

* buttons rendered as clicked after being released - described [here](https://github.com/ocornut/imgui/issues/6627). As suggested adding
additional `io.AddMousePosEvent(-FLT_MAX, -FLT_MAX);` call fixes the issue. The fix remains to be merged into the master branch.

* content scrolling without scrollbars - discussed [here](https://github.com/ocornut/imgui/issues/6854)
  
#### Activity classes

Add files generated by ImRAD. Usage of an activity class is similar to other window classes generated by ImRAD. But there are two differences:

* UI scaling - the UI should be designed using the `dp` units. This way it becomes DPI aware so the dimensions of widgets used on different phones will be approximately equal. If you use the generated main.cpp same scaling factor will be used to adjust font sizes during font loading time and for ImGui style dimensions as well.

  For widgets expanding to the right or bottom edge of the activity use `size = -1` as usual.

* Currently no Open, Close methods - there should be probably only one activity shown at the time. So for each Open the previous activity needs to be Closed. It would be better to have Open() doing close of the previous activity automatically. I will think of a possible solution here.

## Final Looks

![screen](https://github.com/tpecholt/imrad/assets/1256102/0022d2aa-f358-4a02-a71f-199cb767d4c7)
