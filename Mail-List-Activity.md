In this tutorial I will demonstrate some typical UI scenarios which you encounter while designing your Android app. Namely the side panel, toolbar and buttons swap, table with records, row selection and slide scrolling and an overlay button.

Since this example involves more laborious UI I will try to keep the description concise.

For basic understanding and Android project setup please follow the [previous tutorial](./Android-Activity)

## Designing the UI

### Initial Setup

We can start by creating an `Activity` window. Save it under some sensible name. Then set:
* style.padding = 8 8 
* style.scrollbarSize = 5 (android scrollbars are thin)
* style.spacing = 7 4

Units should be set to `dp` which means density independent pixel e.g. pixel whose actual dimension will be adjusted depending on the device DPI. 

To be able to see the android icons while designing we need to create a new style with icon font loaded first. So clone the dark style and give it a name "android". Locate the style INI file in the *ImRad/style* directory. Check that the google icon fonts exist in the same directory (`MaterialIcons-Regular.ttf`) and if not download it from the internet. Next open the `android.ini` and modify it. You can experiment with colors but what we really need is to specify our fonts. First the default font should be `Roboto-Regular` size 18. After that specify the `MaterialIcons-Regular` font under the same name so it gets merged into one and icons can be used without switching the font. For icon fonts you need to specify icon ranges and in this case specify also the glyph offset so that the icons will look centered in the buttons:
```
[fonts]
Default = "Roboto-Regular.ttf" size 18
Default = "MaterialIcons-Regular.ttf" size 18 range 57344 63743 goffset 0 4
```

Because our UI requires more fonts add H1, H1Bold and Bold variants:
```
H1 = "Roboto-Regular.ttf" size 21
H1 = "MaterialIcons-Regular.ttf" size 21 range 57344 63743 goffset 0 4
H1Bold = "Roboto-Medium.ttf" size 21
Bold = "Roboto-Medium.ttf" size 18
```
By doing this ImRAD will be able to load the fonts and use them during UI design. The fonts will also be pulled in the generated code - see the `Push/PopFont` calls later. To make it work in the app you should either `ImRad::LoadStyle()` in your code or load the fonts on your own but ensure their code names match (it is stored in `ImFontConfig::Name`) 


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

There will be an overlay button anchored to the right bottom edge:

