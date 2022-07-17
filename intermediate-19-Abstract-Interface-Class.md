# Intermediate 19: Abstract, Interface
Note that unlike JAVA, in C++ there are no special keyword to assign abstract classes nor interfaces. It is all about philosophy of class characteristics that determine it as class, abstract class or interface.
## Abstract Class

* Class which cannot be instantiated
* Created when you make pure virtual function(s) inside a class.
* To remind you what is a pure virtual function go to [this wiki page section](https://github.com/m00racle/cpls/wiki/intermediate-18-virtual#pure-virtualization)
* It acts as though its constructor is private or protected (more about this later)
* We already made an abstract class in the previous session: [Intermediate 18](https://github.com/m00racle/cpls/wiki/intermediate-18-virtual#intermendiate-18-virtual)
* Derived classes must implement (all pure virtual function(s)) OR they (the Derived classes) will automatically considered as abstract class too.

A bit of note on the last characteristic of the Abstract Class, the derived classes that do not implement all pure virtual functions will be made as Abstract Class also. Meaning this kind of derived class cannot be instantiated. It will depends for another class (say Derived2) that derive the Derived Class to implement all the pure virtual functions BOTH from Base and Derived classes. 
This is because when Derived class is made Abstract class it also inherit the pure virtual function(s) from Base class. I know this still need to be proven, I will try to experiment on this later on. 

QUESTION: If I make another class say BaseDerived and it was subclass of Base not the Derived class, thus do the BaseDerived must also implements pure virtual function from Derived class? The most logical answer is no, since BaseDerived inherit only the Base class functions. Thus it only need to implement the Base class pure virtual function(s).

```c++
#include <iostream>
#include <string>

using namespace std;

class MyAbstractClass {
    // as you can see there are no explicit keyword to denotes the MyAbstractClass is 
    // an Abstract class. 
    public:
        virtual void print() = 0; //<-- it is this pure virtual function 
        // that makes this class an Abstract class.
};

class MyDerived : public MyAbstractClass {
    public:
        virtual void print() {
            cout << "I <3 C++" << endl;
        }
};

//let's test run this:
int main() {
    // I can't directly instantiate MyAbstractClass 
    // MyAbstractClass a; <-- this command will create an error. 

    // instead I will instantiate MyDerived class which already implement the pure
    // virtual function print() inherited from MyAbstractClass
    MyDerived d;
    d.print();
    return 0;
}

/* RESULT: 
$ ./main
I <3 C++
*/
```
Now what happen if I modify the MyDerived class to be MyDerivedAbstract which doesn't include implementation of pure virutal function print()? Instead to make it more challenging I will add another pure virtual function inside MyDerivedAbstract class to prove does the BaseAbstract inherit or not.
