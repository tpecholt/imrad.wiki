The goal of this tutorial is to learn about dialog styling. Let's say we want to design Windows 11 Security dialog. 

This is a screenshot of how it is supposed to look:

![image](https://github.com/tpecholt/imrad/assets/1256102/31e0da7d-919b-4e22-8d99-6ac2eb3eb5fc)


This is obviously different from ImGui standard Ligt/Dark/Classic styles so we need to create a new style. ImRAD supports custom styles stored in INI files. The required functionality is implemented in `imrad.h` - there are `LoadStyle` and `SaveStyle` functions. By creating a new style in an INI file it will be possible to use it both by ImRAD and later in your program too.

## Create a new style

Let's start by generating an INI file of a default Dark style. You can achieve that from any existing ImGui application. Just set the style to dark and call `ImRad::SaveStyle` function. Alternatively download the complete INI file [here]()

If you inspect the generated file you find **colors**, **variables**, **fonts** and **imrad.colors** sections. **Colors** and **variables** directly follow `ImGuiStyle` fields. **fonts** section describes fonts used in the application. `LoadStyle` will load the fonts and return them in a `std::map` for later use. **imrad.colors** section defines some additional colors which will be used by ImRAD designer for hovering, selecting or positioning new item. This is because these colors should be clearly visible and that obviously depends on the style colors used.

First move the INI file into your *ImRAD/style* folder. 

### Fonts section
We are going to use Roboto-Medium.ttf font - it should be present in the *style* folder already. But we also need a bold version (see the **Publisher** text label). Bold and italic font variants are usually supplied in a separate TTF files. As Roboto is a free google font download a variant called Roboto-Bold.ttf and place it to the *style* folder as well.

We need to add corresponding font descriptions to the fonts section. When looking at the windows dialog title the basic dialog font is rather small so set it that way:
```
Default = "Roboto-Medium.ttf" size 20
``` 
Next define bold and header variants which are used throughout the dialog:
```
Bold = "Roboto-Bold.ttf" size 20
H1 = "Roboto-Medium.ttf" size 32
```

> Note: ImGui allows merging multiple fonts for example you can load Roboto and merge FontAwesome into it. This way you get access to FontAwesome icons without a need to swap fonts. `ImRad::LoadStyle` supports this as well see the test.INI style for an inspiration.

### Colors section

For purpose of this dialog we need to modify `WindowBg`, `ChildBg`, `TitleBgActive` and `Button` colors. Use some color picking tool to find out exact RGB values for these two colors. Then set:
```
WindowBg = 32 32 32 255 
ChildBg = 43 43 43 255
TitleBgActive = 32 32 32 255
Button = 43 43 43 255
...
```
The blue link like text colors are not directly supported by ImGui so we won't define it here.

### Variables section

To get rounded corners ensure WindowRounding (but not ChildRounding) is set:
```
WindowRounding = 10
ChildRounding = 0
```
When looking at the dialog all content but the middle child section uses extensive window padding. The child section which we are going to use for the middle part of the dialog (in lighter grey) actually extends to the window borders from left and right side so that means zero padding. There are several ways how to achieve this effect: 
1. We can set zero WindowPadding and use manual indentation for all other widgets later. 
2. It seems possible to do the inverse and set real window padding with negative indentation for the child section but that would not solve the right child border issue which should also be extended to the window border.
3. Do the inverse and set the window background to light grey and dark grey areas be the child sections. This doesn't work for same reasons as 2. 

It seems we are stuck with zero window padding.
```
WindowPadding = 0 0
``` 

### imrad.colors section

Experiment with Hovered, Selected, SnapN colors to get a sensible ImRAD experience.

.

## Designing the dialog 

Open ImRAD and create a new modal popup. You should see the dark style available in the Theme combo box. Select it so ImRAD will remember this dialog should be visualized using our new style.

![image](https://github.com/tpecholt/imrad/assets/1256102/9c7c114d-304d-4b98-ae2a-5287ea8a7e84)


### High level layout

Set the dialog size to *500, 480*. Set the window title to *Windows Security*.

Proceed top-down, left to right and place corresponding `Text` and `Child` widgets to achieve the structure similar to the picture below. Enter the text content without setting any other properties - we will do that later. Try to type text content without selecting the `text` property by mouse - ImRAD knows `text` is a default property so it will be selected automatically upon typing.

The dialog should currently look like this:

![image](https://github.com/tpecholt/imrad/assets/1256102/61983d5d-11c1-485f-b2f6-63b62074e963)


### Applying fonts and spacing

Next set Text `wrap` when needed. Set bold and H1 font variants where appropriate by using `style.font` property. And finally apply `indentation` and `spacing`. Indentation will indent all subsequent widgets so it means after setting indentation for the first Text widget following Child widget needs to be negatively indented to achieve the zero padding effect. Spacing can be either vertical or horizontal depending on `sameLine` property of the current widget. Child window should specify `size_x = 0` and negative `size_y` to leave a certain space for dialog buttons (`size_y = -90`)

The dialog now looks like this:

![image](https://github.com/tpecholt/imrad/assets/1256102/1dcb3793-f88b-4dcd-aa5c-03a7478cc60e)


### Dialog buttons

Both buttons should stretch with the dialog but leave certain space around. To achieve this we use the `Table` widget as a layout mechanism. Define 5 columns (for 2 buttons and 3 gaps) and set the second and before last column as stretchable. Other 3 columns are fixed and with appropriate widths. Column names are not important as we will turn it off later:

![image](https://github.com/tpecholt/imrad/assets/1256102/c112da75-a47c-4b37-a6b6-3bc1f4b1eafd)

Insert two buttons in the same row - they will be automatically placed into the first column which is not desirable so set `nextColumn` property to both of them. That will skip the first gap column but the second button needs to skip the middle gap column as well. Currently `nextColumn` is a boolean property so we can't set it to a higher value. Instead insert a dummy widget between the buttons - for example empty `Text`. Setting its `nextColumn` = true will move the second button to the third column as we need. After buttons are positioned set their `size_x = -1`. That will cause the buttons to take all column space. Set their `size_y = 35`. Try to resize the window with mouse to see the buttons react as desired. Finally remove header row and borders from the table. 

Dialog looks like this:

![image](https://github.com/tpecholt/imrad/assets/1256102/80d57c93-982a-4ce4-a9a0-695f44a18cc0)

## Usage

### Basic usage

Save the designed dialog under some sensible such as *win_security_dlg.h*. By doing so ImRAD will also create *win_security_dlg.cpp* and it names the dialog global variable as `winSecurityDlg`. Include header file in your main.cpp and compile cpp file alongside your project. Call `winSecurityDlg.Draw()` in your drawing loop (this has to be done even when dialog is currently hidden). To invoke the dialog call `winSecurityDlg.OpenPopupModal()`.

### Applying created style in your app

As explained before the INI file with style description can also be used to load the style in your app. Copy the INI style from ImRAD folder to your project and use following code:
```cpp
std::map<std::string, ImFont*> fontMap;
ImRad::LoadStyle("dark.ini", ImGui::GetStyle(), fontMap);
```
the style is set and fonts are registered but the code won't link. We still need to tell the generated dialog code how to access the fonts since in the source code they are only referred to by their code names (Bold, H1). To do so implement `ImRad::GetFont(const char*)` function whose prototype is in `imrad.h`:
```cpp
namespace ImRad {
ImFont* GetFont(const char* name)
{
   return fontMap[name];
}
}
```
That should do the trick.

In the next part we will look at how to show and hide additional dialog content upon pressing the *Show more* text.