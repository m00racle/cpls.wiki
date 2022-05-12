## Polymorphism Definition
when a single variable, reference or pointer connects to an instance of inheritance. Meaning the same named variable or methods(function) but in different sub class can means different outputs.

### CODE EXAMPLE : Basic Polymorphism between class and subclass
First demo: see the differente output from MyBase and MyDerived class Print methods. Both using Print method and since MyDerived class has override Print method this will be used by its instance but the MyBase instance will use its own internal MyBase Print() method.

```c++
#include <iostream>
#include <string>
using namespace std;

class MyBase {
private:

public:
    void Print() {
        cout << "inside Base class" << endl;
    }
};

class MyDerived {
    private:

public:
    void Print() {
        cout << "inside Derived class" << endl;
    }
};

// now let's try it out:
int main() {
    // instantiate both base and derived class 
    MyBase base;
    MyDerived derived;
    // test the polymorphism of each Print() method
    cout << "MyBase print method: ";
    base.Print();
    cout << "MyDerived print method: ";
    derived.Print();

    return 0;
}
```
the output:
```
$ ./main
MyBase print method: inside Base class
MyDerived print method: inside Derived class
```
See the output is different although both using the name Print() method. This is the basic of Polymorphism

### CODE EXAMPLE: Polymorphism but using reference
Using reference `&` in order to have same address but I want to test if I want to add the derived but put it into Base type:
```c++
    MyBase &refBase = derived;
    MyDerived &refDerived = derived;
```
Error:
```
> Executing task: C/C++: g++.exe build active file <

Starting build...
E:\appsInstalled\MSYS2\mingw64\bin\g++.exe -fdiagnostics-color=always -g E:\Cpls\intermediate\intermediate-17\source/**.cpp -IE:\Cpls\intermediate\intermediate-17\source -IE:\Cpls\intermediate\intermediate-17\source/../headers -IE:/Cpls/basics/libs/boost_1_78_0 -IE:/Cpls/basics/libs/GSL-main/include/gsl -o E:\Cpls\intermediate\intermediate-17\source\main.exe
E:\Cpls\intermediate\intermediate-17\source/main.cpp: In function 'int main()':
E:\Cpls\intermediate\intermediate-17\source/main.cpp:42:23: error: invalid initialization of reference of type 'MyBase&' from expression of type 'MyDerived'
   42 |     MyBase &refBase = derived;
      |                       ^~~~~~~

Build finished with error(s).
```
The code above will invoke error. Since &refBase is stated as MyBase type while derived is type MyDerived. Here how to fix it:
```c++
    MyBase &refBase = base;
    MyDerived &refDerived = derived;
```
There is another way using statically type auto but this will be explored later on. Here is the full code:
```c++
#include <iostream>
#include <string>
using namespace std;

class MyBase {
private:

public:
    void Print() {
        cout << "inside Base class" << endl;
    }
};

class MyDerived {
    private:

public:
    void Print() {
        cout << "inside Derived class" << endl;
    }
};

// now let's try it out:
int main() {
    // instantiate both base and derived class 
    MyBase base;
    MyDerived derived;
    // test the polymorphism of each Print() method
    cout << "MyBase print method: ";
    base.Print();
    cout << "MyDerived print method: ";
    derived.Print();

    //test polymorphism with reference
    // use MyBase type but using derived
    MyBase &refBase = base;
    MyDerived &refDerived = derived;
    // test each print
    cout << "refBase print: ";
    refBase.Print();
    cout << "refDerived print: ";
    refDerived.Print();

    //test the polymorphism using pointer instance
    MyBase* pointerBase = new MyBase();
    MyDerived* pointerDerived = new MyDerived();
    // let's access each print method (using pointer):
    cout << "MyBase pointer print: ";
    pointerBase -> Print();
    cout << "MyDerived pointer print: ";
    pointerDerived -> Print();

    return 0;
}
```
output:
```
$ ./main
MyBase print method: inside Base class
MyDerived print method: inside Derived class
refBase print: inside Base class
refDerived print: inside Derived class
MyBase pointer print: inside Base class
MyDerived pointer print: inside Derived class
```

### CODE EXAMPLE: Polymorphism in pointers
Now I need to mention some things on instantiating classes using pointers:

