## PREVIOUS LESSON UPDATES
- Array parameter can be declared with [ ]
- when args are copied into function, we are passing by value
- when args are pointers and reference int parameters, we are passing reference.
```c++
void add_One(int arr[], int size) {
    for (int i = 0; i < size; i++) {
        arr[i]++;
    }
}
```
In this case we use value as args which means the values of the array (arr) are copied into local scope of the function variable.

## FUNCTION DECLARATION / PROTOTYPES
- Allow us to defint the function somewhere else in the program

This is the example of using prototype in C++ :
```c++
#include <iostream>
#include <string>

void print_Me(); // <-- this is function prototype

int main() {
    print_Me(); // <-- this is function print_Me call from this main function.
    return 0;
}

void print_Me() {
    // this is the implementation of above print_Me prototype
    std::cout << "M00racle";
}
```
run:
```
$ ./main.exe 
M00racle
```
### NOTES
- when using prototype, the prototype declaration must be above the main function in order to work
- when not using prototype, the function (print_Me) must be written above main function in order to work
```c++
#include <iostream>
#include <string>

void print_Me() {
    // this is the function without prototype
    std::cout << "M00racle";
}

int main() {
    print_Me(); // <-- this is function print_Me call from this main function.
    return 0;
}
```
## HEADERS
- store many function prototypes/declarations in header file
- has `.h` file extension
- this is a good way to organize source code
- make compiling time faster and program runs more efficient

First we make `print.Me.h`
```c++
#ifndef PRINT_ME_H // HEADER GUARD
#define PRINT_ME_H // MAKE SURE THIS ONLY COMPILED ONCE

void print_Me(); // <-- only consist of prototype and its implementation goes on other file (print_Me.cpp)

#endif
```
Then we implement the `print_Me() prototype` from `print_Me.h` in `print_Me.cpp`:
```c++
#include <iostream> //<-- <iostream> indicate reserved header from compiler

#include "print_Me.h" //<-- "print_Me.h" indicate our own made header

void print_Me() {
    // this is the function without prototype
    std::cout << "M00racle";
}
```
Remember to `#include "print_Me.h"` to ensure linker include them in compiling stage. The same is also done in the main.cpp:
```c++
#include <iostream>
#include <string>

#include "print_Me.h"

int main() {
    print_Me(); // <-- this is function print_Me call from this main function.
    return 0;
}
```
run:
```c++
$ ./main.exe 
M00racle
```
### NOTES
- some modification needed to c_cpp_properties.json in VSCode to prevent error warnings
- c_cpp_properties.json only affect the intellisense not the compiler setting
- thus you also need to modify the task.json args values to include the directory that contains headers (-I)
- also task.json must be modify to compile `${fileDirname}/**.cpp` and not only `${file}` to ensure not only main.cpp is compiled but also print_Me.cpp

## `#INCLUDE`
- Tells program which header files to use 
- Angular brace <> surround presupplied files/libraries
- Double quotes " " used for custom files 
- Full directory paths can be included (see the README of this repo)
- No need to include the implementation file (.cpp)
- File names SHOULD be clear and consistent. (I repeat SHOULD)

## HEADER GUARDS
- Tells the compiler to only compile code once
- The older ways is using `#pragmaonce` which is not recommended anymore now
- The recommended header guards are:
    - #ifndef = if macro not defined
    - #define = create new macro
    - #endif = end if statement / header guard

Here are some guidelines on header guards:
- [SF.2](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rs-inline): May not contain object (class) definition or non-inline function definition. Meaning implementation must be done in other file.
- [SF.4](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rs-include-order): Include `.h files` before other declaration in file
- [SF.7](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rs-using-directive): don't put `using` directives in a header file. 
- [SF.8](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rs-guards): use `#include` Guards for all .h files (meaning header guards).

## MACRO
- Macros are constants
- Similar to variables (vars) but cannot be changed
- Recommended ONLY for use within Header Guards
- [Enum.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Renum-macro): Prefer enumerations over macros most of the time C++ files.
- [ES.32](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Res-ALL_CAPS): use ALL_CAPS for all macro names.

