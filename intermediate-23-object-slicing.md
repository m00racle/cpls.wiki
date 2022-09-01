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

