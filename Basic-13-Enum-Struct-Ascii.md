## INTRO
This part is based on [Let's Learn C++ ~ Basics: 13 of 14  ~ Enum, Struct, Ascii](https://www.youtube.com/watch?v=aWBGFGioatE&list=PL82YdDfxhWsCyZLsg_kXhH8sy5ixQNras&index=14).

## ENUM
- Almost the simplest way for user to create own (custom) data type
- note that there is typedef but it is outside the scope of this level.
```c++
#include <iostream>

enum Animals { dog, cat, sloth, chicken};

enum Groceries {
    ham,
    eggs, 
    milk
};

// NOTE you can write enum inline or multiline as long as use comma between defined objects.
// also always put ; in every end of any enums.

int main() {
    std::cout << "enum dog: " << dog << std::endl;
    std::cout << "enum sloth: " << sloth << std::endl;
    std::cout << "enum ham: " << ham << std::endl;

    Groceries h = ham;
    Groceries e(eggs);

    std::cout << "enum e: " << e << std::endl;
    std::cout << "enum h: " << h << std::endl;
    return 0;
}
```
run results:
```
$ ./main.exe 
$ ./main.exe 
enum dog: 0
enum sloth: 2
enum ham: 0
enum e: 1
enum h: 0
```
The results are all integers, which denotes their position in the each enum declaration. Even as type of an object which can be used as declaration. Thus when e is assigned as type groceries and assigned as type eggs when sent to the `cout` it still output integers 1 which is the eggs index in the` Groceries enum`.
### ENUM SYNTAX
- values within are incrementing integers 
- values stored as symbolic constants or unchanged variables
- commas (,) separate every element
- lowercase for values, uppercase for enum name. (Groceries vs eggs)
- end with semicolon after }
- [ENUM.5](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Renum-caps) don't use ALL CAPS for enumerators.
### ENUM USAGE
- useful for list of items within a category where value doesn't matter, like colors, error codes, debit/credit?
I will use the enum as type to be passed as argument to function parameter.
```c++
#include <iostream>

enum Animals { dog, cat, sloth, chicken};

enum Groceries {
    ham,
    eggs, 
    milk
};

void GroceryPrinter(Groceries g) {
    /* 
        this function is used g enum type Groceries above as parameter
        then according to the argument passed the function will print what grocery passed if it 
        exist in the switch statement
     */
    switch (g)
    {
    case ham:
        std::cout<<"You have HAM";
        break;
    case eggs:
        std::cout << "You have EGGS";
        break;
    case milk:
        std::cout << "You have MILK";
        break;
    
    default:
        std::cout << "YOu are very, very sad";
        break;
    }
}

int main() {
   
    Groceries h = ham;
    Groceries e(eggs);

    GroceryPrinter(e);
    // NOTE since the e is instantiated as an object type Groceries (an enum defined above) it is valid to be passed as argument to the GroceryPrinter function.
    return 0;
}
```
the run result
```
$ ./main.exe 
You have EGGS
```
NOTE this is how to declare the debit or credit to account transaction in the accounting software.

### CAUTION USING ENUM CONTAINS THE SAME NAME?
Let's just try it. 
```c++
#include <iostream>

enum Cloths {shirt, cap, dress};
enum Pen {cap, body, ink};

int main() {
    std::cout << "try to get enum value cap: " << cap << std::endl;
    return 0;
}
```
the result will invoke this error.
```
E:\Cpls\sandbox\source/main.cpp:4:11: error: 'cap' conflicts with a previous declaration
    4 | enum Pen {cap, body, ink};
      |           ^~~
E:\Cpls\sandbox\source/main.cpp:3:21: note: previous declaration 'Cloths cap'
    3 | enum Cloths {shirt, cap, dress};
      |                     ^~~

Build finished with error(s).
```
'cap' conflict with previous declaration error. This error is not detected in intellisense but detected in compiling time. Thus this is compile time error. 

To solve this problem we can use enum class rather than conventional enum. 
## ENUM CLASS
The main difference between conventional enum and enum class is the later five scope to its values. This will prevent the previous compile error due to value(s) naming conflicts between multiple enums.
```c++
#include <iostream>

// this how to declare conventional enum:
enum NonClassColors {
    red = 0x00FF00,
    green,
    blue
};

// now this is how to declare enum class
enum class ClassColors {
    red = 'a',
    green = 0x00FF00,
    blue = 0x0000FF
};

enum asdf: char {
    a1 = 'C', b1, c1
}; 
// NOTE the asdf:char is a bit confusing for me let's see later on

int main() {
    std::cout << "non class red: "<<red << std::endl;
    std::cout << "non class green: "<< green << std::endl;
    std::cout << "class red: " << (int)ClassColors::red << std::endl; // enum class need casting (int)
    std::cout << "class green: " << (int)ClassColors::green << std::endl; // to ensure the value is interpret to int
    std::cout << "asdf b1: " << b1 << std::endl;
    std::cout << "asdf c1: " << c1 << std::endl;
    return 0;
}
```
run result:
```
$ ./main.exe 
non class red: 65280 -> int for hex 0x00FF00
non class green: 65281 -> int for hex 0x00FF00 + 1
class red: 97 -> ASCII for 'a'
class green: 65280 -> int for hex 0x00FF00 since green is by default given value 0x00FF00
asdf b1: D -> since a1 is 'C' and the enum is declared as char for the values thus b1 is after 'C' thus 'D'
asdf c1: E -> same case as above thus c1 is char after b1 = 'E'
```
## ENUM CLASSES GUIDELINES
- [ENUM.1](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Renum-macro) Prefer enums over macros
- [ENUM.3](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Renum-class) Prefer enum classes over plain enums for the former provides scope
- [ENUM.7](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Renum-underlying) Specify the underlying type of an enum only when necessary (ie: enum asdf:char)
- [ENUM.8](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Renum-value) Specify enumerator values only when necessary (ie. enum NonClassColors {red=0x00FF00, ...})

