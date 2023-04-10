Let's demonstrate some important features of ImRAD on a generic messageBox dialog. 

For the purpose of this article generic message box is a simple modal dialog with title, message and a set of buttons. All can be configured. The invocation should look something like this:

```cpp
messageBox.title = "Hello";
messageBox.message = "Move your breakfast to the trash bin?";
messageBox.buttons = ImRad::Yes | ImRad::No | ImRad::Cancel;
messageBox.OpenPopup([](ImRad::ModalResult mr) {
   ...
   });
```
Here we already use some useful types defined in imrad.h - button identifiers and ModalResult which is a dialog's analogy to the program exit code so we don't need to define our own types.

Let's create a new dialog file by pressing the ![img]() button.

First thing to do is to set the window to a modal popup. In ImGui modal popups are windows which upon shown cause the background to dim out and effectively block any user interaction with other windows until the current popup is dismissed. There is also a way to show nested modal dialogs but showing that is not the purpose of this wiki article. Do this by checking following property:
![img]()
This will instruct ImRAD to generate OpenPopup member function as well.

The dialog has two parts. Message text and a row of buttons. Both of them should be centered horizontally.

First let's add the Text widget. 
![img]()

As you can see Text widget already comes with an alignment property which will allow us the centering effect but it is grayed out. That's because this property makes sense only when text width is specified as well. Because text width depends on the label which is generic let's just set it to the full window width. In ImGui you can achieve this by setting size_x = -1 as negative values mean size relative to the right edge of the window (minus window padding). After that set the alignment property to Center.
![img]()

Because the label is configurable by the user we need to use property binding mechanism. In ImGui some properties such as CheckBox or Combo value use implicit binding as the relevant ImGui call requires a pointer to the variable to be passed in. ImGui then takes care of updating that variable whenever the state changes. In theory a single variable could also be used for the text property but for string values ImRAD supports a different kind of binding which is much more powerful. String properties and properties without implicit ImGui binding parameter can be made bindable by pressing a small white rectangle on the right. This rectangle turns to orange when binding is activated.
![img]()

Clicking that rectangle opens a Binding dialog:
![img]()

Here we need to enter the binding expression for the text field. This is essentially a valid C++ expression which will be exported in the dialog code as is. In the case a target property is of a string type the binding expression takes a form of a format string which is similar to the C++20 std::format functionality but it requires mentioning the variable names directly in the substitution {} sub-expressions.
> Note: ImRad::Format doesn't currently provide the full capability of std::format as that is available only to users using newest compilers. A detection mechanism will be provided so that std::format will be used by ImRad::Format when it's available.

As we just want to assign whatever was passed in by the user at the dialog invocation we create a new field called message. And use this in a binding expression for the text property.
![img]()

The text widget is complete.

Next comes the button row and that is more tricky. Buttons don't have alignment property and it's also possible to have several of them shown at once not just the OK button. Buttons which are not selected should be hidden. In ImGui this is traditionally achieved by calculating the position of the buttons explicitly but a more convenient way is to use the Table widget as a layout mechanism which is also often recommended by the ImGui creator. 

First insert a Table widget bellow the text. Then configure the columns so that first and last column are stretchable and the middle column is fixed. This will achieve us the centering effect.
![img]()

Then we need to insert the buttons to the middle column. ImRAD currently doesn't support specifying column directly but there is a nextColumn property instead. Checking this property causes the widget and all subsequent widgets to be moved to the next column. So after all 4 buttons are inserted (in order OK, Yes, No, Cancel) set nextColumn property of the first button and set also sameLine properties in the subsequent buttons so that they will appear to the same line. The result should look like this:
![img]()

To show only the buttons selected by the user we use property binding one more time this time for the visible property. Activate the binding dialog and create a new field called buttons. Use that field in the binding expression so OK button will set visible=buttons & ImRad::OK, Yes button will set visible=buttons & ImRad::Yes and so on. & here is a C bitwise-and operator which can be used to test if a selected flag is part of the flag set. Later when you inspect the generated code you will see that the button widgets are put inside if statement blocks depending on the binding expression added.

To complete the button functionality set their modalResult fields. Doing that will instruct ImRAD to generate code which will automatically close the dialog and send the modal result code in a callback. That will happen for all modal results except Cancel. In case of cancel ImRAD generates additional code which ensures the button will also push when pressing the Esc key but callback will not be called as pushing Cancel is similar to closing the dialog through the X button which also doesn't cause a callback call. 

Then just disable table's header row as well as table borders through the flags field. To create more space between the text and buttons increase spacing property of the table to 2.

Then go back to the main window and activate AlwaysAutoResize from the flags property so the dialog resizes as need.

The dialog is more or less complete. When testing the dialog you will notice that for short messages the dialog may look too narrow. The minimal dialog width can be achieved by inserting a dummy widget with a desired minimal width. For example Text or Child widget.

Have fun by using this message box in your ImGui application!