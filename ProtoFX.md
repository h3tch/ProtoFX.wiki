<img src="https://www.cg.tuwien.ac.at/~mhecher/ProtoGL/wiki/AppIcon.png" width="128" align="left">
ProtoFX is a tool for prototyping OpenGL based algorithms. It provides simple mechanisms to load geometry and textures and uses a basic scripting language. Furthermore, it alowes for GLSL shader debuging and GPU variable inspection, which makes it a powerful tool to OpenGL developers. ProtoFX is extendable via C# plugins (no DLLs necessary), making it easy to add custom code.

# Getting Started
This section will give a sort introduction into the application by showing you how to use the user interface and debugging tools.

## Download the Application
First you need to download the application. There are two ways to do that. You can download the binary files or clone the Git repository from GitHub and building the application yourself.

### Binary Download
There are currently no binary downloads available, because the application is still in its beta-phase.

### Git Repository
Go to the projects GitHub page. There you can find the HTTPS/SSH link you need to clone the Git repository. If you need more information on how to clone a GitHub repository, plase have a look at [how to set up Git](https://help.github.com/articles/set-up-git/).

## The User Interface
![](https://www.cg.tuwien.ac.at/~mhecher/ProtoGL/wiki/app.png)

### Opening, Closing and Saving Tabs
<img src="https://www.cg.tuwien.ac.at/~mhecher/ProtoGL/wiki/ImgNew.png" width="32"> Create a new tab.

<img src="https://www.cg.tuwien.ac.at/~mhecher/ProtoGL/wiki/ImgClose.png" width="32"> Close the currently selected tab.

<img src="https://www.cg.tuwien.ac.at/~mhecher/ProtoGL/wiki/ImgOpen.png" width="32"> `Ctrl + O` Open an existing file.

<img src="https://www.cg.tuwien.ac.at/~mhecher/ProtoGL/wiki/ImgSave.png" width="32"> `Ctrl + S` Save the currently selected tab to a new or existing file.

<img src="https://www.cg.tuwien.ac.at/~mhecher/ProtoGL/wiki/ImgSaveAll.png" width="32"> `Ctrl + Shift + S` Save all tabs.

<img src="https://www.cg.tuwien.ac.at/~mhecher/ProtoGL/wiki/ImgSaveAs.png" width="32"> `Alt + S` Save the currently selected tab as a new file.

### Compile Tabs
<img src="https://www.cg.tuwien.ac.at/~mhecher/ProtoGL/wiki/ImgRun.png" width="32"> `Ctrl + F5` Compile and run the currently selected tab.

### Debug Tabs
<img src="https://www.cg.tuwien.ac.at/~mhecher/ProtoGL/wiki/ImgDbg.png" width="32"> `Ctrl + F6` Compile and debug the currently selected tab.

<img src="https://www.cg.tuwien.ac.at/~mhecher/ProtoGL/wiki/ImgPick.png" width="32"> Pick a new pixel in the OpenGL view for debugging.

### Compiler Output
The `Compiler Output` table summarizes all errors that occured during compile and runtime time. A double click on the error will jump to the respective line in the code. Runtime errors are marked with a text in the line column, indicating at which runtime stage the error occured (e.g., `render` means the error occured during rendering).

`File` indicates in which file caused the error.

`Line` indicates in which line in the file caused the error.

`Description` of the raised error.

### Debug Variables
![](https://www.cg.tuwien.ac.at/~mhecher/ProtoGL/wiki/DebugVariables.png)

### Resource View
The resource view allows you to view and inspect texture images and buffer data created by the compiled effect technique.

### Propertiy View
In the property view you can view and update class instances like cameras, lights and other extensions.

### Search And Replace
To search for a string in the active tab, press `Ctrl + F` and start typing. The search will be case sensitive and search for whole words. The caret will change to a red color for as long as the application is in search mode.

To replace a certain string, eather place the caret at a word or select a specific string in the code. Press `Ctrl + R` to start replacing the word or selected string in the currently active tab. This can also be combined with the search functionality when pressing `Ctrl + R` while in search mode.

### Code Completion
Simply press `Ctrl + Space` to open the code completion dialalog. This dialog provides all possible keywords that could be used in the current situaltion. Note that errors in the code might cause the code completion dialog to provide wrong keywords or to not be shown at all.

## Basic Programming
ProtoFX `*.tech` files consist of a list of so called _objects_ which define how to allocate and initialize resources or how to bind them together. The order is critical! If an object references (binds) another object, the referenced object must have been defined before in the code. Objects can be categorized as follows:

### Memory Objects
`buffer`

`image`

### Memory Input Objects
`vertinput`

`texture`

`sampler`

### Memory Output Objects
`vertoutput`

`fragoutput`

### Shader Objects
`shader vert`

`shader tess`

`shader eval`

`shader geom`

`shader frag`

`shader comp`

### Rendering Pass Object
`pass`

### Rendering Technique Object
`tech`

### Preprocessor Keywords
`#include "<filename>"` Include another file relative to the main file.

`#define <keyword> <replacement>` Define a keyword that should be replaced.

### Plugins/Extensions