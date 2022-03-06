## Intro
source : [Let's Learn C++ ~ Basics: 8 of 14 ~ Additional Libraries Installation: Boost + GSL](https://www.youtube.com/watch?v=CJQ1ybhP7Tw&list=PL82YdDfxhWsCyZLsg_kXhH8sy5ixQNras&index=10)

This 8th lesson focuses on the installation and connecting of additional libraries (boost and GSL aka guideline support library) to visual studio. This lesson follows the C++ Core Guidelines.

In this session our objecitves are:

1. download additional library called boost
1. download additional library called Guidelines Support Library (GSL)
1. install the libraries files into the system.
1. include the additional libraries to the project.

## What is Additional Libraries?
Sometimes we want to get features that is not available in the basic libraries that comes with the C++ compilers.
This can be done with installing or even making additional libraries.

### NOTE:
> These additional libraries that we will install will only work for certain project and not for all other project we will make in the future. At leas this when using Visual Studio Code.

## Additional Libraries: Boost
source: [boost C++ libraries website](https://www.boost.org/).

What is Boost?
- Free collection of cross platform libraries
- includes function, keywords, data types and casts for stuff like: timer, optional.

from the website:
> Boost provides free peer-reviewed portable C++ source libraries.

To download the package go to this [download page](https://www.boost.org/users/download/).
Dowload the zip package and save it local. 

In order to install it to the local system:unzip the downloaded package, since it already inside a folder you just extract them directly and it will be contained in its own folder.

## Additional Libraries: GSL
Guidelines Support Library can be found at [this GitHub repo](https://github.com/microsoft/GSL).
- GSL stands for Guideline Support Library
- Built to support the C++ Core Guidelines.
- Contains a few but very useful things:
    - not null 
    - owner
    - etc.

According to the GitHub repo's README:
> The Guidelines Support Library (GSL) contains functions and types that are suggested for use by the C++ Core Guidelines maintained by the Standard C++ Foundation. This repo contains Microsoft's implementation of GSL.
The entire implementation is provided inline in the headers under the gsl directory. The implementation generally assumes a platform that implements C++14 support.

Since this libraries are located in GitHub repo you need to download the zip by opening the Code button:

[downloading GSL from GitHub](./images/download_gsl.png)

Then the process is the same by extracting the downloaded package in local directory since this also contained in its own folder from zip.

## Libraries Installation Process
### Extraction and Setups
After extracting the zip downloaded files we will continue to set it up in our local system.

### NOTE:
> These additional libraries that we will install will only work for certain project and not for all other project we will make in the future. At leas this when using Visual Studio Code.

Steps:
1. prepare local folder to put the extracted zip folders.
1. then put it to list of locations the Visual Studio will search for libraries
1. include the libraries inside our project code.

In my case I planned to put this in my E:/Cpls/ drive to see how to include the libs from Visual Code but not from C: drive.

### Set Visual Studio Code
In order to use the newly setup libraries you need to set the path for the Visual Studio Code search for the current project.
In order to do this you need to open Visual Studio Code setting:

[setting VS Code](./images/fixing_include.png)

The steps are seen in the slide. 
> Remember that you want to try putting the libs inside the project folder but not included to git. Thus please also update the gitignore file.

Then you need to copy the path to the "Additional Include Directory" entry:

[finishing install](./images/finishing_install.png)

> The directory is dependent on where you put the extracted libraries folders. Make sure you put it EXACTLY how the directory is set in the slide!! 

Thus I will have: 
1. E:\Cpls\Libs\boost_1_78_0\

1. E:\Cpls\Libs\GSL-main\include\
here is the [link to the Repo directions on how to install in local system](https://github.com/microsoft/GSL#using-the-libraries)

## Include the Libraries in The Code
The last process is to include the installed libraries or the package folder to the code.

In the current version of Visual Studio Code there are some changes in terms of adding libraries. 

The first difference is when handling the error. The context menu pop up still open but the include path entry is different:

[include path entry](./images/include_path.jpg)

Then no matter what I done to input both address in libs I always failed to do so:

1. the ${workspaceFolder} here is equal to E:\Cpls in my case
1. the ${workspaceFolder}\libs\boost_1_78_0\ is successfully inserted and detected.
1. the ${workspaceFolder}\libs\GSL-main\include\ is not visible when inserted but the code can detect it.

here is the code:
```c++
#include <iostream>
#include <boost/optional.hpp>
#include <gsl>

using namespace std;

int main() {
    int x = 5;
    gsl::owner<int*> p = &x;
    boost::optional<int>;
    return 0;
}
```

## Compiler Problem
According to this Stack Overflow forum [VSCode c++ task.json include path and libraries](https://stackoverflow.com/questions/52910102/vscode-c-task-json-include-path-and-libraries), the main problem here is the include setting on the c_pp_properties.json is implemented different to the task.json.
Thus the included file failed to surfaced when the code is compiled.

Thus I need to modify the c_pp_propeties.json:
```json
{
    "configurations": [
        {
            "name": "Win32",
            "includePath": [
                "${workspaceFolder}/**",
                "E:/Cpls/basics/libs/GSL-main/include/gsl",
                "E:/Cpls/basics/libs/boost_1_78_0"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE"
            ],
            "compilerPath": "E:\\appsInstalled\\MSYS2\\mingw64\\bin\\g++.exe",
            "cStandard": "gnu17",
            "cppStandard": "gnu++14",
            "intelliSenseMode": "windows-gcc-x64"
        }
    ],
    "version": 4
}
```
and then I need to include the path to the added libs to the task.json command argument with -I option for ***include***.
```json
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "cppbuild",
			"label": "C/C++: g++.exe build active file",
			"command": "E:\\appsInstalled\\MSYS2\\mingw64\\bin\\g++.exe",
			"args": [
				"-fdiagnostics-color=always",
				"-g",
				"${file}",
                // THIS IS THE INCLUDE PATH LIES:
				"-IE:/Cpls/basics/libs/boost_1_78_0",
				"-IE:/Cpls/basics/libs/GSL-main/include/gsl",
                // ----------------------------------------
				"-o",
				"${fileDirname}\\${fileBasenameNoExtension}.exe"
			],
			"options": {
				"cwd": "${fileDirname}"
			},
			"problemMatcher": [
				"$gcc"
			],
			"group": {
				"kind": "build",
				"isDefault": true
			},
			"detail": "compiler: E:\\appsInstalled\\MSYS2\\mingw64\\bin\\g++.exe"
		}
	]
}
```
After this the compiler managed to find all path and load all necessary libs. However when run there is still one compiled error on the optional libs.
I fixed it by adding a new variable after the declaration called yi. Since this is a declaration libs.
```c++
#include <iostream>
#include <boost/optional.hpp>
#include <gsl>

using namespace std;

int main() {
    int x = 5;
    gsl::owner<int*> p = &x;
    boost::optional<int> yi;
    return 0;
}
```
However, it is the lib of gls that is now having problem saying that copy_n is not part of std:: namespace, which supposed to be is since I have checked that std has copy_n function. 

## Notes
Some thing are still left broken such as: 
```
E:/Cpls/basics/libs/GSL-main/include/gsl/algorithm:54:10: error: 'copy_n' is not a member of 'std'; did you mean 'copy'?
   54 |     std::copy_n(src.data(), src.size(), dest.data());
      |          ^~~~~~
      |          copy
```
This error is not in the internal code but in the libs. Which I am still don't know how to fix it. Revisit this later on but at the moment tha main thing in this session is HOW TO CONFIGURE INCLUDING ADDITIONAL LIBRARIES.

The error is being fixed! The most probable cause is in ht GSL library's algorithm file uses CLANG pref language, which looks like not supported by g++. It does not recognize `std::copy_n` but after I alter this into `std::copy` the code works perfectly.