## ASCII
- American Standard Code for Informational Interchange
- 128 bits (2<sup>7</sup>) hold most important characters on keyboard.
- Extended ASCII includes *additional* 128 bits (256 bits total or 1 byte)
- here is [website lookup table for ASCII](https://www.asciitable.com/)
- **Unicode** has more than 1.1 million chars 
- First byte of the **Unicode** is reserved for ASCII characters.
In the code example above when run character 'a' is converted to value 97.
## STRUCT
- Aggregate data type or way to package related vars together??

What is this supposed to mean? Struct just like enum is the means to make custom data type. Struct is more customizable form of data type which programmer can assign value by instatiation. 
```c++
#include <iostream>

// here is how declaring a struct
struct Cat
{
    int hair_length;
    std::string hair_color;
    int fatness;
};


int main() {
    // instatiating structs
    Cat purrple {8, "Black and White", 5};
    Cat Meow = {5, "Calico", 3};

    // calling attributes of each instance:
    std::cout << "purrple hair color: " << purrple.hair_color << std::endl;
    std::cout << "meowzer hair_color: " << Meow.hair_color << std::endl;
    std::cout << "purrple hair length: " << purrple.hair_length << std::endl;
    return 0;
}
```
The main difference between struct and enum is between attribute is separated by `;` instead of `,`. Then in enum the default value is set in the enum not by instantiation. Here is the run result:
```
$ ./main.exe 
purrple hair color: Black and White
meowzer hair_color: Calico
purrple hair length: 8
```
Now we can also assign default value into struct attribute like in enum but not really recommended:
```c++
#include <iostream>

// here is how declaring a struct
struct Cat
{
    int hair_length;
    std::string hair_color;
    int fatness = 5;
};


int main() {
    // instatiating structs
    Cat purrple {8, "Black and White"}; // purrple fatness is same as default thus does not need to be declared 
    Cat Meow = {5, "Calico", 3}; // meow fatness is not the same as default thus need to be declared as args 

    // calling attributes of each instance:
    std::cout << "purrple fatness: " << purrple.fatness << std::endl;
    std::cout << "meowzer fatness: " << Meow.fatness << std::endl;
    
    return 0;
}
```
look at how in instantiation in int main() function purrple does not need to add fatness (int) as argument since its fatness is already equal with the default fatness value in the struct Cat. The case is different with meow which have different value from the default. Here is the run result
```
$ ./main.exe
purrple fatness: 5
meowzer fatness: 3
```
### THINGS TO BE AVOIDED FOR STRUCT
- [C.7](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-standalone) Don't define a class/enum and declare an instance in the same statement.
```c++
//avoid this:
struct Blah {int a = 5;} instanceBlah{};

// do this instead:
struct Blah {int a = 5;};
Blah instanceBlah{};
```
- Nested Structs; this is doable and sometimes useful but for now avoid this to prevent unecessary confusions. This is the example:
```c++
#include <iostream>

struct Cat
{
    /* data */
    int fatness;
    struct Ringworm {
        // this struct is declared inside another struct:
        int fatness;
    };
};

int main() {
    Cat::Ringworm ring_Example{1}; // this set the inner struct Ringworm
    std::cout << "ring_Example : " << ring_Example.fatness << std::endl;

    Cat cato = {5};
    std::cout << "cato fatness: " << cato.fatness << std::endl;
    return 0;
}
```
the run result:
```
$ ./main.exe 
ring_Example : 1
cato fatness: 5
```
But this is not recommended.

## OTHER STUFF RELATED TO TODAY'S SESSION
- You can create a fucntion within a struct 
- by default all attributes and fuctions in struct are public
- [C.8](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-class) use class rather than struct if any member (attributes and/or functions) is non-public (private or protected)
- Create enums/structs in header files

## FINAL CHALLENGES
1) Create an enum of flowers, then create a switch that prints out which each is.

2) Create an enum of first names with the first being set to a value of 'b'. Then create a variable instance of each.

3) Create an enum class of vegetables and other of breads. 

4) Use "int('a')" to output the ascii values of a through g

5) Create a struct called fighter with an int called health, and another int called strength. Create an instance with values of 100 and 5.

6) Create a struct called Dog, with an int called 'fur' with a default value of 5. then create a string called name. Create an instance, then set it's name to "Stanley"

The answer is in [this commit in GitHub](https://github.com/m00racle/cpls/commit/adfb5f5dea33031661b75c86caf9142448279296#diff-856d3dfa81ae8839ff1a84a846e982587538777b608852f1079eea3fb83d81fc).