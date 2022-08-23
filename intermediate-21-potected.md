# Intermediate 21: Protected
This is the last access specifier for class members (functions and vars). However, this specifier is not as popular as the other two access specifiers: public and private.

Protected acts like a combination of PRIVATE and PUBLIC access specifiers.

Outside of the class it act like a PRIVATE access specifier

Inside class and its hierarchy it acts like a PUBLIC specifier.

## Practical Example
Here in the example we have different empty functions with different access specifiers. The objective is not to run what is in the functions but to see if the linter will invoke WARNING of ERROR.
```c++
#include <iostream>
#include <string>

using std::cout;
using std::string;

class MyBase {
    public:
        // making public function
        void public_function() {}
    protected:
        // making protected function
        void protected_function(){}
    private:
        // make private function
        void private_function(){}
};
// NOTE: no error on all acess specifiers

// Now let's make sub class of MyBase
class Derived1 : public MyBase {
    public:
        Derived1() {
            // this is constructor 
            // here the construct is just build the super class methods
            public_function(); // <-- public function is OK

            protected_function(); // <-- protected function is OK

            private_function(); // <<-- ERROR:
            // function "MyBase::private_function" (declared at line 16) is inaccessibleC/C++(265)
        }
};

// now making 2nd tier of derived class
class Derived2 : public Derived1 {
    // constructor
    public:
        Derived2() {
            public_function(); // <-- public function is OK

            protected_function(); // <-- protected function is OK

            private_function(); // <<-- ERROR:
            // function "MyBase::private_function" (declared at line 16) is inaccessibleC/C++(265)
        }
};

int main() {
    // now let's instantiate each class
    MyBase base;
    // call each function:
    base.public_function(); // <--OK Public function

    base.protected_function(); // ERROR:
    // function "MyBase::protected_function" (declared at line 13) is inaccessible

    base.private_function(); // ERROR:
    // function "MyBase::private_function" (declared at line 16) is inaccessibleC/C++(265)

    // How about the derived class?
    Derived2 derived2;
    derived2.public_function(); // <-- OK Public function

    derived2.protected_function(); // ERROR
    // function "MyBase::protected_function" (declared at line 13) is inaccessibleC/C++(265)

    derived2.private_function(); // ERROR
    // function "MyBase::private_function" (declared at line 16) is inaccessibleC/C++(265)
    return 0;
}
```
This code definitely can't be compiled since there are some errors that will be invoked when compiled. Follow the comment to see which part will invoke ERROR.

## Analysis and Best Practice
As mentioned above I always having difficulties on which class or object that can access PROTECTED access specifiers class members.

To help with situation I think it will be easier to say that PROTECTED access specifier is PRIVATE access specifier that can be inherited. 

Meaning the derived class can still access or call the PROTECTED (inherited) functions but the in the derived class it becomes PRIVATE if the class is instantiated (see the int main function in code example above).

However when the PROTECTED function is inherited to the next derived class it becoming accessible again but then when the derived class (2nd tier) is instantiated it becomes like PRIVATE specifier again and make us unable to access it from the instance object.

This is a good way to have the convenience of inheritance but still want to prevent the user to make direct changes to the class through its variables or functions. However, it is more complex and thus increase syntax errors. 

### C++ Core Guidelines for Protected 
1. C.35: Base class destructor should be public AND virtual OR protected and NON-Virtual.
1. C.133: Avoid Protected data since this leads to complexity and errors.

