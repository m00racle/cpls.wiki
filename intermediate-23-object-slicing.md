# Object Slicing
In C++ programming, object slicing occurs when an object of a subclass (derived class) type is copied (assigned) to an object of superclass (base class) type: 
```c++
int main() {
    // instantiate derived class:
    derived d;
    // assigned or copy derived class to superclass type object:
    base b = d;
    return 0;
}
```
the superclass copy will not have any of the member variables defined in the subclass. These variables have, in effect, been "sliced off".

More subtly, object slicing can likewise occur when an object of a subclass type is copied to an object of the same type by the superclass's assignment operator, in which case some of the target object's member variables will retain their original values instead of getting copied over from the source object.

We will look at each scenario to demonstratrate what really happen.

## Slicing Derived Variables
When derived (sub) class add another variable as class member then it will be sliced whenever the derived class is being copied to the base class:
```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

class Base {
    public:
        int start = 5;
        int result = start++;

        virtual void Print() {
            cout << "the number: " << result << endl;
        }
};

class Derived : public Base {
    public:
        int end = 6; // <- this variable is only located in Derived
        int result = start + end;

        void Print() {
            cout << "the number: " << result << endl;
        }
};

int main() {
    // instantiate Derived type object
    Derived d;

    // copy the Derived type object to Base type object
    Base b = d;

    // now compare the print out put form b and d:
    cout << "output from d: \n";
    d.Print();
    cout << "output from b: \n";
    b.Print();
    
    return 0;
}

/* RESULT:
output from d: 
the number: 12 
output from b: 
the number: 5 
 */
```
From the output we can see that the output from d which is the result of start and end differs from the output of b which the result variable be the start incremented by one, despite the fact b is a copy of d. 

Note in this case Print() function is back to the Base's Print() function which we will talk about more later.

## Slicing By Using Base Values
