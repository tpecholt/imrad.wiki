Basic familiarity with C++ app structure and your IDE of choice is needed. Here I am presenting two scenarios - using Visual Studio project files or CMake. Use [different](Android-Activity) tutorial to setup your android app.

Specifically you need to: 

1. Create new C++ project:
    * *Visual Studio*: Create a New solution
    * *CMake*: Create a CMakeLists.txt and generate IDE project out of it later

2. Add your *main.cpp* file with ImGui initialization code and the event loop. 

    * If you don't have your own you can generate it from the ImRAD New File menu. ImRAD currently generates main.cpp with either GLFW<sup> [1]</sup> or Android calls. In case you want to use a different backend supported by ImGui such as DirectX or SDL you need to supply your own *main.cpp*.

    * For desktop apps you could also download *main.cpp* from the official [ImGui examples folder](https://github.com/ocornut/imgui/tree/master/examples). 

      **Note:** *In earlier ImRAD versions certain adjustments were needed - an instance of `ImRad::IOUserData` needs to be passed down to `ImGui::GetIO().UserData`. ImRAD uses this structure for various things such as current dpi scaling, imeType type of the active Input widget, long press detection etc. Recently this was changed so the ImRad structure is still there but it's accessible through ImRad::GetUserData. The user doesn't need to instantiate it or pass it to ImGui::IO.*

    * For android apps always generate *main.cpp* source from the ImRAD as the ImGui android example is very limited.

3. Add *ImGui* and a selected backend library (such as *GLFW*<sup> [1]</sup>) dependency:
    * *Visual Studio*: Add two static library sub-projects and fill them with sources downloaded from project websites. Add them as the main project dependencies through the context menu "Add Reference". Or try to run `vcpkg` tool preferably in manifest mode to install them automatically
    * *CMake*: Download sources to separate directories and add corresponding CMakeLists.txt for both dependencies. Reference new CMakeLists from the main one with `add_subdirectory`

    * **Note**: Additional dependencies may be needed depending on your setup such as stb, freetype, fmt libraries.

4. Add include path pointing to the ImRAD installation / include folder. This will give you access to *imrad.h* which is used by the generated code.
    * *Visual Studio*: Project Configuration / C++ / General / Additional Include Directories
    * *CMake*: `target_include_directories`

5. Configure ImRAD by adding project-wide preprocessor defines such as `IMRAD_WITH_GLFW` / (`IMRAD_WITH_STB` / `IMRAD_WITH_FMT`). 

    **Note**: On Windows I recommend to use `/Zc:__cplusplus` as well so the language version detection in imrad.h works properly.

    * *Visual Studio*: Project Configuration / C++ / Preprocessor / Preprocessor Definitions
    * *CMake*: `add_definitions`

6. Basic app scaffolding is finished so try to run it to see if everything works

    * *CMake*: You can generate Visual Studio sln file by running CMake or cmake-gui and build the project from VS. Or use cmake CLI and build it on the command line.
    * Proceed to create an app window [here](Window-Types)

### References

1. GLFW is a well known cross-platform library for simple window management and OpenGL context initialization which takes care of OS window creation and running the event loop