```c++
#define PROG_VERSION 1.1
#define PI 3.1415926 // THIS MACRO FOR DOUBLE 
#define ME // only define ME
```

## NAMESPACE
- Namespace provides scope to identifiers
- Prevents compiler errors from multiple same-name functions, classes, etc. in complex source code.
- We've using standard namespace with `std::cout` and `std::cin`.
- no namespace means we are in Global namespace

## USING
- Convert a specific namespace to a global namespace within it's block of code.
- Could be only within function or entire file if used at top
- Using `using` multiple times defeats purpose of namespace and code clarity.

## NESTED & ALIASES
- Nest multiple namespace within one another for more specificity
- Create an alias of multiple namespaces to reduce typing
```c++
namespace ham {
    namespace sandwich {
        void print_Ham() {
            std::cout << "ham" << std::endl;
        }
    }
}

// this can be called
namespace food = ham::sandwich;
food::print_Ham()
```
more examples for namespace, using, and nested aliases can be seen in final challenge

## FINAL CHALLENGE
main.cpp
```c++
#include <iostream>
#include "print_Me.h"
#include "add_Ref2.h"

// 1) Create a function that takes an array as an argument using square brackets [].
void multi_Ten(double arr[], int size, int multiplier){
    for (int i = 0; i < size; i++)
    {
        arr[i] = arr[i] * multiplier;
    }
}

// 2) Create a function called add_One that is declared before the main function and defined afterward. It takes in an int VALUE and returns an int value of one more than is copied in.
// declaration:
int add_One(int x);

int main() {
    namespace food = me::now;
    food::print_Me();
    // test challenge 1:
    double arr0[] {1,2,3,4,5};
    multi_Ten(arr0, 5, 10);
    for (int i = 0; i < 5; i++)
    {
        std::cout << arr0[i] << ", ";
    }
    std::cout << std::endl;

    //test challenge 2:
    int add_Result = add_One(4);
    std::cout << "function add_One: " << add_Result << std::endl;

    //test challenge 3: first option with int args
    int add_Result2 = add_Two(8);
    std::cout << "function add_Two: " << add_Result2 << std::endl;
    int start_y = 10;
    shockalockaboomdiddyboom::add_Two_Ref(&start_y);
    std::cout << "function add_Two: " << start_y << std::endl;

    // test challenge 6:
    cheese::bolognia::print_Sandwich();

    return 0;
}

// cont. challenge 2)
int add_One(int x) {
    return ++x;
}
```
add_Ref2.h
```c++
#ifndef ADD_REF2_H
#define ADD_REF2_H

// 4) Create Macros for a char, a negative int, and a negative double
#define CHAR_MAC 'X'
#define NEG_INT -1
#define PI 3.14159265

// 3) Create a function called add_Two that is declared in a header file and defined in a seperate cpp file from the main.cpp file. It has a REFERENCE int parameter that adds two to it. Nothing is returned.
// 5) Repeat number 3 but enclose it all within a namespace called shockalockaboomdiddyboom
namespace shockalockaboomdiddyboom {
    void add_Two_Ref(int* y);
}

// 6) Create a function called print_Sandwich, that returns nothing and does indeed print 'sandwich'. Nest that function with two namespaces named cheese and bolognia. Then create an alias namespace called boleese and use it to call print_Sandwich. 
namespace cheese {
    namespace bolognia {
        void print_Sandwich();
    }
}
#endif
```
add_Ref2.cpp
```c++
#include <iostream>
#include "add_Ref2.h"

void shockalockaboomdiddyboom::add_Two_Ref(int* y) {
    (*y) = (*y)+2;
}

namespace sandwich = cheese::bolognia;

void sandwich::print_Sandwich() {
    std::cout << "sandwich";
}
```
run:
```
$ ./main.exe 
m00racle-start!
10, 20, 30, 40, 50,
function add_One: 5
function add_Two: 10
function add_Two: 12
sandwich
```