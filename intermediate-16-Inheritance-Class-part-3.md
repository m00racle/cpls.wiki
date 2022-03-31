## Inheritance Definition
The inheritance is the main feature of Object Oriented Programming. Inheritance enable class to pass on its members (attributes/variables, methods/functions) into another class that declared as its sub class.

Here is the basic format of sub class declaration:
- place `:` `[accessor(public/private)]` `[base class]` between class name and curly braces:

here is the practical example:

**CODE 1:**
```c++
// this is the base class that will be derived into sub class
class MyBaseClass {};

// here is the derived class declaration that will inherit from MyBaseClass
class MyDerived : public MyBaseClass {};
```
In the CODE 1 above the MyDerived is the sub class of the MyBaseClass. The declaration includes public as selected accessor which will change the attributes and function in MyBaseClass into public that enable MyDerived class member access them directly. 

## Why :public MyBaseClass so important
In order to understand the importance of public declaration in MyDerived above we need to make practical example:

**CODE 2**
```c++
#include <iostream>

class Base {
    // we put one public attribute and one public function in this class
public:
    int i;
    void print() {}
};

// now we will make another class which will inherit Base class but does not incude public declaration on it
class Derive1 : Base {
// we add publice constructor as in the previous 
public:
    Derive1() {
        i = 1;
        // I can still access these class members since it is still calling it from public memebers of base class
        print();
    }
};

// now we make another class derived from Derive1 class:
class Derive2 : Derive1 {
// make constructor:
public:
    Derive2() {
        i = 2;
        print();
        //both of these lines above will not works ince Base is inaccessible as the Derive1 did not use public in its declaration of inheritance from Base class.
    }
};
```
How to fix the error on CODE 2 above? Well by adding public in the Derive1 class declaration. The Derive2 class declaration is not required to do so unless some other class decide to inherit from Derive2. 
```c++
#include <iostream>

class Base {
    // we put one public attribute and one public function in this class
public:
    int i;
    void print() {}
};

// now we will make another class which will inherit Base class and incude public declaration on it
class Derive1 : public Base {
// we add publice constructor as in the previous 
public:
    Derive1() {
        i = 1;
        // I can still access these class members since it is still calling it from public memebers of base class
        print();
    }
};

// now we make another class derived from Derive1 class:
class Derive2 : Derive1 {
// make constructor:
public:
    Derive2() {
        i = 2;
        print();
        // these two lines above do not cause error anymore.
    }
};
```
## Constructors
Now here is how to implement constructors and inherit them:

**CODE 3**
```c++
#include <iostream>

class MyBase {
    int j;
    // NOTE int j is private
public:
    // here is the constructor
    MyBase(int i){j = i;} 
    //-> here is another form of that function:
    // MyBase(int i): j(i) {} // this is basically assign i to int j or equals to j = i
    // let's make a public function to print the _i
    void p() {std::cout << "j: " << j << std::endl; }

    int get_J() { return j; }
    // NOTE I make int get_J() function as public to access the j variable which is private in MyBase class.
};

class MyDerived : MyBase{
    float _f;
public:
    // MyDerived(float f, int i): _f(f), j(i) {}
    //-> this will invoke error since j is private in MyBase class. That is prevent it to be accessed
    // here is some alternative to fix this:
    // MyDerived(float f, int i): _f(f), MyBase(i) {}
    //-> we use MyBase constructor since it is public (obviously) and it perform the same task assing i to variable int j.

    // Here is another form of that constructor:
    MyDerived(float f, int i): MyBase(i) { 
        _f = f; 
    }
    // this means MyDerived cosntructor also override the MyBase constructor, this way I can access the private variable j in MyBase class and assign the value of i into it!
    // CAUTION: : MyBase(i) only works for constructors!

    // now override the p() function:
    void p() {std::cout <<"int: " << get_J() << " float: " << _f << std::endl; }
    // I use get_J() function which is public in MyBase class, since I have not override it it still uses MyBase::get_J() function that have access to private variable j in MyBase class!
};


int main() {
    // test MyBase
    MyBase b(1);
    b.p();

    // test MyDerived
    MyDerived d(2.3f, 3);
    d.p();
    
    return 0;
}
```
Be careful with the overriding in constructor!! It has special ability to override the constructor of super class MyBase class. Using `:MyBase(i)` it able to access the j variable in MyBase class which is private.<br>
However, it is a different case when I instantiate the MyDerived class and want to access the p() function. I need to override this and CAUTION I cannot use `void p():p()` to call super of the `MyBase p() function`. <br>
The main idea here is I make `int get_J()` function to access the private variable `j` in `MyBase class`. This way if I don't override the `get_J()` function in MyDerived it will run the one in the `MyBase class` and still have access to `j private variable`.<br>
This way I can make `p() function` in the `MyDerived class` and having access into `private j variable`.<br>
I know inheritance can be a headache often, but learning and understanding this will make us better programmer since we will be able to use add important feature of Object Oriented Programming. 

Here is the result of the CODE 3 run:
```
$ ./main.exe 
j: 1
int: 3 float: 2.3
```
It is confirmed I can access `private variable j` from MyDerived class method p() which I overriden to inclue `get_J() function` which is public in `MyBase class`.
## Construct Order
This section will talk about the order of which class and its sub classes are constructed. In order to prove the order we need to write this code:<br>
**CODE 4**
```c++
#include <iostream>
#include <string>

// here is the base class:
class MyBase {
    public:
        MyBase() {
            std::cout << "construct MyBase" << std::endl;
        }
};
// here is the derived from base class:
class MyDerived : public MyBase {
    public:
        MyDerived() {
            std::cout << "construct MyDerived" << std::endl;
        }
};

int main() {
    // test the order of constructed
    // instatiate MyDerived
    MyDerived d;
}
```
CODE 4 run result:
```
$ ./main.exe 
construct MyBase
construct MyDerived
```
The run result shows that when I instantiate MyDerived class it first will construct the MyBase class since MyDerived class inherit from MyBase class.

## Destruct Order
This is the opposite of construction in the section above. To prove this we need to create code like this:<br>
**CODE 5**
```c++
#include <iostream>
#include <string>

// here is the base class:
class MyBase {
    public:
        ~MyBase() {
            std::cout << "DESTRUCT MyBase" << std::endl;
        }
};
// here is the derived from base class:
class MyDerived : public MyBase {
    public:
        ~MyDerived() {
            std::cout << "DESTRUCT MyDerived" << std::endl;
        }
};

int main() {
    // test the order of constructed
    // instatiate MyDerived
    MyDerived d;
}
```
CODE 5 run result:
```
$ ./main.exe
DESTRUCT MyDerived
DESTRUCT MyBase
```
As the opposite of construct once the MyDerived class is instantiated, used and then the rest of the code does not require it anymore the class is destructed. After that the MyBase class which also does not required for its existance also being destructed after all of the classes that inherit from it beind destructed.