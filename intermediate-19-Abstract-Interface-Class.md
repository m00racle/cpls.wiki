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

### Here is source code 1:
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
### Source Code 2:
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

class MyDerivedAbstract : public MyAbstractClass {
    private:
        string msg;
    public:
        // Now since the MyDerived class does not implement virtual void print() function
        // This Class is automatically becoming abstract class
        virtual void print2() = 0;

        // NOTE: This is important, Abstract class can have non pure virtual function
        // As long as it's at least has one pure virtual function it will be an Abstract Class
        // Later on this is the difference to the INTERFACE definition.
        string setMsg() {
            msg = "Welcome to the Derived Abstract";
            return msg;
        }
};

// Now I want to try to implement MyAbstractClass directly compared to MyDerviedAbstact implementation
// Start with MyAbstractClass implementation:
class MyAbstractImpkementation : public MyAbstractClass {
    public:
        virtual void print() {
            cout << "This is MyAbstractImplementation" << endl;
        }
};

// Now implement the MyDerivedAbstract:
class MyDerivedImplementation : public MyDerivedAbstract {
    public:
        virtual void print() {
            cout << "This is MyDerivedImplementation" << endl;
        }

        virtual void print2() {
            cout << setMsg() << endl;
        }
};

//let's test run this:
int main() {
    // I can't directly instantiate MyAbstractClass 
    // MyAbstractClass a; <-- this command will create an error. 

    // MyDerivedAbstract d; <-- This will not do now since MyDerivedAbstract is Abstract class
    // d.print(); <-- thus it can't be instantiated

    // now let's try to instantiate the MyAbstractImplementation class
    MyAbstractImpkementation AImp;
    AImp.print();

    // Now instantiate MyDerivedImplementation class
    MyDerivedImplementation DImp;
    DImp.print2();
    DImp.print();
    return 0;
}

/* RESULT: 
$ ./main
This is MyAbstractImplementation
Welcome to the Derived Abstract 
This is MyDerivedImplementation 
*/
```

## Interface Class
Again, unlike JAVA, C++ does not declare interface with special keyword. Just like Abstract Class it is defined more by characteristics of its class member.
* Abstract class with NO member variables and ONLY PURE VIRTUAL FUNCTION(S)
* C++ CORE GUIDELINES I.25 said "Prefer abstract classes as interface (compared) to class hierarchies

Looking at Source Code 2 above we can say that MyAbstractClass is not just an abstract class BUT also an INTERFACE. This is because it's only consist of pure virtual function. NOTE: INTERACE can have more than one pure virtual functions but can't have even one NON-PURE Virtual Function.
### Split of Source Code 2:
```c++
class MyAbstractClass {
    // as you can see there are no explicit keyword to denotes the MyAbstractClass is 
    // an Abstract class. 
    public:
        virtual void print() = 0; //<-- it is this pure virtual function 
        // that makes this class an Abstract class.
        // BUT Since this ABSTRACT CLASS only have PURE VIRTUAL function in it
        // This is also considered as INTERFACE by C++ standard.
};
```
To differentiate more from JAVA, C++ does not limit the number of Abstract Classes implemented to derived class. In JAVA you can only implement or in JAVA terms inherit ONE Abstract class. Only in terms of interface JAVA and C++ does not have limit on the amount it can be implemented in the derived class. 
<!-- TODO: Proof you can inherid more than one abstract class. -->

## Using Multiple Abstract Classes
Unlike JAVA, C++ class can implement multiple Abstract Classes. I will only prove this since multiple implementation for INTERFACEs will be automatically proven for both JAVA and C++.
### Source Code 3:
```c++
#include <iostream>
#include <string>

using namespace std;

/*  
    this is proof that C++ enable the implementation of 
    multiple Abstract Classes
*/

// let's make abtract class called Avian:
class Avian {
    public:
        virtual void wing_move() = 0;
        virtual int running_speed() = 0;
        void status() {
            cout << "I am avian" << endl;
        }
};

// let's create another abstract class Flyable:
class Flyable {
    public:
        virtual int fly_speed()=0;
        void fly_status() {
            cout << "I can fly" << endl;
        }
};

// let's make a class that only implement one abstract class: Chiken:
class Chicken : public Avian {
    public:
        virtual void wing_move() {
            cout << "I want to assert dominance" << endl;
        }
        virtual int running_speed() {
            return 8;
        }
        // status member function does not need to be re implemented (overloaded)
        // I can just use the default status function from Avian Class
};

// let's make a class that implement multiple abstract classes: Dove:
class Dove : public Avian, public Flyable { // <- WARNING: make sure public keyword for each abstract class!
    public:
        virtual void wing_move() {
            cout << "I need to move the air to fly" << endl;
        }
        virtual int running_speed() {
            return 5;
        }
        virtual int fly_speed() {
            return 20;
        }
        // other member function will use the default in the abstract classes
        // statur and fly_status
};