- Here is the method instantiating class using new for pointer:
```c++
    Base* pointerBase = new MyBase();
    Derived* pointerDerived = new MyDerived();
```
- to access the method in pointer instance we use -> not `.`

```c++
    pointerBase->Print();
    pointerDerived->Print();
```
Now we implement this to the main code:
```c++
#include <iostream>
#include <string>
using namespace std;

class MyBase {
private:

public:
    void Print() {
        cout << "inside Base class" << endl;
    }
};

class MyDerived {
    private:

public:
    void Print() {
        cout << "inside Derived class" << endl;
    }
};

// now let's try it out:
int main() {
    // instantiate both base and derived class 
    MyBase base;
    MyDerived derived;
    // test the polymorphism of each Print() method
    cout << "MyBase print method: ";
    base.Print();
    cout << "MyDerived print method: ";
    derived.Print();

    //test the polymorphism using pointer instance
    MyBase* pointerBase = new MyBase();
    MyDerived* pointerDerived = new MyDerived();
    // let's access each print method (using pointer):
    cout << "MyBase pointer print: ";
    pointerBase -> Print();
    cout << "MyDerived pointer print: ";
    pointerDerived -> Print();

    return 0;
}
```
output:
```
$ ./main
MyBase print method: inside Base class
MyDerived print method: inside Derived class
MyBase pointer print: inside Base class
MyDerived pointer print: inside Derived class
```
Even using pointeer instantiations for both MyBase and MyDerived works just fine.

### CODE EXAMPLE: using type auto
THIS IS ADDITIONAL LESSON BUT IMPORTANT:

C++ is a statically typed language; thus whenever we write variable or method we have to specified their types in front. For example:
- int _i, float _f, string s
- void print(), int j(int i, float f)
But there is one statically typed that can assign most appropriate type (according to the compiler) to the instantiated variable or method.

NOTE: this is not really recommended if you have many subclasses but let's just try it:

I want to create two auto instantiation (one using conventional on pointer):
```c++
    auto &autoBase = base;
    auto *autoDerived = new MyDerived(); 
    //tested
    autoBase.Print();
    autoDerived->Print()
```
the auto in &autoBase will result type MyBase instance referred the same address to base. While autoDerived should be MyDerived type using pointer to create MyDerived type instance.

Here is full code:
```c++
#include <iostream>
#include <string>
using namespace std;

class MyBase {
private:

public:
    void Print() {
        cout << "inside Base class" << endl;
    }
};

class MyDerived {
    private:

public:
    void Print() {
        cout << "inside Derived class" << endl;
    }
};

// now let's try it out:
int main() {
    // instantiate both base and derived class 
    MyBase base;
    MyDerived derived;
    // test the polymorphism of each Print() method
    cout << "MyBase print method: ";
    base.Print();
    cout << "MyDerived print method: ";
    derived.Print();

    //test polymorphism with reference
    // use MyBase type but using derived
    MyBase &refBase = base;
    MyDerived &refDerived = derived;
    // test each print
    cout << "refBase print: ";
    refBase.Print();
    cout << "refDerived print: ";
    refDerived.Print();

    //test the polymorphism using pointer instance
    MyBase* pointerBase = new MyBase();
    MyDerived* pointerDerived = new MyDerived();
    // let's access each print method (using pointer):
    cout << "MyBase pointer print: ";
    pointerBase -> Print();
    cout << "MyDerived pointer print: ";
    pointerDerived -> Print();

    //test auto typed
    auto &autoBase = base;
    auto *autoDerived = new MyDerived();
    //test print
    cout << "autoBase print: ";
    autoBase.Print();
    cout << "autoDerived print: ";
    autoDerived->Print();

    return 0;
}
```
Output:
```
$ ./main
MyBase print method: inside Base class
MyDerived print method: inside Derived class
refBase print: inside Base class
refDerived print: inside Derived class
MyBase pointer print: inside Base class
MyDerived pointer print: inside Derived class
autoBase print: inside Base class
autoDerived print: inside Derived class
```
NOTE: be careful with type in C++ always double check for it. Python may offers more flexible when assigning varible since it is dynamically typed language. However, being statically typed language, C++, has betteer memory allocation and safety protocol. However, auto is a good added feature in C++ if we just want to add reference to existing class instantiation. Using auto typed naming on pointer class instantiation is more not recommended. 