## Table of Contents

* [Introduction](#working-with-widgets)
* [Widget Placement](#widget-placement)
    * [Standard Layout](#standard-layout)
    * [Column Layout](#column-layout)
    * [Free Positioning](#free-positioning)
    * [Padding - Spacing - Indent](#padding-spacing-indent)
* [Widget Size](#widget-size)
    * [size > 0](#size-greater-than-zero)
    * [size < 0](#size-less-than-zero)
    * [size = 0](#size-equals-to-zero)
    * [size = stretch](#size-stretch)
* [Widget Alignment](#widget-alignment)
* [Dialog Units](#dialog-units)

<br>

## Working with Widgets <a name="working-with-widgets">

Most widgets (button, checkbox, child...) can be placed onto the window in several ways:

* **standard layout** mode - widget will be placed either in the same row or create a new row
* **column layout** mode - widgets will be placed in columns that is the x-coordinate of leftmost widgets in the column are equal. Two widgets currently support column mode layout (*Child, Table*).
* **free-positioning** mode - widget will be aligned to the parent's window corner and it will float above other widgets 

Size of the widgets in each dimension can be either:

* **fixed**
* **anchored** to the parent's right/bottom edge
* **stretched** in a box layout

<br>

## Widget Placement <a name="widget-placement">

### 1. Standard Layout <a name="standard-layout">

This is the default layout supported by ImRAD. 

New widget can be placed to the side of an existing widget (`ImGui::SameLine`) or as the first widget in the new row above or below. Current window padding and spacing is respected. After selecting new widget from the Palette move cursor over the window and observe that horizontal / vertical / rectangular marker appears. 

Rectangular marker is shown when the widget is going to be the first widget in its parent:

![image](https://github.com/tpecholt/imrad/assets/1256102/e99818e4-5a87-4970-acd6-3fc377ed6c40)

Vertical marker is shown when widget will be placed in the same row:

![image](https://github.com/tpecholt/imrad/assets/1256102/e845487c-7fcf-4313-bc5f-a6fc039eaf9f)

Horizontal marker is shown when the widget will be placed in a new row:

![image](https://github.com/tpecholt/imrad/assets/1256102/3ae83595-af69-4f72-bed8-098385c08c15)

When widget is placed inside another widget (such as Child widget) markers change color to denote the parent is different:

![image](https://github.com/tpecholt/imrad/assets/1256102/4ce32e2c-ef79-4140-8225-7855e1391a75)

<br>

### 2. Column Layout <a name="column-layout">

Columns layout widgets in such a way that first widgets on each row in the column will be positioned on the same x-coordinate. Columns themselves contain widgets in a standard row layout.

Currently these two widgets allow to layout their children in columns:

* **Child** - uses original ImGui column functionality which ImGui probably deprecated by now but it can still be occasionally useful. You can specify column count and optional column border. 

* **Table** - uses configurable columns which allow to specify stretch or fixed policy through the Table Columns dialog. If table borders and header is hidden Table works as a general layout mechanism. In simple cases such Table can be created automatically by using the Table Layout Helper from the toolbar but usually box layouts as introduced in ImRAD 0.8 are a more natural option.

To use column layout first set the column properties in one of these two parent widgets. Then when you are inserting a child widget follow the markers as usual. To specify the widget belongs to the next column set its **nextColumn** property. This will also shift all subsequent widgets to their next columns:

![image](https://github.com/tpecholt/imrad/assets/1256102/1b49bd3d-891c-445e-bcff-ff8784eb4b70)

Here the new widget will be inserted as last in the first column. If you set its nextColumn it will move the widget to the next column and other widgets will be shifted too (because currently the nextColumn property of the next widget is not reset). The checkbox from the last column will move into the first column but second row.

Some widgets can be set to span through all available columns - see *Selectable.SpanAllColumns*. This applies only to the widget background so you can achieve row highlighting if applied to the widget from the first column:

![image](https://github.com/user-attachments/assets/517e5230-bdd0-41b9-97f0-287a32e16e70)


<br>

### 3. Free Positioning <a name="free-positioning">

When inserting a widget press and hold the Ctrl key. The mouse cursor will change into a crosshair and rectangular marker will appear to denote the selected parent widget. When a widget is inserted it will take the closest parent's corner as a reference so even when parent's size changes the distance to the referenced corner will be kept constant. Which corner is referenced is denoted by the small triangle sitting at one of the widget's corners:

![image](https://github.com/tpecholt/imrad/assets/1256102/c5ef2771-8209-4116-bb0e-a19498c3f5d5)

Alternatively you can switch a widget into free positioning by setting its **overlayPos** property. This will allow you to specify additional anchoring options such as hrorizontal or vertical centering.

**Note**: Holding Ctrl will work even when copy pasting widget from a clipboard.

<br>

## Padding - Spacing - Indent <a name="padding-spacing-indent">

The benefit of standard and column layout is inserted widgets will always respect **window padding** (gap between the parent borders and widget) and **spacing** (inner gap between widgets). This way your dialog looks stay consistent. 

You can edit these values in parent widget **Appearance** section property or globally in the custom style INI file. For a selected widget you can also specify a gap in multiplies of these values by using the widget **spacing/indent** property in its **Layout** section. 

<br>

## Widget Size <a name="widget-size">

Some widgets don't allow to specify size at all f.e. *Text, Checkbox or Radio Button* widgets. It's because ImGui calculates size from their label dimensions. 

> **Note**: Use *Selectable* as a *Text* widget replacement when setting size or alignment is required. You can deactive the selection effect by setting it to *readOnly*. 

Some widgets like *Input, Combo* allow to specify horizontal **size_x** only.  

Several other widgets allow to set both **size_x** and **size_y**. For example *Multiline Input, Child, Table* and *Spacer*.

<br>

For size_x/y ImRAD follows ImGui convention which is:

#### 1. size_x > 0 <a name="size-greater-than-zero">
specifies **fixed width**. For example ImRAD sets Input's size_x=200 by default.

#### 2. size_x < 0 <a name="size-less-than-zero">

specifies **anchoring** to the right border of the parent widget. You can use this to make the widget stretch but leave a gap which stays constant when window size changes. Setting size_x = -1 (e.g. the smallest negative value) can be interpreted as a full stretch as 1px gap is not noticeable by the user and it is often used for this purpose. Anchoring is the easiest way to achieve widget stretch.

![image](https://github.com/tpecholt/imrad/assets/1256102/c312dd90-d5e4-4ceb-93df-1785c5a7afa1)

Anchoring can also be activated by resizing the widget with mouse and bringing widget's edge to the parent's edge. Parent's edge is visualized with a red background.

The disadvantage of anchoring is it only works well for the widget which comes last in its row/column. If the widget is not last in its row one has to know the size of following widgets to leave enough gap for them.

#### 3. size_x = 0 <a name="size-equals-to-zero">

This requests some sort of **default width** but the exact meaning can differ from widget to widget as implemented in ImGui. For example:
  
  * Button size_x=0 will cause the size to be calculated from its label dimension (you can add set Button.padding to achieve margins). 
  
  * Table size_x=0 means take all available width (**anchoring**). 
  
  * Input size_x=0 means take all available width except a fixed gap for a potential label on the right side of the widget (**anchoring**).
  
Because in ImGui the meaning of zero size value varies I don't recommend to use it for anchoring at all.

**Note**: In general because the effect of size_x=0 is not predictable placing such widget in a box sizer may not always work well. Box sizer interprets it as a default size which can then be queried by `ImGui::GetItemRect` but this will break for e.g. `ImGui::Selectable` which will do the size anchoring. To prevent this `ImRad::Selectable` size_x=0 behavior was changed to calculate its size from the label dimension. It would be great if ImGui could unify this at some point but it is not happening yet.

#### 4. size_x = stretch <a name="size-stretch">
  
This is a part of a new **box layout** mechanism which was first introduced in ImRAD 0.8. Box layout is more flexible than anchoring and Table Layout because it
   * works both in horizontal and vertical direction
   * allows to stretch multiple widgets at once 
   * stretched widgets don't need to come last in their rows/columns

The downside is box layouts are implemented on top of ImGui functionality so slightly more code will be generated when used.
  
To use box layouts simply set some of the widget sizes to stretch. The size will change to a stretching factor. Box layout will dynamically calculate size of widgets in the given column or row depending on the available parent width and their proportional factors. 

![image](https://github.com/user-attachments/assets/cebcecde-0e37-4e98-a906-26a3d92e331b)

<br>

## Widget Alignment <a name="widget-alignment">

Few widgets support this naturally e.g. `Selectable` with its sizes set. 

For all other widgets insert a Spacer widget. Spacer is a widget which only takes space and its dimensions can also be stretched.

![image](https://github.com/tpecholt/imrad/assets/1256102/739a8925-e858-41d9-bce3-67dde76797b0)

<br>

## Dialog Units <a name="dialog-units">

All the overlay positions and all size values are set in chosen dialog units. The default unit for a new winow is **px** (pixel) and the default unit for Android Activity is **dp** (device independent pixel) but you can change it from the toolbar. 

dp is meant to be roughly equal to the px on a medium density screen. On devices with  different screen density (such as phones) a custom scaling factor is applied. Switching dialog unit to dp causes the generated code to multiply dimension values by `ImRad::IOUserData::dpiScale`. If you let ImRAD to generate Android *main.cpp* you can see the dpiScale is calculated from device DPI. 

DPI aware UI should:

* Use *dp* units in all windows
* Calculate `IOUserData::dpiScale` factor from your screen density (generated android main.cpp does this for you)
* Scale style dimension values such as padding, spacing by calling `ImGuiStyle::ScaleAllSizes` (generated android main.cpp does this for you).
* Scale fonts upon loading (generated android main.cpp does this for you).  
