The goal of this tutorial is to learn about dialog styling. Let's say we want to design Windows 11 Security dialog. 

This is a screenshot of how it is supposed to look:

![image](https://github.com/tpecholt/imrad/assets/1256102/31e0da7d-919b-4e22-8d99-6ac2eb3eb5fc)


This is obviously different from ImGui standard Ligt/Dark/Classic styles so we need to create a new style. ImRAD supports custom styles stored in INI files. The required functionality is implemented in `imrad.h` - there are `LoadStyle` and `SaveStyle` functions. By creating a new style in an INI file it will be possible to use it both by ImRAD and later in your program too.

## Create a new style

Open ImRAD and create a new modal popup (Ctrl+N).

In ImRAD a *style* is a part of a *configuration*. Configurations let you design UI variants like for different platforms or screen rotations. While configurations are specific to the designed window the styles are stored independently as INI files inside the `style/` folder and can be shared by many windows. In this tutorial we keep the default window configuration but we generate a new style for it.

In the toolbar open the Configuration combo box and select Configuration Manager. Click on the New style button. Enter "win11" for a style name and base it on the stock "Dark" style. Ensure the new style is selected for the current configuration. Close the configuration manager. New file "win11.ini" should be created in the `style/` folder. You can quickly open current style for edits by clicking the palette icon next to the configuration combo. Modifications should be picked up immediately as ImRAD watches for changes in the style folder.

<img width="299" height="96" alt="image" src="https://github.com/user-attachments/assets/af7f546e-04b2-495e-a533-90c9a4b04b2e" />
<br><br>

> In an older versions of ImRAD the configurations were not present so you would select the style directly from the toolbar.

If you inspect the generated file you find **colors**, **variables**, **fonts** and **imrad.colors** sections. **Colors** and **variables** directly follow `ImGuiStyle` fields. **fonts** section describes fonts used by the window. **imrad.colors** section defines some additional colors which will be used by ImRAD designer for hovering, selecting or positioning new item. This is because these colors depend on the style colors used.

### Colors section

For purpose of this dialog we need to modify `WindowBg`, `ChildBg`, `TitleBgActive` and `Button` colors. Use some color picking tool to find out exact RGB values for these two colors. Then set:
```
WindowBg = 32 32 32 255 
ChildBg = 43 43 43 255
TitleBgActive = 32 32 32 255
Button = 43 43 43 255
...
```
There is a blue link text color used as well but setting Text to blue would make all texts appear blue so we will set it to blue individually later.

### Variables section

To get rounded corners ensure WindowRounding (but not ChildRounding) is set:
```
WindowRounding = 10
ChildRounding = 0
```
When looking at the dialog all content but the middle child section uses extensive window padding. The child section which we are going to use for the middle part of the dialog (in lighter grey) actually extends to the window borders from left and right side so that means zero padding. There are several ways how to achieve this effect: 
1. We can set zero `WindowPadding` and use manual indentation for widgets later. Indentation and spacing is easy to set but it's not that easy to set padding on right and bottom side. For that we would need to insert dummy widgets which makes it more complicated.
2. Use extensive `WindowPadding` but set the child section to ignore outer padding. That means no manual indentation/spacing and dummy widgets are needed.

We go for option two.
<br>
```
WindowPadding = 30 20
``` 

### Fonts section
We are going to use Roboto-Medium and Roboto-Bold fonts - they should be present in the *style* folder already. If they are not there download it as they are free to use.

We need to add corresponding font descriptions to the fonts section. When looking at the windows dialog title the basic dialog font is rather small so set it that way (code name of the default font doesn't matter, the first font listed will be taken as default):
```
Default = "Roboto-Medium.ttf" size 15
``` 
Next define a bold variant:
```
Bold = "Roboto-Bold.ttf" size 15
```

> Note: ImGui allows merging multiple fonts into one for example you can load Roboto and merge FontAwesome into it. This way you get access to FontAwesome icons without a need to swap fonts. `ImRad::LoadStyle` supports this as well see the android.ini style for an inspiration.

### imrad.colors section

Experiment with `Hovered`, `Selected`, `DrawArgs` and `Snap1-5` colors to get a sensible ImRAD experience.

<br>

## Designing the dialog 

### High level layout

Set the dialog size to *520, 480*. Set the window title to *Windows Security*. You can add few leading spaces to move the title to the right a bit.

Proceed top-down, left to right and place corresponding `Text` and `Child` widgets to achieve the structure similar to the picture below. Enter the text content without setting any other properties - we will do that later. After you insert first Text widget select its text property and enter the label. After inserting second and subsequent text widgets you don't need to select property again just type the new label.

![image](https://github.com/tpecholt/imrad/assets/1256102/c05fa393-0d61-495f-90b0-9236d3be6b25)

Set Child's **outerPadding** to false. That will cause the parent window padding to be ignored and child window will stretch to the dialog borders so there will be no gap. The property is the *Appearance* section:

<img width="312" height="85" alt="image" src="https://github.com/user-attachments/assets/1845fbd5-d881-417f-8d22-c3e98c73ca30" />

<br>

### Apply fonts and spacing

Next set Text `wrap` when needed. Set bold font variant and increased font size where appropriate by using the `font` property. Then apply `spacing` where  required. Spacing can be either vertical or horizontal depending on `sameLine` property of the current widget. Child window should specify `size_x = -1` (which means use all available width) and `size_y = -90` to leave a space for dialog buttons. Set the link text color to blue.

The dialog now looks like this:

![image](https://github.com/tpecholt/imrad/assets/1256102/5ba90636-4dd5-4d60-8a4f-b0822193161e)


### Dialog buttons

Insert Allow and Cancel buttons below the child section. Both buttons should stretch with the dialog but leave certain space around. One way to achieve this is to use box sizers by setting both buttons to stretch mode. Other way to achieve this as used in this tutorial is to use an invisible `Table` widget as a layout mechanism. We can use the horizontal layout helper from the toolbar which will generate table layout for us:

![image](https://github.com/tpecholt/imrad/assets/1256102/409b6220-eeeb-49eb-8c3a-d45139d24659)

Here we use regular alignment and double spacing. In the Hierarchy tree you can see Table widget was generated.

After buttons are positioned set their `size_x = -1`. That will cause the buttons to take all available space. Set their `size_y = 35`. Try to resize the window with mouse to see the buttons react as desired. 

Because the dialog is modal it is good to set the `ModalResult` property for both buttons. Setting it will close the dialog and return appropriate code in the dialog callback so the app can react on it.
<br>

Finally dialog looks like this:

![image](https://github.com/tpecholt/imrad/assets/1256102/8518bbe0-b25b-4dc6-8584-814cf9e33fd4)

## Usage

### Basic usage

Save the designed dialog under a suitable name such as *win_security_dlg.h*. By doing so ImRAD will also create *win_security_dlg.cpp* and it will name the dialog class as `WinSecurityDlg` and the dialog global variable as `winSecurityDlg` (you can still rename the variable and the class name by using Class Wizard). Include generated header file in your main.cpp and compile generated cpp file alongside your project. Call `winSecurityDlg.Draw()` in your drawing loop (this has to be done even when dialog is currently hidden). To invoke the dialog call `winSecurityDlg.OpenPopup()`.

### Applying created style in your app

As mentioned before the style INI file can also be loaded from your app. Copy the INI style from ImRAD folder to your app folder and use following code:
```cpp
ImRad::LoadStyle("win11.ini");
```
That should do the trick.

In the next part we will look at how to show and hide additional dialog content upon pressing the *Show more* text.