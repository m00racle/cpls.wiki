# Override
Basically override can be defined as:
- it is used to write over base class/member function
- replaces `virtual` 
- this keyword will raise compiler error if not setup correctly (BE CAREFUL)
- Place `override` between () and {}

Here is the basic usage of `override`:
```c++
#include <iostream>
#include <string>

using namespace std;

// making Base class with virtual function
// but this is not an abstract class since the virtual function is not PURE
class MyBase {
    public:
        virtual void print() {cout << "MyBase" << endl; }
};

// make class derived straight from the Base
//  this is where override will be used:
class MyDerived: public MyBase {
    public:
        void print() override {cout << "MyDerived" << endl; }
};

// make the 2nd tier derived class 
//  this class derived the MyDerived class
//  this will override the MyDerived print function

class My2ndDerived : public MyDerived {
    public:
        void print() override {cout << "My 2nd Tier Derived" << endl; }
};

// let's test it out:
int main() {
    My2ndDerived testDerived;
    testDerived.print();
    return 0;
}

/* RESULT:
$ ./main.exe 
My 2nd Tier Derived
 */
```
NOTE: see that each derived class that implements the print() function which is virtual in the Base class does not using `virtual` keyword anymore in its implementation of `print()` function in each derived class.

This is where `override` keyword comes to play. It substitute the use of `virtual` keyword used in previous lesson. Menawhile, `virtual` keyword in the derived classes is not mandatory, when you use the `override` keyword and misconfigure the code it will invoke compiler error.

## Removing the Virtual function will invoke errors in override:

```c++
#include <iostream>
#include <string>

using namespace std;

// making Base class with virtual function
// but this is not an abstract class since the virtual function is not PURE
class MyBase {
    public:
        // virtual void print() {cout << "MyBase" << endl; } <- this will invoke error: 
        // member function declared with 'override' does not override a base class memberC/C++(1455)
};

// make class derived straight from the Base
//  this is where override will be used:
class MyDerived: public MyBase {
    public:
        void print() override {cout << "MyDerived" << endl; }
        // <- this will get error: 
        // member function declared with 'override' does not override a base class memberC/C++(1455)>
};

// make the 2nd tier derived class 
//  this class derived the MyDerived class
//  this will override the MyDerived print function

class My2ndDerived : public MyDerived {
    public:
        void print() override {cout << "My 2nd Tier Derived" << endl; }
        // <- this will get error: 
        // member function declared with 'override' does not override a base class memberC/C++(1455)>
};

// let's test it out:
int main() {
    My2ndDerived testDerived;
    testDerived.print();
    return 0;
}

/* RESULT:
$ ./main.exe 
My 2nd Tier Derived
 */
```

The error here is: member function declared with 'override' does not override a base class memberC/C++(1455)

## What if There is const Keyword?

Here is [C++ const keyword usage](https://docs.microsoft.com/en-us/cpp/cpp/const-cpp?view=msvc-170) information on what `const` keyword is for. This is also used in class member function. There are one rule when using this keyword on `override` function:
- `const` must be present before the `override` keyword.
- `const` must be consistent from the MyBase to MyDerive to all implemented classes.

Here is the example:
```c++
#include <iostream>
#include <string>

using namespace std;

// making Base class with virtual function
// but this is not an abstract class since the virtual function is not PURE
class MyBase {
    public:
        virtual void print() const {cout << "MyBase" << endl; }
        // we are using const keyword meaning all implemented classes must also use const
};

// make class derived straight from the Base
//  this is where override will be used:
class MyDerived: public MyBase {
    public:
        void print() const override {cout << "MyDerived" << endl; }
        // const keyword must be located after the function name but before the override keyword
};

// make the 2nd tier derived class 
//  this class derived the MyDerived class
//  this will override the MyDerived print function

class My2ndDerived : public MyDerived {
    public:
        void print() const override {cout << "My 2nd Tier Derived" << endl; }
        // const keyword must be located after the function name but before the override keyword
        // all implemented print() override function must also use const keywords (consistent)
};

// let's test it out:
int main() {
    My2ndDerived testDerived;
    testDerived.print();
    return 0;
}

/* RESULT:
$ ./main.exe 
My 2nd Tier Derived
 */
```

## Be Careful with final
The `final` keyword means this is the last implementation override. Meaning the next derived tier classes can't override the esixting `final` function. Here is the example:
```c++
#include <iostream>
#include <string>

using namespace std;

// making Base class with virtual function
// but this is not an abstract class since the virtual function is not PURE
class MyBase {
    public:
        virtual void print() const {cout << "MyBase" << endl; }
        // we are using const keyword meaning all implemented classes must also use const
};

// make class derived straight from the Base
//  this is where override will be used:
class MyDerived: public MyBase {
    public:
        void print() const override final {cout << "MyDerived" << endl; }
        // when I put final here My2ndDerived will invoke error if trying to override 
        // this print() function.
};

// make the 2nd tier derived class 
//  this class derived the MyDerived class
//  this will override the MyDerived print function

class My2ndDerived : public MyDerived {
    public:
        // void print() const override {cout << "My 2nd Tier Derived" << endl; }
        // I commented this out since print() is already final in MyDrived class thus
        // this 2nd derived tier class can't override it and will use the MyDerived 
        // print() function instead!
};

// let's test it out:
int main() {
    My2ndDerived testDerived;
    testDerived.print();
    return 0;
}

/* RESULT:
$ ./main.exe 
MyDerived
 */
```