![button](https://github.com/tpecholt/imrad/assets/1256102/0a07f04c-5338-4815-ae7f-58ee1d374263)


### Search Mode Panel

First insert a *Child* widget. Inside it place left *Button*, search *Input* and two more *Buttons* so the resulting structure looks like this

![image](https://github.com/tpecholt/imrad/assets/1256102/5f95f2a7-c4bb-4e30-aa4f-18be212ff0e2)

These properties should be set:

* Child
  * style.color = FrameBg
  * style.padding = 8 7
  * style.spacing = 12 15
  * style.rounding = 20 
  * flags = `Border | AlwaysUseWindowPadding | AlwaysAutoResize | AutoResizeY` (so that the child window will fit to its content height but not width)
  * windowFlags = `NoScrollbar`
  * size_x = -1 (take all available width)
  * size_y = 0 (determine height from the content when AutoResizeY is used)
  * visible = `!numSelected` (create a new variable numSelected, this panel is visible only when nothing is selected)
* Sandwich Button
  * style.button = invisible
  * style.rounding = 20
  * style.font = H1
  * label (copy and paste the sandwich icon from Character Map)
  * size_x = 0 (default width)
  * size_y = -1 (take all vertical space in the child (minus padding))
* Search Input
  * style.frameBg = invisible
  * style.font = H1
  * type = `ImGuiTextFilter` (so it will be easy to use it as a filtering mechanism)
  * fieldName = searchText (it will create a new variable holding the Input value)
  * hint = Search in mail
  * imeType = `Default | ImeActionSearch` (ImeAction specifies the button on the android soft keyboard. We won't react on it but at least we want to make it clear for the user this input is for searching)
  * forceFocus = focusSearch (create a new class variable "focusSearch". When set to true it will cause this widget to get keyboard focus)
  * size_x = -26 (negative value means constant offset from the right side of the parent window)
* Clear & Voice Input Buttons
  * very similar to the left button but since only one button should be visible we specify a visibility condition 
  * visible = `!searchText.InputBuf[0]` resp. `searchText.InputBuf[0]` (it looks a bit strange because InputBuf is char[] not a string so we can't call methods like size/empty but test the first character for NUL)

### Selection Mode Panel

![image](https://github.com/tpecholt/imrad/assets/1256102/a96e74be-b749-4682-aba4-167c43b78274)

This panel is similar to the previous one so I just point out the differences.

* Child
  * style.padding = 4 7
  * style.outerPadding = false (this will cause the panel to ignore the parent window padding and stretch to the sides which is typical for such panels)
  * visible = `numSelected` (panel is visible when there is a row selection)
* Back Button
* Selectable
  * we use Selectable so we can set its width. Text widget doesn't have width or height.
  * label = `{numSelected}` (label is a string property so the property value is a format expression hence we put the variable name inside curly braces)
  * size_x = -40 (maintain 40 dp from right)
  * spacing = 3 (use bigger spacing from the left icon)
* Dummy Input
  * this is a dummy widget. We only insert it here to force the panel to have same height as the previous panel so when the panels are switched it won't cause vertical movement of the widgets below
  * style.frameBg = invisible
  * style.font = H1
  * size_x = 10
* Delete Button

### Mail List Table

Let us first define the data structure which will be holding the mail records. Go to *Class Wizard* and Add a new field of type `std::vector<MailData>` called `data`. We could also define a new struct MailData but it would be created inside the Activity class. That may not be what we want since the structure is not tied to UI and it will be used outside of the Activity class. You could define it in some separate header file but for now we can also insert the code in the existing activity header file to demonstrate ImRAD will handle it just as well:
```
struct MailData
{
    std::string from;
    std::string subject;
    std::string body;
    std::string date;
    ImU32 color = 0xff008000;
    bool unread = false;
    bool checked = false;
    bool starred = false;
};
```

When the data structure is known we can bind to its fields from widget properties.

Place a Table widget under the Child panels. Insert one *Button*, 3 *Texts* and 2 *Selectables* into the respectable columns: 

![image](https://github.com/tpecholt/imrad/assets/1256102/138a94d9-2c3d-4c0d-b4e0-0cd6876521eb)
 
* Table  
  * style.cellPadding = 4 8
  * flags = `PadOuterX | ScrollY` (we want to implement table scrolling, no borders)
  * columns - define 3 columns to present the mail record (A = fixed 45, B = stretch, C = fixed 50)
  * header = false
  * rowCount = `data.size()` (we defined data variable before)
  * rowCount.index = row (define new variable *row* which will hold the actual row index being drawn. It will become handy later. If you inspect the generated code you will see this variable is used as a for-cycle variable. For tables one could also use ImGui::TableGetRowIndex() but the variable is shorter to type)
  * rowFilter = `searchText.PassFilter(data[row].from.c_str()) || searchText.PassFilter(data[row].subject.c_str())` (e.g. filter based on the from and subject mail fields. Remember searchText is the variable holding the search input value)
  * scrollWhenDragging = true (this will generate additional code to support android style scrolling by dragging and it will hide the scrollbars when dragging is finished. Currently scrolling is not animated but this could be added in some future versions)
  * size_y = -1 (table widget will take all available vertical space)
* "Check" Button
  * style.button = `data[row].checked ? 0xff808080 : data[row].color` (when email is selected use grey color otherwise data color)
  * label = `{data[row].checked ? "#" : data[row].from.substr(0,1)}` (when email is selected show a check mark icon pasted from the Character Map. Otherwise show a first letter from the From field)
  * size_x = size_y = 40
* From Text
  * style.color = `ImGui::GetStyleColorVec4(data[row].unread ? ImGuiCol_Text : ImGuiCol_TextDisabled)` (default text color when the mail is unread otherwise disabled text color)
  * style.font = `ImRad::GetFontByName(data[row].unread ? "H1Bold" : "H1")` 
  * text = `{data[row].from}` 
* Subject, Body Texts 
  * similar but in default or bold font
* Date Selectable
  * we use Selectables for right alignment
  * style.color = `ImGui::GetStyleColorVec4(data[row].unread ? ImGuiCol_Text : ImGuiCol_TextDisabled)`
  * label = `{data[row].date}`
  * horizAlignment = AlignRight
  * allowOverlap = true (widgets from the 3rd column are in the area of the overlay button so we need to specify this to let the button stay above) 
* Star Selectable
  * similar

### Overlay "New" Button

In ImGui overlay widgets will stay above other widgets from the same parent window. Because the Table with scrolling is implemented as a Child window we have to insert a Button inside the Table widget as well. The easiest way is to hold Ctrl before clicking the target position - the mouse cursor will change into a crosshair and the target window will be highlighted. Place the Button somewhere near the right bottom corner of the table. When the Button is created ensure that
* label (paste pencil icon from the Character Map) 
* size_x = size_y = 50
* overlayPos = true
* pos_x, pos_y are negative (negative value means position is relative to the right/bottom edge)

## Activity Event Handlers

Because we used data binding many properties like widget colors, labels and visibility are already determined and they don't need additional code to run. But there is still some remaining logic which needs to be implemented in Event Handlers.

* Clear Button.OnChange 
  ```
  searchText = ""; //clear the input field
  focusSearch = true; //move keyboard focus there
  ``` 
* Back Button.OnChange
  ```
  numSelected = 0;
  for (auto& item : data)
    item.checked = false;
  ```
* Delete Button.OnChange
  ```
  numSelected = 0;
  data.erase(std::remove_if(data.begin(), data.end(), [](const auto& it) { return it.checked; }), data.end());
  ```
* Check Button.OnChange
  ```
  data[row].checked = !data[row].checked; 
  numSelected = std::count_if(data.begin(), data.end(), [](const auto& it) { return it.checked; }); //count selected records
  ```
* Star Selectable.OnChange
  ```
  data[row].starred = !data[row].starred;
  ```
* New Button.OnChange
  ```
  //just generate some arbitrary email data
  data.insert(data.begin(), { 
	      "Jezisek", "Vanocni darky", "Tento rok nedostanete nic protoze jste zlobili", "Now", IM_COL32(255, 128, 64, 255), true 
	}); 
  ```

We also need to implement `Table.OnBeginRow`. We can use it for 
* injecting a special row - "Inbox" label should be shown before the first email. It seems "Inbox" fits into the first column so all is well. If you need to show longer text try to `Push/PopClipRect` first
* highlighting the entire row when email is selected
```
if (!row) {
  ImGui::Text("Inbox");
  ImGui::TableNextRow();
  ImGui::TableSetColumnIndex(0);
}
if (data[row].checked)
  ImGui::TableSetBgColor(ImGuiTableBgTarget_RowBg0, IM_COL32(54, 54, 54, 255));

```  

## Side Panel

create a new Popup window. Save it under the name "left_panel.h". Set:
* padding = 20 8
* border = 0
* spacing = 6 25
* flags |= AlwaysAutoResize
* placement = Left
* animate = true (this will generate additional code mimicking android behavior - animation when the panel is being shown or hidden and allows for slide response)

In the activity add following event handler:
* Sandwich Button.OnChange
```
leftPanel.OpenPopup();
```

also add `#include "left_panel.h"`. Then find the code line labeled with comment "TODO: Add Draw calls of dependent windows here" and add
```
leftPanel.Draw();
```


## Usage

in main.cpp #include your activity header. Fill in some email data like this:
```
mailList.data = {
  {"IndiGo", "Indigo Survey", "Dear 6E Customer, Thank you for choosing", "8:03 AM", IM_COL32(208, 104, 91, 255), true},
  {"Google Play", "Helping you optimize your pricing", "Hi Tomas, Optimizing your pricing", "Dec 6", IM_COL32(116, 205, 222, 255), true},
  {"SafetyKing", "Hi Gringo, your policy has", "Gringo Paribin, #25 Narayan St., Jayanagar", "Dec 2", IM_COL32(144, 118, 199, 255)},
  {"noreply", "Amigo Travel Assistance Kit", "Dear Tomas, Your Travel Insurance Certificate", "Nov 28", IM_COL32(160, 192, 160, 255), true},
  {"Payments", "Payment successful for Rapido", "Rapido $50 Padi Successfully Payment Id", "Nov 26", IM_COL32(222, 111, 55, 255)},
  {"Amazin Marketplace", "Tomas, regarding your recent order", "Hi Tomas,will you please take a minute", "Nov 25", IM_COL32(208, 104, 91, 255)},
  {"ebill", "Bill for your Amitel Mobile 99801XXXXX", "(no body)", "Nov 24", IM_COL32(116, 205, 222, 255)},
  {"Stack Overflow", "Your Stack Overflow profile has been", "Stack Overflow Hi, We recently received", "Nov 11", IM_COL32(144, 118, 199, 255)}
};
```

and call `mailList.Open()`. 

then call `mailList.Draw()` in your event loop.

## Screenshots

![screen1](https://github.com/tpecholt/imrad/assets/1256102/a2de74a8-ff9a-400a-ba97-e2e228d371be)
![screen2](https://github.com/tpecholt/imrad/assets/1256102/1ebbe5eb-eb84-4217-b270-7096fd3fa65e)
![left-panel](https://github.com/tpecholt/imrad/assets/1256102/3579cbb6-0f1e-4ce3-b833-5df810ed14d7)


