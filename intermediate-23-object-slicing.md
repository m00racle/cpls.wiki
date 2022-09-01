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

### Source Code 1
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
        int result = start;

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
From the output we can see that the output from d which is the result of start and end differs from the output of b which the result variable be the start only, despite the fact b is a copy of d. 

Note in this case Print() function is back to the Base's Print() function which we will talk about more later.

## Slicing By Using Base Values
This is the most important part of this subject on Object slicing. As mentioned that object slicing often comes unwanted as a form of a bug. This bug mostly a reasul of ACCIDENT where the programmer failed to recognize object slicing principle. This incident unfortunately works both ways for Base class and Derived class. 

Take the Source Code 1 above, what happen if I only use inherited function Print() from Base class. After all the content of both functions are contain exactly the same code:

### Source Code 2:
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

        void Print() { // <- no longer virtual since not overriden in Derived class
            cout << "the number: " << result << endl;
        }
};

class Derived : public Base {
    public:
        int end = 6; // <- this variable is only located in Derived
        int result = start + end;

        // void Print() { commented out to proof Object Slicing
        //     cout << "the number: " << result << endl;
        // }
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
$ ./main
output from d: 
the number: 5  
output from b: 
the number: 5 
 */
```
As you can see both result from Print() function from Derived type d and Base type b are the same which is 5. This 5 is the result variable in the Base class not in the Derived class. 

This shows that the Object Slicing also affeceted the function. Meaning when d call the Print() function it uses the inherited Base class' Print() function which means it uses the argument from Base class not in the Derived class.

Now, let's take another look. What if the function Print() is overriden but the content is different. What will happen when we copy the derived type object but as base type object:

### Source Code 3:
```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

class Base {
    public:
        
        int result = 4;

        void Print() { // <- no longer virtual since not overriden in Derived class
            cout << "the number: " << result << endl;
        }
};

class Derived : public Base {
    public:
        
        int result = 17;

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
$ ./main
output from d: 
the number: 17
output from b:
the number: 4
 */
```
As expected the Base type object (b) will print out 4 instead of 17 regardless the Print() function is also available in Derived class which also output the result variable value. This is the direct proof of Object Slicing.

Also this is the one factor that make Object Slicing dangerous. In a long complicated code it is easy to forget that inherit a class might invoke slicing if we are not careful. 

It is not just direct inheritance that makes ACCIDENTAL object slicing bug take place. There also the risk arise from passing argument of derived type on superclass type parameter. This will be discussed in the next section.

## Object Slicing by Passing Argument