int main() {
    // instatiate chicken
    Chicken chick;
    cout << "What is a chicken?";
    chick.status();
    cout << "chicken move its wing for:";
    chick.wing_move();
    cout << "chicken runnng speed: " << chick.running_speed() << endl;

    // instantitate Dove
    Dove dove;
    cout << "what is a Dove? ";
    dove.status();
    cout << "can dove fly? ";
    dove.fly_status();
    cout << "dove move its wing for: ";
    dove.wing_move();
    cout << "dove running speed: " << dove.running_speed() << endl;
    cout << "dove flying speed: " << dove.fly_speed() << endl;
    return 0;
}

/*
$ ./main2
What is a chicken?I am avian
chicken move its wing for:I want to assert dominance
chicken runnng speed: 8
what is a Dove? I am avian
can dove fly? I can fly
dove move its wing for: I need to move the air to fly
dove running speed: 5
dove flying speed: 20
*/
```
From source code 3 above we learn that C++ allows implementation of more than one abstract classes. The main WARNING here is don't forget to declare public for each abstract class seperated by comma(s) unlike in JAVA than only need to declare one in one line: 
```c++
class Dove : public Avian, public Flyable { // <- WARNING: make sure public keyword for each abstract class!
```
In this case class Dove implement two abstract classes (Avian and Flyable). This means if Avian and Flyable are interfaces the same principle applies.

## Virtual Class
Explaining the objective of having `virtual class` is quite often complicated. However the first problem to be addressed is `virtual class` is DIFFERENT from `abstract class`. This confusion stem from the use of the keyword `virtual` in each case. However, the way the keyword was used denotes their difference immediately.

The main difference is `abstract class` happens when inside the class there are at least one class member function is a pure virtual function.

Meanwhile to make `virtual class` you need to add virtual in front of derived class of that `virtual class`. Remember `virtual` keyword is not put in front of base class declaration BUT put in front of base class declaration of the derived classes. 

So when we use VIRTUAL CLASS:
- when the base class is inherited multiple times, add `virtual` keyword in front of to prevent multiple instantiation.

This is a bit hard to understand, thus let's see example when we don't use `virtual` keyword: 
### Source Code 4:
```c++
#include <iostream>
#include <string>

using namespace std;

class Animal {
    public:
        Animal() {
            cout << "instantiating Animal class" << endl;
        }
};

// now let's make 2 other classes which inherit the Animal class
class BiphedAnimal : public Animal {
    public:
        BiphedAnimal(){
            cout << "instantiating biphed class" << endl;
        }
};

class Tentacle : public Animal {
    public:
        Tentacle() {
            cout << "instantiating tentacle class" << endl;
        }
};

// now let's create a class that inherit both classes that inherit from Animal:
class Cthulu : public BiphedAnimal, public Tentacle {
    public:
        Cthulu() {
            cout << "instantiating Cthulu" << endl;
        }
};

// let's test it out:
int main() {
    // instantiate Cthulu:
    Cthulu cthu;
    return 0;
}

/* RESULT: 
$ ./main
instantiating Animal class  
instantiating biphed class  
instantiating Animal class  
instantiating tentacle class
instantiating Cthulu      
*/
```
Okay let's analyze the run result:
1. When the Cthulu class is instatiated it called tentacle class
1. Then tentacle class called Animal Class
1. Then Cthulu class call BiphedAnimal class
1. Then BipedAnimal call Animal class

The main point here is the `Animal class` is instantiated twice in the process. This is a waste of resources and time and not a BEST PRACTICE.

Here is to do this better:
### Source 5:
```c++
#include <iostream>
#include <string>

using namespace std;

class Animal {
    public:
        Animal() {
            cout << "instantiating Animal class" << endl;
        }
};

// now let's make 2 other classes which inherit the Animal class
class BiphedAnimal : virtual public Animal { // <- notice I put virtual keyword this time
    public:
        BiphedAnimal(){
            cout << "instantiating biphed class" << endl;
        }
};

class Tentacle : virtual public Animal { // <- notice I put virtual keyword this time
    public:
        Tentacle() {
            cout << "instantiating tentacle class" << endl;
        }
};

// now let's create a class that inherit both classes that inherit from Animal:
class Cthulu : public BiphedAnimal, public Tentacle {
    public:
        Cthulu() {
            cout << "instantiating Cthulu" << endl;
        }
};

// let's test it out:
int main() {
    Cthulu cthu;
    return 0;
}

/* RESULT: 
$ ./main
instantiating Animal class  
instantiating biphed class  
instantiating tentacle class
instantiating Cthulu   
*/
```
Now the main difference here is the `Animal Class` is onlu instantiated once although Cthulu class call BiphedAnimal and Tentacle classes one time each. This is becaus I put `virtual` keyword on the base class declaration in each of derived class:
```c++
class BiphedAnimal : virtual public Animal { 

class Tentacle : virtual public Animal { 
```
This one single keyword makes the difference in the world.