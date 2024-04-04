## Working with Widgets

Most widgets (button, checkbox, child...) can be placed onto the window in several ways:
* standard layout mode - widget will be placed either on the same line or next line
* column layout mode - widgets will be placed in columns that is the x-coordinate of widgets in the column are equal
* free-positioning mode - widget will be aligned to the parent's corner and it will float above other widgets

Size of the widgets in each dimension can be either:
* fixed
* anchored to the parent's right/bottom edge

If the desired window layout is not too complicated you can usually achieve it by combining these techniques. You can also insert child windows to group widgets together.

For horizontal layout it is sometimes easier to use hidden Table widget and specify which columns will expand and which will have the size fixed. The easiest way to utilize Table for horizontal layout is through the horizontal layout helper accessible from the ImRAD toolbar. This is demonstrated in separate tutorial. 

### Standard Layout

This is the default layout supported by ImRAD. 

New widget can be placed to the right side of existing widget (`ImGui::SameLine`) or as the first widget in the new row. Window padding and spacing will be respected. After selecting the widget from the Palette and moving cursor above the window observe that horizontal / vertical / rectangular marker appear. 

Rectangular marker is shown when the widget is going to be the first widget in its parent:

![image](https://github.com/tpecholt/imrad/assets/1256102/e99818e4-5a87-4970-acd6-3fc377ed6c40)

Vertical marker is shown when widget will be placed in the same row:

![image](https://github.com/tpecholt/imrad/assets/1256102/e845487c-7fcf-4313-bc5f-a6fc039eaf9f)

Horizontal marker is shown when the widget will be placed in the new row:

![image](https://github.com/tpecholt/imrad/assets/1256102/3ae83595-af69-4f72-bed8-098385c08c15)

When widget is placed inside another widget (such as Child widget) markers change color to denote the parent is different:

![image](https://github.com/tpecholt/imrad/assets/1256102/4ce32e2c-ef79-4140-8225-7855e1391a75)

### Column Layout

Columns layout widgets in such a way that first widgets on each row in the column will be positioned on the same x-coordinate.

Currently these two widgets allow to layout their children in columns:

* **Child** - uses original ImGui column functionality which is probably deprecated by now but it can still be occasionally useful. You can specify column count and optional column border.

* **Table** - uses configurable columns which allow to specify stretch or fixed policy through the Table Columns dialog. When table borders are hidden Table can be used as a more advanced layout mechanism. In simple cases Table can be created automatically by using the Horizontal Layout Helper.

To use columns first set the column properties in one of these two parent widgets. Then when you are inserting a child widget follow the markers as usual. To specify the widget belongs to the next column set its **nextColumn** property. This will also shift all subsequent widgets to their next columns:

![image](https://github.com/tpecholt/imrad/assets/1256102/1b49bd3d-891c-445e-bcff-ff8784eb4b70)

### Padding, spacing, Indent

The benefit of standard layout is inserted widgets will respect window padding (gap from the parent borders) and spacing (gap between widgets). This way your dialogs will look consistent. You can edit these values in parent widget style property.

Here the -1 values mean the values are taken from its parent widget. For a top-window widget it means the values are taken from the global style such as Dark style or custom style as selected from the Style combo box.

### Free Positioning

When inserting a widget press and hold the Ctrl key. The mouse cursor will change into crosshair and rectangular marker will appear to denote the selected parent widget. When a widget is inserted it will take the closest parent's corner as a reference so even when parent's size changes the distance to the referenced corner will be kept constant. Which corner is referenced is denoted by the small triangle sitting at one of the widget's corners:

![image](https://github.com/tpecholt/imrad/assets/1256102/c5ef2771-8209-4116-bb0e-a19498c3f5d5)

Alternatively you can switch a widget into free positioning by checking its **overlayPos** property. 

### Fixed Size

TODO

### Anchored Size

TODO