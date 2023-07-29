UPDATED: 08/29/2023

## Window Creation

ImGui allows to create 3 basic types of windows:
* floating windows
* popups (such as menus and tooltips) 
* modal popups (modal dialogs)

You can create a new window by pressing the New file button and choosing the desired window type. 

![image](https://github.com/tpecholt/imrad/assets/1256102/7bc6269d-b0b5-4d83-953d-7d3ca69b80b1)

You can also change the window type later by setting the *kind* property.

If you save the file ImRAD automatically creates:
* *.h* and *.cpp* files having the entered name
* dialog class with an abbreviated name (f.e. for file *my_dlg.h* the dialog class will be named `MyDlg`)
* global dialog instance (f.e. for file *my_dlg.h* the dialog instance will be named `myDlg`)

Dialog class name and dialog instance name can be changed from the ClassWizard.

## To use the created window in your new app 

you need to 

1. create *main.cpp* file. If you don't have your own you can also let ImRAD to generate it from the same popup menu above. This will generate a file with GLFW calls. GLFW is a well known cross-platform library for simple window management and OpenGL context initialization which takes care of OS window creation and running the event loop. In case you want to use different backed supported by ImGui such as DirectX you need to supply your own `main.cpp`. 

2. Add generated *cpp* file in your project. Add ImGui and optionally GLFW dependency to your project (how to do it depends on the IDE of your choice)

3. in *main.cpp* #include generated *h* file. Call `myDlg.Draw()` from your event loop. Calling the `Draw` function is needed even when the dialog is hidden.

4. In case of a floating window it will be shown by default. In case of popups you need to invoke it first f.e. after some button is pushed. Invocation is done by calling `myDlg.OpenPopup()` function. In case of a modal popup `OpenPopup` accepts a callback (or lambda) which will be called after the dialog is dismissed by pressing a button having `modalResult` set (such as Ok, Yes, No etc.). Cancel button and X button don't currently call the callback they only result in closing the dialog.

Running your app with a floating window should result in picture similar to this:

![image](https://github.com/tpecholt/imrad/assets/1256102/78f65b3e-70ce-4562-bbb1-f33f851ab717)

They may be also the console window which on Windows can be suppressed by changing `main` to `wWinMain` and linking with `/SUBSYSTEM:WINDOWS`

## Main Window option

If you are designing an app without floating windows (such as dialog based or with a single window always covering the whole area) you may find the *Main Window* option useful. By using this option ImRAD generates an additional code which synchronizes GLFW window with the ImGui window and vice versa. 

For example when you resize the OS window the embedded ImGui window will get resized too so that all client area is taken. Or if you create an *AlwaysAutoResize* window the GLFW window gets automatically resized according to the ImGui window needs. 

![image](https://github.com/tpecholt/imrad/assets/1256102/e7347833-6beb-4db9-bf2b-c577538f1de7)


