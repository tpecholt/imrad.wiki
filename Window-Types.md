## Window Creation

ImGui allows to create 3 basic types of windows:
* floating windows
* popups (such as menus and tooltips) 
* modal popups (modal dialogs)

ImRAD supports them together with two additional types:
* MainWindow (GLFW only)
* Activity (Android only)

You can create a new window by pressing the New file button (Ctrl+N) and choosing the desired window type. 

![image](https://github.com/user-attachments/assets/ce038569-5893-4042-8a21-c0971b02e040)

You can also change the window type later by setting the *kind* property.

If you save the file ImRAD automatically creates:
* *.h* and *.cpp* files having the entered name
* dialog class with an abbreviated name (f.e. for file *my_dlg.h* the dialog class will be named `MyDlg`)
* global dialog instance (f.e. for file *my_dlg.h* the dialog instance will be named `myDlg`)

Window class name can be changed from the ClassWizard accessible from the tool bar. This will affect the window instance name as well.

ImRAD puts each window in a separate files. This helps with code isolation and maintenance. Each window class comes with a global instance variable so it becomes easily accessible from all sources which include it.


## Creating a new ImGui App

You need to 

1. Create new C++ project. How to do it depends on the IDE you are using (Visual Studio calls it a solution. Or you can create a CMake projects structure and generate solution out of it).

2. Add *ImGui* and possibly *GLFW* dependency. How to do it again depends on your IDE (In Visual Studio you could add 2 static library sub-projects and fill them with sources downloaded from project websites. Or you can try to run `vcpkg` tool to install them)

3. Add include path pointing to the ImRAD installation / include folder. This will give you access to *imrad.h* which is used by the generated code.

4. Configure ImRAD by adding project-wide preprocessor defines such as `IMRAD_WITH_GLFW` / `IMRAD_WITH_STB` / `IMRAD_WITH_FMT`. 

    **Note**: On Windows I recommend to use `/Zc:__cplusplus` as well so the language version detection in imrad.h works.

5. Add your *main.cpp* file with ImGui initialization code and the event loop. If you don't have your own you can generate it from the same popup menu above. Generated main.cpp will contain GLFW calls (GLFW is a well known cross-platform library for simple window management and OpenGL context initialization which takes care of OS window creation and running the event loop). In case you want to use a different backend supported by ImGui such as DirectX or SDL you need to supply your own `main.cpp`.

    **Note**: For desktop apps you could use *main.cpp* source from [ImGui examples folder](https://github.com/ocornut/imgui/tree/master/examples) as well but certain adjustments are needed. An instance of `ImRad::IOUserData` needs to be passed to `ImGui::GetIO().UserData`. ImRAD uses this structure for various things such as current dpi scaling, imeType type of the active Input widget, long press detection etc. For android apps always generate *main.cpp* source from the ImRAD as the ImGui android example is very limited.

## Adding window in your app 

1. Design new window and add its generated sources in your project.

2. in *main.cpp* #include generated *h* file. Call `myWindow.Draw()` from your event loop. Calling the `Draw` function is needed even when the window is hidden.

3. In case of a floating window it will be shown by default. In case of popups you need to invoke it first f.e. after some button is pushed. Invocation is done by calling `myDlg.OpenPopup()` function. In case of a modal popup `OpenPopup` accepts a callback (or lambda) which will be called after the dialog is dismissed by pressing a button having `modalResult` set (such as Ok, Yes, No etc.). Cancel button and X button don't currently call the callback they only result in closing the dialog.

4. In case you want to invoke a popup from another generated window you need to #include and call `myDlg.Draw()` from within the `Draw` method of the parent window. Generated Draw function contains a TODO comment suggesting this.

Running your app with a floating window should result in a picture similar to this:

![image](https://github.com/tpecholt/imrad/assets/1256102/78f65b3e-70ce-4562-bbb1-f33f851ab717)

Depending on your project setup there may be a console window shown. On Windows this can be suppressed by changing `main` to `wWinMain` and linking with `/SUBSYSTEM:WINDOWS` flag (use add_executable with WIN32 flag in CMake).

## Main Window option

If you are designing an app without floating windows (such as dialog based or with a single window always covering the whole area) use the *Main Window* option. By using this option ImRAD generates an additional code which synchronizes GLFW window with the ImGui window and vice versa so they always fit perfectly. 

For example when you resize the OS window the embedded ImGui window will get resized too so that all client area is taken. Or if you create an *AlwaysAutoResize* window the GLFW window gets automatically resized according to the ImGui window needs. 

In user code there is only one difference to keep in mind. MainWindow `Draw()` function as generated by ImRAD requires passing `GLFWindow*` instance. This is to keep the GLFW window synchronized. You can create `GLFWindow` instace by calling `glfwCreateWindow()` as usual. The GLFW intialization code is already included in the generated main.cpp.

![image](https://github.com/tpecholt/imrad/assets/1256102/e7347833-6beb-4db9-bf2b-c577538f1de7)

## Android Activity

ImRAD added a support for android activities - windows covering the whole screen. One of the activities should be marked as *initialActivity* to be shown first. Calling `myActivity.Open()` will automatically close the current activity. 

Please follow separate tutorial to learn more.


